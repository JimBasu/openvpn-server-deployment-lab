# Self-Hosted OpenVPN Server Deployment & Verification Lab

## Overview

This project documents the end-to-end deployment, hardening, and verification of a self-hosted **OpenVPN** server on **Kali Linux** (VMware Workstation Pro), establishing a reboot-persistent, encrypted Layer 3 tunnel (`tun0`) from a **Windows 11** host client.

The lab covers Public Key Infrastructure (PKI) management with **Easy-RSA**, kernel IPv4 forwarding, stateful **iptables** firewall and NAT configuration, unified `.ovpn` client provisioning, cryptographic handshake inspection, and full post-reboot persistence validation.

> **Lab Scope & Privacy Note:** All IP addresses documented in this write-up (`192.168.133.0/24` and `10.8.0.0/24`) are private VMware NAT and RFC 1918 lab ranges. No production credentials, public IPs, certificates, or private key files are stored in this repository.

---

## Architecture & Network Topology

To keep the lab lightweight and self-contained without sacrificing realistic client-server separation, the Windows 11 host acts as the remote VPN client connecting across VMware's virtual NAT network to the Kali Linux OpenVPN server.

```text
+-----------------------------------+           UDP 1194 (Encrypted Tunnel)           +-----------------------------------+
|      Windows 11 Host (Client)     | ==============================================> |    Kali Linux VM (VPN Server)     |
|                                   |                                                 |                                   |
|  Client App: OpenVPN Connect      |   VMware NAT:  192.168.133.1  <-->  .131 (eth0) |  Service: openvpn@server          |
|  Tunnel IP:  10.8.0.2/24          |   VPN Subnet:  10.8.0.2       <-->  10.8.0.1    |  Interface: tun0 (10.8.0.1/24)    |
+-----------------------------------+                                                 |  Routing: ip_forward=1 + NAT      |
                                                                                      +-----------------------------------+
```

| Component | Details |
| :--- | :--- |
| **VPN Server** | Kali Linux VM (VMware Workstation Pro, NAT adapter `eth0`: `192.168.133.131/24`) |
| **VPN Client** | Windows 11 host running OpenVPN Connect (VMware NAT host IP: `192.168.133.1`) |
| **Tunnel Interface & Subnet** | Routed Layer 3 `tun0` (`topology subnet`), `10.8.0.0/24` (Server: `10.8.0.1`, Client: `10.8.0.2`) |
| **Transport** | `UDP / 1194` |
| **PKI Tooling** | Easy-RSA (local CA, server cert/key, `client1` cert/key, TLS key) |
| **Firewall & NAT** | `iptables` (`INPUT`, stateful `FORWARD`, `POSTROUTING` `MASQUERADE`) + `iptables-persistent` |
| **Boot Persistence** | `systemd` (`openvpn@server`, `netfilter-persistent`) and `/etc/sysctl.d/99-openvpn.conf` |

---

## Security & Cryptographic Design

* **Mutual Certificate Authentication (PKI):** Built a standalone Certificate Authority using Easy-RSA, issuing dedicated `2048-bit RSA` (`RSA-SHA256` / `RSASSA-PSS`) certificates for the server and `client1`.
* **Modern Control & Data Channels:** Verified `TLSv1.3` (`TLS_AES_256_GCM_SHA384`) on the control channel with hybrid post-quantum key agreement (`X25519MLKEM768`) and `AES-256-GCM` AEAD encryption on the data channel (`dyn-tls-crypt`, `tls-ekm`, `cc-exit`).
* **Least-Privilege Execution:** Configured OpenVPN to drop root privileges after binding the socket and creating `tun0`, running under `nobody` / `nogroup` while retaining only `CAP_NET_ADMIN`.
* **Stateful Firewalling:** Restricted inbound VPN traffic strictly to `UDP/1194` on `eth0` and permitted return forwarding only for `RELATED,ESTABLISHED` connections via `conntrack`.

---

## Implementation Summary

### 1. PKI & Unified Client Profile Provisioning
* Initialized an Easy-RSA PKI directory, generated the root CA, signed server and `client1` certificates, and bundled the CA certificate, client certificate, client key, and TLS key into a single unified profile (`client1.ovpn`, `5,005` bytes).
* Transferred `client1.ovpn` to the Windows host over the isolated VMware NAT segment and imported it into **OpenVPN Connect**.

### 2. Server Configuration & Routing
* Configured `/etc/openvpn/server.conf` on `UDP/1194` with `topology subnet` (`10.8.0.0/24`), `tun-mtu 1500`, `redirect-gateway def1 bypass-dhcp`, and pushed DNS resolvers (`1.1.1.1`, `8.8.8.8`).
* Enabled persistent IPv4 kernel forwarding in `/etc/sysctl.d/99-openvpn.conf`:
  ```ini
  net.ipv4.ip_forward = 1
  ```

### 3. Firewall & NAT Rules (`iptables`)
Configured and saved the following IPv4 rules to `/etc/iptables/rules.v4`:

```bash
# Allow inbound OpenVPN traffic on UDP 1194
-A INPUT -i eth0 -p udp -m udp --dport 1194 -j ACCEPT

# Allow outbound VPN traffic and stateful return traffic
-A FORWARD -s 10.8.0.0/24 -i tun0 -o eth0 -j ACCEPT
-A FORWARD -d 10.8.0.0/24 -i eth0 -o tun0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# Masquerade VPN subnet traffic leaving eth0
-A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
```

### 4. Reboot Persistence
* Enabled `openvpn@server` via `systemctl enable openvpn@server`.
* Installed `iptables-persistent` to save the live firewall/NAT rules to `/etc/iptables/rules.v4` and enabled `netfilter-persistent` so rules reload automatically on startup.

---

## Verification & Evidence

### 1. Initial Server Startup & Socket Binding
Confirmed clean daemon startup (`Initialization Sequence Completed`), privilege drop to `nobody`/`nogroup`, `tun0` creation on `10.8.0.1/24`, and active UDP socket binding on `0.0.0.0:1194`.

![Kali OpenVPN server initialization, tun0 interface, and UDP 1194 listener](screenshots/01-server-startup.png)

### 2. Windows Client Tunnel Establishment
Imported `client1.ovpn` into OpenVPN Connect on Windows 11. The client connected to `192.168.133.131` over `1194 / UDP` and received private tunnel IP `10.8.0.2`. *(Note: OpenVPN Connect labels the remote endpoint field "Server Public IP" even when connecting to a private lab address.)*

![OpenVPN Connect showing active connection to 192.168.133.131 with assigned IP 10.8.0.2](screenshots/02-client-connected.png)

### 3. Cryptographic Handshake & Control-Channel Inspection
Inspected `journalctl -u openvpn@server` to confirm mutual certificate authentication for `client1`, `TLSv1.3` (`TLS_AES_256_GCM_SHA384`), hybrid `X25519MLKEM768` key agreement, `PUSH_REPLY` routing/DNS directives, and `AES-256-GCM` data-channel negotiation.

![Server journalctl output confirming TLS 1.3, X25519MLKEM768 key agreement, PUSH_REPLY, and AES-256-GCM cipher](screenshots/03-handshake-encryption.png)

### 4. End-to-End Encrypted Tunnel Connectivity
Verified `client1.ovpn` (`5,005` bytes) on the Windows host and ran `ping -n 3 10.8.0.1` both **before and after** rebooting Kali. Both runs achieved `0%` packet loss, `1ms` average latency, and `TTL=64` (confirming ICMP replies originated directly from the Linux guest across `tun0`).

![PowerShell output verifying client1.ovpn file size and pre-/post-reboot ICMP replies from 10.8.0.1](screenshots/04-ping-verification.png)

### 5. Post-Reboot Persistence Check
After a full VM reboot (`sudo reboot`), verified that `openvpn@server` and `netfilter-persistent` both started automatically as `active`, `tun0` came back up on `10.8.0.1/24`, `net.ipv4.ip_forward = 1` persisted, and all four `iptables` rules reloaded without manual intervention.

![Post-reboot verification showing active services, tun0, IP forwarding, and reloaded iptables rules](screenshots/05-post-reboot-persistence.png)

---

## Troubleshooting & Engineering Notes

* **`netfilter-persistent` Defaulted to `disabled` on Install:** Immediately after installing `iptables-persistent`, verifying boot state with `systemctl is-enabled openvpn@server netfilter-persistent` revealed that `netfilter-persistent` was installed as `disabled` despite saving `/etc/iptables/rules.v4`. Explicitly enabling it (`sudo systemctl enable netfilter-persistent`) before testing a reboot prevented the firewall and NAT rules from silently dropping on startup.
* **Host-to-NAT-Guest Routing Loop (`redirect-gateway def1`):** Because the server pushes a full-tunnel default route (`redirect-gateway def1`) to the Windows host, and the Kali VM depends on that same Windows host's VMware NAT interface for internet access, normal host web browsing stalls while the tunnel is active. This confirmed the full-tunnel route override was functioning as configured; disconnecting OpenVPN Connect immediately restores standard host routing (and switching to split tunneling would allow concurrent internet browsing in this topology).
* **Secret Management:** Unified `.ovpn` profiles embed private key material directly inside the file. To maintain good operational security, `client1.ovpn` and the Easy-RSA PKI directory are excluded from Git via `.gitignore`, and host-identifying paths were redacted from verification screenshots.

---

## Cybersecurity & SOC Relevance

Building, hardening, and debugging a VPN stack from scratch reinforces core analytical and defensive habits directly applicable to SOC and Cybersecurity Analyst roles:

* **Log & Handshake Triage:** Parsing `systemd`/`journalctl` authentication and negotiation logs to distinguish PKI/TLS failures from network-layer drops.
* **Firewall & Routing Diagnostics:** Tracing traffic across virtual interfaces (`tun0` vs. `eth0`), auditing stateful `conntrack` return rules, and diagnosing full-tunnel routing loops.
* **Cryptographic Verification:** Confirming deployed protocols enforce modern standards (`TLSv1.3`, `AES-256-GCM`, hybrid `X25519MLKEM768` key agreement) rather than relying on default configurations.
* **Configuration Auditing & Hardening:** Validating least-privilege execution (`nobody`/`nogroup`, `CAP_NET_ADMIN`), catching silent persistence gaps before deployment (`netfilter-persistent` defaulting to `disabled`), and maintaining secret hygiene across documentation and version control.
