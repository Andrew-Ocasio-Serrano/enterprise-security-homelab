# Project 3 - Network Security

Part of the **Enterprise Security Homelab** series. This project takes a flat lab network and segments it into isolated zones behind a pfSense firewall/router, then enforces least-privilege traffic policy and adds network-based threat detection.

> **Status:** Phases 1-2 complete (segmentation + least-privilege firewall). Phase 3 (IDS/IPS) in progress.
---

## Why this project

A network without segmentation is a real security threat. Imagine a black hat hacker successfully hacks a device in the network. Without segmentation the hacker can move laterally, putting other devices, services and servers at risk. This lab was done to reinforce what I am studying in my preparation for the Network+ certification.

---

## Architecture

The lab runs on VMware Workstation with pfSense acting as the router/firewall between all internal segments. Each zone is an isolated Layer-2 network (host-only VMnet), and pfSense routes between them.

```mermaid
graph TD
    NET((Internet))
    NET --- WAN["pfSense WAN · em0<br/>NAT · DHCP"]
    WAN --- PF["pfSense<br/>Firewall / Router"]
    PF --- ADMIN["LANADMIN · em1<br/>10.10.10.1/24"]
    PF --- USER["LANUSER · em2<br/>10.10.20.1/24"]
    PF --- SERVER["LANSERVER · em3<br/>10.10.30.1/24"]
    ADMIN --- WS01["WS01 - Workstation<br/>10.10.10.101 · DHCP"]
    USER --- KALI["Kali Linux<br/>10.10.20.100 · DHCP"]
    SERVER --- DC["DC01 - Domain Controller<br/>10.10.30.10 · static"]
    SERVER --- WAZUH["Wazuh - SIEM<br/>10.10.30.20 · static"]
```

### Addressing scheme

| Segment | Subnet | Gateway | Addressing | Hosts |
| --- | --- | --- | --- | --- |
| **Admin** | `10.10.10.0/24` | `10.10.10.1` | DHCP (.100–.200) | WS01 workstation |
| **User** | `10.10.20.0/24` | `10.10.20.1` | DHCP (.100–.200) | Kali Linux |
| **Server** | `10.10.30.0/24` | `10.10.30.1` | Static | DC01, Wazuh |

![VMware host-only segments](screenshots/02-vmware-segments.webp)

**Design choices:**
- I separated the Admin / Server / User network segments for security reasons and to prevent lateral movement. The Admin segment has all the admin tools, Server has all the servers like Wazuh and the Domain Controller, and User has the user and attacker, like the Kali Linux VM.
- For the servers I decided to assign a static IP, because if I let DHCP decide the IP, it would break the DNS and the domain.
- I decided to use a router with separate interfaces instead of 802.1Q VLANs because VMware Workstation can't reliably pass VLAN tags to the guest VMs, so per-port VLAN assignment doesn't work like it would on a physical switch. Separate host-only networks give the same isolation more reliably, and also avoid VLAN-specific attacks like VLAN hopping.

---

## Phase 1 - Network Segmentation

### What was built

1. **pfSense router/firewall** - 1 WAN interface (NAT, pulls DHCP for internet) + 3 internal interfaces, one per segment.
2. **Three isolated host-only networks** in VMware (Admin / User / Server), VMware DHCP disabled so pfSense is the sole DHCP authority.
3. **Per-segment addressing** - pfSense serves DHCP on Admin and User; servers use static IPs on the Server segment.
4. **Internal DNS** - DC01 runs Active Directory DNS with public forwarders (1.1.1.1 / 8.8.8.8), so internal names resolve locally and external names forward out.
5. **Temporary allow rules** on the OPT interfaces (User/Server) to validate connectivity - these get replaced by least-privilege rules in Phase 2.

![DHCP per segment](screenshots/03-dhcp-per-segment.webp)

![Firewall allow rule - LANUSER](screenshots/04a-firewall-allow-rules-lanuser.webp)

![Firewall allow rule - LANSERVER](screenshots/04b-firewall-allow-rules-lanserver.webp)

### pfSense interface assignment

| Interface | NIC | IP |
| --- | --- | --- |
| WAN | em0 | DHCP (NAT) |
| LANADMIN | em1 | 10.10.10.1/24 |
| LANUSER | em2 | 10.10.20.1/24 |
| LANSERVER | em3 | 10.10.30.1/24 |

![pfSense interfaces](screenshots/01-pfsense-interfaces.webp)

### Verification

Each host reaches its own gateway and the internet (routing + NAT confirmed end-to-end):

| Host | Segment | IP | Gateway ping | Internet ping |
| --- | --- | --- | --- | --- |
| WS01 | Admin | 10.10.10.101 | Pass | Pass |
| Kali | User | 10.10.20.100 | Pass | Pass |
| DC01 | Server | 10.10.30.10 | Pass | Pass |
| Wazuh | Server | 10.10.30.20 | Pass | Pass |

![Ping verification](screenshots/05-ping-verification.webp)

---

## Troubleshooting / Lessons Learned

### Duplicate gateway IP on the User segment

**Symptom:** after placing all VMs, the Kali host (User segment) could not ping its gateway (`10.10.20.1`) or the internet - 100% packet loss - while every other segment worked.

**Diagnostic path (layer by layer):**

1. **Routing (ruled out):** `ip route` on Kali showed a correct default route - `default via 10.10.20.1 dev eth0`. Not a routing problem.
2. **Firewall (ruled out):** the LANUSER allow rule was present and enabled, but its state counter sat at **0/0** - meaning Kali's traffic was never reaching the interface. A correct rule with zero states points away from the firewall and toward Layer 1/2.
3. **Layer 2 (root cause found):** `ip neigh` showed `10.10.20.1` resolving to MAC `00:50:56:C0:00:02`. That OUI range (`00:50:56:C0`) belongs to a **VMware host virtual adapter**, not a guest VM NIC (`00:0C:29`). The gateway IP was being answered by the VMware host adapter, not pfSense - a **duplicate IP conflict** on `10.10.20.1`.

![Duplicate MAC on the gateway](screenshots/06-troubleshooting-duplicate-mac.webp)

**Root cause:** when the host-only segments were created, VMware assigned its own host virtual adapter the `.1` address - the same IP as the pfSense gateway. Kali cached the host adapter's MAC instead of pfSense's, so its traffic went to a dead end. Because an ARP race decides which device "wins," the fault appeared only on one segment (classic non-deterministic duplicate-IP behavior).

**Fix:** disabled *"Connect a host virtual adapter to this network"* on the segment VMnets, removing the conflicting `.1` and leaving pfSense as the sole gateway. After flushing ARP, `10.10.20.1` resolved to the pfSense NIC (`00:0C:29…`) and connectivity was restored.

![Kali connectivity restored](screenshots/07-troubleshooting-fixed.webp)

### Takeaways

- A firewall rule that is correct but shows **0 states** means the traffic is not even reaching that interface, so the problem is Layer 1/2 (the virtual wiring), not the firewall.
- Reading the **MAC address (OUI)** tells you who is *really* answering an IP. A duplicate IP gives non-deterministic symptoms: it can fail on one host and work on another depending on which device wins the ARP race.

## Phase 2 - Firewall Least-Privilege

Replaced the temporary allow-all rules from Phase 1 with explicit least-privilege policy, then proved segment isolation with evidence. The goal: a compromised host in one zone cannot move laterally to another.

### Design intent

I designed the rules thinking in least-privilege instead of allow-all following the zero trust architecture. The user segment is not reaching the server for least-privilege reasons, for example, a compromised user cannot jump to a server. A server should never establish connections to a user because normal traffic is always started by the client (the user asks the server, not the server asking the user). A server reaching out to a user is abnormal and usually means it is compromised, so blocking it stops an attacker that landed on a server from reaching the users. 

### Policy matrix (who can initiate a connection)

pfSense is stateful, so only the initiating direction needs a rule; return traffic for an allowed connection is permitted automatically.

| From \ To | Admin | User | Server | Internet |
| --- | --- | --- | --- | --- |
| **Admin** | - | allow | allow | allow |
| **User** | deny | - | deny | allow |
| **Server** | deny | deny | - | allow |

### Rules applied per interface

- **LANUSER:** block to LANADMIN net, block to LANSERVER net, pass to any (internet). Ordered block-first so the internet rule does not shadow the blocks.
- **LANSERVER:** block to LANADMIN net, block to LANUSER net, pass to any. Servers reach the internet (updates, DNS forwarding) but cannot initiate toward clients.
- **LANADMIN:** broad access retained (management segment).

![LANUSER least-privilege rules](screenshots/08-fw-rules-lanuser.png)
![LANSERVER least-privilege rules](screenshots/09-fw-rules-lanserver.png)

### Verification

The same target (the Domain Controller) proves least-privilege: the attacker is blocked, the admin is allowed.

| Source | Target | Expected | Result |
| --- | --- | --- | --- |
| Kali (User) | DC - 10.10.30.10 | Blocked | 100% loss (blocked) |
| Kali (User) | WS01 - 10.10.10.101 | Blocked | 100% loss (blocked) |
| Kali (User) | Internet - 8.8.8.8 | Allow | Success |
| WS01 (Admin) | DC - 10.10.30.10 | Allow | Success |
| DC (Server) | Internet - 8.8.8.8 | Allow | Success |

![Kali isolation test](screenshots/10-isolation-test-kali.png)
![Admin access to DC preserved](screenshots/11-admin-to-dc-allowed.png)
![DC reaches internet](screenshots/12-dc-internet.png)

### Firewall rules that looked correct but matched nothing (Phase 2)

**Symptom:** the first LANUSER rule set showed 0 states and did not block or allow as intended.

**Diagnostic path:**

1. **"address" vs "net":** the source was set to "LANUSER address" - the interface IP (10.10.20.1) - not the client. Traffic from Kali (10.10.20.100) matched no rule, so it fell through to the implicit deny. A correct-looking rule with 0 states means traffic is not matching it.
2. **Destination scope:** block destinations were set to the interface "address" (the gateway only), not the subnet, so hosts like the DC at .10 were still reachable.
3. **Protocol:** blocks were set to TCP only, leaving ICMP (ping) and UDP (DNS) unblocked.
4. **"WAN address" is not the internet:** the internet rule pointed at the pfSense WAN IP, not any external destination.

**Fix:** sources and destinations set to "net" (the subnet), protocol set to any, the internet rule destination set to any, with block rules ordered above the allow.

**Takeaways:**

- The address in the Firewall Rules is not the same as the network.
- pfSense rules are top-down, a correct rule with 0 states = the traffic is not touching that rule.

---

## Tech Stack

- **pfSense CE** - firewall / inter-segment router
- **VMware Workstation** - virtualization, host-only segmented networks
- **Windows Server 2022** - Active Directory Domain Controller + DNS (DC01)
- **Wazuh** - SIEM (Ubuntu Server)
- **Kali Linux** - attacker / user-segment endpoint

---

## Roadmap

- [x] **Phase 1 - Segmentation:** isolated Admin/User/Server zones, pfSense routing, per-segment DHCP/DNS
- [x] **Phase 2 - Firewall least-privilege:** replaced temporary allow rules with explicit allow/deny policy; verified isolation (User cannot reach Server or Admin)
- [ ] **Phase 3 - IDS/IPS:** deploy network threat detection (Suricata/Snort) and validate against test traffic

---

_Author: Andrew Ocasio Serrano_