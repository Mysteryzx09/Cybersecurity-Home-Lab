# Lab 01: Lab Networking & Host Discovery

| | |
|---|---|
| **Type** | Networking fundamentals / reconnaissance |
| **Goal** | Understand VirtualBox networking modes and use Nmap to discover hosts and services |
| **Tools** | VirtualBox · `ip` · Nmap · Windows Device Manager |
| **Systems** | Kali Linux (guest) · Windows 11 (host) |

---

## Why this lab

Before I could attack or defend anything, I needed my lab to actually behave like a network. That meant understanding the difference between the VirtualBox networking modes, fixing bridged networking when it broke, and then using Nmap to see what's out there. This lab is the foundation everything else builds on.

---

## Part 1: NAT vs. Bridged — what's the difference?

VirtualBox can connect a VM to the network in several ways. The two I used here:

| Mode | What the VM sees | When it's useful |
|---|---|---|
| **NAT** | A private `10.0.2.0/24` network behind VirtualBox. The VM can reach the internet, but the rest of my LAN can't reach the VM, and the VM can't see other LAN devices. | Safe default; good when you only need outbound internet. |
| **Bridged** | The VM gets an IP from my home router and sits on the LAN as if it were a physical machine. | Needed when you want the VM to discover and talk to other devices on the network. |

Initially Kali was on NAT and got `10.0.2.15`. Nmap could only ever see the VirtualBox NAT bubble:

```bash
ip addr              # confirm current address  → 10.0.2.15/24 (behind NAT)
nmap -sn 10.0.2.0/24 # ping-sweep the NAT network
```

`nmap -sn` is a **host-discovery / ping sweep** (`-sn` = "no port scan"). It just asks "who's alive on this range?" On the NAT network the only answers were VirtualBox's own infrastructure:

- `10.0.2.2` — VirtualBox NAT gateway
- `10.0.2.3` — VirtualBox DNS service
- `10.0.2.15` — Kali itself

**Takeaway:** NAT does its job (isolation + internet), but to discover *real* LAN devices I had to switch to bridged.

---

## Part 2: Fixing bridged networking

Switching to Bridged Adapter wasn't as simple as picking it from a menu — the adapter list was **empty**.

![Bridged adapter enabled but no adapters listed](../assets/01-lab-networking/bridged-no-adapters.png)
*The Bridged Adapter option was enabled, but no physical network adapter was available to select.*

### How I diagnosed it

| Step | Command / action | Finding | Conclusion |
|---|---|---|---|
| 1 | `ip addr` | `10.0.2.15/24` | VM was behind VirtualBox NAT |
| 2 | Check Windows host adapters | `Intel(R) Wi-Fi 7 BE200` present and working | The physical NIC was fine |
| 3 | Review VirtualBox bridged settings | No adapters listed | VirtualBox couldn't enumerate host interfaces |
| 4 | Windows Device Manager | Only the Host-Only adapter present | VirtualBox's networking components were only partially installed |

**Root cause:** VirtualBox's networking driver/components were incomplete, so it couldn't see the host's Wi-Fi adapter to bridge onto.

### The fix

I installed an updated version of VirtualBox, which reinstalled the networking components properly. After that, the Intel Wi-Fi adapter showed up and I could bridge onto it.

![Intel Wi-Fi adapter now available for bridging](../assets/01-lab-networking/bridged-adapter-detected.png)
*After the update, the Intel(R) Wi-Fi 7 BE200 adapter became selectable.*

### Verifying the fix

Before (NAT) and after (bridged):

![Kali behind NAT with 10.0.2.15](../assets/01-lab-networking/nat-address.png)
*Before: Kali on NAT, address `10.0.2.15`.*

![Kali on the LAN with 192.168.12.106](../assets/01-lab-networking/bridged-address.png)
*After: Kali pulled `192.168.12.106` from the home router and could reach the internet.*

```bash
ip addr          # → 192.168.12.106/24 (a real LAN address from the router's DHCP)
ping google.com  # → success, confirming internet connectivity on the bridge
```

---

## Part 3: Host & service discovery

With Kali on the LAN, I could do meaningful reconnaissance.

**Host discovery** (who's alive):

```bash
nmap -sn 192.168.12.0/24
```

This ping-sweeps the whole home subnet and lists responding devices — the same first move an attacker makes to map a network, and the same thing a defender watches for.

**Service enumeration** (what are they running) on systems I own:

```bash
nmap -sV 192.168.12.0/24
```

`-sV` probes each open port to identify the service and version. On my own Windows systems this surfaced classic Windows networking services:

| Port | Service | What it is |
|---|---|---|
| 135/tcp | **msrpc** | Microsoft RPC endpoint mapper — the broker for many Windows remote services |
| 445/tcp | **microsoft-ds / SMB** | Windows file sharing. Historically the target of serious exploits (e.g. EternalBlue), so it's always worth noting when it's exposed. |

> [!NOTE]
> I only enumerated systems I own. Host discovery and service enumeration against networks you don't control is exactly the kind of activity that gets logged and investigated.

---

## MITRE ATT&CK Mapping

| Activity | Tactic | Technique |
|---|---|---|
| `nmap -sn` ping sweep | Discovery | [T1018 Remote System Discovery](https://attack.mitre.org/techniques/T1018/) |
| `nmap -sV` service scan | Discovery | [T1046 Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |

---

## What I Learned

- **NAT vs. bridged is about visibility.** NAT isolates the VM; bridged makes it a first-class citizen on the LAN. The networking mode decides what recon is even possible.
- **"No adapters available" is usually a host-side problem**, not a VM setting. Working the layers (VM → VirtualBox → Windows adapters → Device Manager) found the real cause instead of guessing.
- **`-sn` finds hosts, `-sV` fingerprints services.** Different questions, different flags.
- **135 + 445 are a signature of a Windows host** and a reminder of why SMB exposure matters.

---

## Skills Demonstrated

Virtualization · VirtualBox administration · Linux networking (`ip`) · Nmap host discovery and service detection · Root-cause troubleshooting · Network fundamentals (NAT/DHCP/bridging)

---

[← Back to repository index](../README.md)
