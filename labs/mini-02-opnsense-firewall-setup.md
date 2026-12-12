# Mini-Lab 02: Deploying & Configuring an OPNsense Firewall

> [!NOTE]
> **Status:** complete. Built entirely in my own VirtualBox lab on hardware I own. OPNsense is a free, open-source FreeBSD-based firewall/router. This writeup covers a from-"install"-to-working-firewall deployment, including the real troubleshooting — misassigned interfaces, a disk that was "busy," and getting the web GUI reachable from the host.

| | |
|---|---|
| **Type** | 🔵 Blue — defensive infrastructure (network perimeter) |
| **Goal** | Stand up OPNsense as a working firewall/router: correct WAN/LAN, internet, DHCP, and a manageable web GUI |
| **Tools** | `VBoxManage` · OPNsense console menu (`tcsh`) · `geom`/`gpart`/`camcontrol` · OPNsense web GUI setup wizard |
| **System** | OPNsense 26.7-amd64 (FreeBSD 15.1), 4 GB RAM / 2 vCPU / 30 GB disk, in Oracle VirtualBox |

---

## Why this lab

Every lab before this used VirtualBox's built-in networking. I wanted a **real firewall** at the edge of my lab — the thing a SOC analyst actually reads logs from. OPNsense gives me a production-grade stateful firewall, DHCP/DNS, and a platform I can later bolt IDS/IPS (Suricata, Zenarmor) onto. This mini-lab is the foundation: get it installed, correctly wired, and reachable. The payoff is a perimeter I can route lab traffic through and monitor.

🛡️ **Defensive relevance:** this is perimeter/network infrastructure — the enforcement point for segmentation, egress control, and (later) inline intrusion detection. It's the blue-team counterpart to the attack labs.

---

## Target topology

```mermaid
flowchart LR
    Internet(("🌐 Internet"))
    subgraph HOST["💻 Windows 11 Host — VirtualBox"]
        NAT["VBox NAT"]
        subgraph OPN["🧱 OPNsense Firewall VM"]
            WAN["WAN · vtnet0<br/>DHCP 10.0.2.15"]
            LAN["LAN · vtnet1<br/>192.168.165.2/24"]
        end
        HOSTIF["🖥️ Host mgmt NIC<br/>Host-Only #2 · 192.168.165.1"]
        FUTURE["🐉 Future lab VMs<br/>(attach to Host-Only #2)"]
    end
    Internet --- NAT --> WAN
    LAN --- HOSTIF
    LAN -.-> FUTURE
```

- **WAN** gets internet through VirtualBox NAT.
- **LAN** lives on a dedicated **host-only** network so my laptop can manage the GUI *and* lab VMs can sit behind the firewall.

---

## Walkthrough

### Step 1: Boot the VM and discover it was already installed

Booting the VM dropped me at a FreeBSD `login:` prompt. The documented live-installer account `installer` / `opnsense` was **rejected every time**, but `root` / `opnsense` logged straight in — the first clue. Checking the mounts confirmed it:

```sh
mount
# /dev/gpt/rootfs on / (ufs, local, soft-updates, journaled soft-updates)
```

**The OS was already installed on disk and I was booted from it, not the ISO.** That's *why* `installer` failed — the installer account only exists on the live ISO, never on an installed system. The "unfinished install" was really an **unconfigured** install sitting at factory defaults.

> 💡 **Lesson:** which account works tells you where you are. `installer` = live media; `root` = installed system.

### Step 2: Confirm the disk (and why a reinstall refused to run)

An attempt to reinstall threw *"No disk(s) present to configure."* The disk was clearly there:

```sh
gpart show ada0
# =>  ada0 GPT (30G): efi / freebsd-boot / freebsd-ufs (22G) / freebsd-swap (8G)
```

The installer refused because the disk was **in use** — it held the *running* root filesystem and active swap (`gpart destroy` returned `Device busy`). You can't wipe the disk you're booted from. Since the existing install was a clean default, I kept it and moved to configuration instead of reinstalling.

### Step 3: Fix the interface assignment (the real bug)

The console showed no internet on WAN. The reason: the interfaces were **assigned backwards**. I matched guest NICs to host adapters by MAC:

| Guest iface | MAC | Host NIC | Default role | Correct role |
|---|---|---|---|---|
| `vtnet0` | `…93:d9:db` | VBox **NAT** | LAN ❌ | **WAN** |
| `vtnet1` | `…8b:b5:58` | internal net | WAN ❌ | **LAN** |

WAN had been assigned to the *isolated* NIC (no DHCP server → no lease), and LAN to the *internet* NIC. Fixed via console **option 1 (Assign interfaces)**: `WAN → vtnet0`, `LAN → vtnet1`. Immediately:

```
WAN (vtnet0) -> v4/DHCP4: 10.0.2.15/24   ← pulled an internet lease
LAN (vtnet1) -> v4: 192.168.1.1/24
```

```sh
ping -c 3 8.8.8.8   # 0% loss, ~36 ms — firewall is routing to the internet
```

> 💡 **Lesson:** on a firewall, the *first* thing to verify is which physical NIC maps to WAN vs LAN. Getting it backwards looks like "no internet" but is really a wiring mistake.

### Step 4: Make the GUI reachable from the host

OPNsense's web GUI lives on the LAN, but my LAN was on an **isolated** internal network nothing could reach. I created a dedicated VirtualBox **host-only adapter** so my laptop sits on the same subnet as the firewall:

```powershell
VBoxManage hostonlyif create          # needs a Windows UAC approval (installs a virtual NIC)
VBoxManage controlvm "OPNsense Firewall" nic2 hostonly "VirtualBox Host-Only Ethernet Adapter #2"
```

Then I set the LAN to match that subnet via console **option 2 (Set interface IP address)**:

- LAN IPv4: **192.168.165.2 / 24**
- DHCP server: **enabled**, range **192.168.165.100 – .200**
- Web GUI: kept **HTTPS**

With the host adapter at `192.168.165.1`, the firewall answered:

```
Pinging 192.168.165.2 ... Reply ... TTL=64   # host ↔ firewall on the same wire
```

### Step 5: Finish in the web GUI (setup wizard)

Browsed to `https://192.168.165.2` (accepted the self-signed cert) and ran the initial setup wizard:

- **General:** hostname, domain, **Unbound resolver** enabled, **timezone → America/New_York** (correct timestamps matter for log correlation)
- **WAN:** DHCP, with **Block RFC1918** + **Block bogon** ingress rules on (standard WAN hardening)
- **LAN:** `192.168.165.2/24` + DHCP (carried over from the console)
- **Root password:** changed off the default to a strong, unique password 🔐

Dashboard confirmed: OPNsense 26.7 / FreeBSD 15.1, clock in **EST**, healthy memory/disk. Working firewall. ✅

---

## Problems & Fixes

### Problem — `installer` login kept failing
Default live-media creds didn't work; it looked like a password issue.
**Fix / insight:** the box was **booted from disk**, not the ISO — an installed system has no `installer` account. `root` / `opnsense` is the installed default. The failing login was the diagnostic, not a typo.

### Problem — reinstall said "No disk(s) present to configure"
The 30 GB disk existed but the installer wouldn't touch it.
**Fix / insight:** it was the **running root filesystem + active swap** (`gpart destroy` → `Device busy`). Can't wipe the disk you're booted from. Kept the existing clean install and configured it instead.

### Problem — WAN had no internet
Interfaces were **inverted** (WAN on the isolated NIC, LAN on the NAT NIC).
**Fix:** matched NICs to roles by MAC, reassigned `WAN → vtnet0`, `LAN → vtnet1`. Lease + internet came up instantly.

### Problem — web GUI unreachable from the host
LAN was on an **isolated** internal network; the host had no interface on it.
**Fix:** created a **host-only adapter** (needs a Windows UAC click — it installs a virtual NIC) and moved LAN onto it, with the firewall's LAN subnet matched to the adapter. Verified with `ping` before touching the browser.

### Problem — `tcsh` choked on `2>/dev/null`
OPNsense's root shell is **`tcsh`**, not `sh`/`bash` — `2>` redirects are a syntax error (`Ambiguous output redirect`).
**Fix:** ran commands without POSIX-style stderr redirects. Small thing, easy to trip on.

---

## What I Learned

- **The login account tells you where you are** — live media vs installed system. That one detail explained the whole "install" confusion.
- **A firewall's #1 config step is correct WAN/LAN mapping.** Backwards NICs masquerade as "no internet."
- **Isolated vs host-only networking is a deliberate trade-off:** isolated = realistic and sealed; host-only = manageable from the host. I chose host-only so I can both drive the GUI and place VMs behind the firewall.
- **Timezone matters for blue-team work** — logs across the firewall, IDS, and SIEM only correlate if the clocks agree.
- **FreeBSD under the hood:** `gpart`/`geom`/`camcontrol`, `tcsh` quirks, GPT layout (efi/boot/ufs/swap).

---

## Next Steps

- **Put a lab VM behind the firewall:** attach its NIC to Host-Only #2 → it pulls DHCP from OPNsense and routes out through WAN. Now the firewall sees all its traffic.
- **Add inline detection:** enable **Suricata** (or **Zenarmor**) on OPNsense and re-run an attack from a VM behind it — ties directly into my [Suricata IDS lab](09-suricata-network-ids.md).
- **Firewall rules & segmentation:** write explicit allow/deny rules, log drops, and review them in the firewall live log.
- **Route selected traffic through it** (e.g., via the built-in web proxy) to monitor and filter web requests.

---

## Skills Demonstrated

OPNsense / pfSense-style firewall deployment · WAN/LAN interface assignment · VirtualBox networking (NAT / host-only / internal) · `VBoxManage` VM & network administration · FreeBSD console administration (`gpart`, `geom`, `camcontrol`, `tcsh`) · DHCP & static addressing · firewall web-GUI configuration · network troubleshooting & root-cause analysis

---

[← Back to repository index](../README.md)
