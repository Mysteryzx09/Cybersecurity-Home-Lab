# Lab 02: Network Recovery After a VM Crash

| | |
|---|---|
| **Type** | Troubleshooting / incident recovery |
| **Goal** | Diagnose and restore network connectivity after a Kali VM crash left it offline |
| **Tools** | `nmcli` · `ip` · NetworkManager · VirtualBox |
| **System** | Kali Linux |

---

## Why this lab matters

Real work isn't just running tools that succeed — it's figuring out *why something broke* and getting it back. After a Kali VM crash, networking came up dead. This lab is the diagnostic walk from "no connection" to "back online," which is the kind of methodical troubleshooting that applies directly to a help-desk or SOC role.

---

## The symptom

After the crash, Kali had no network. `eth0` was present but **disconnected**:

```bash
nmcli device status
```

- **What it does:** `nmcli` is NetworkManager's command-line tool; `device status` shows each interface and its connection state.
- **Why I started here:** before touching anything, I needed to know *where* it failed — no interface at all, an interface that's down, or an interface that's up but has no address.

![nmcli showing eth0 disconnected](../assets/02-network-recovery/eth0-disconnected.png)
*`eth0` exists as an ethernet device but shows `disconnected` with no connection — so the hardware is seen, but it isn't joining the network.*

---

## Narrowing it down

The interface existed, so next I tried to bring it up and watched what failed:

```bash
nmcli device connect eth0
```

This returned the key error:

```text
Error: Connection activation failed: IP configuration could not be reserved
(no available address, timeout, etc.).
```

![DHCP failure and ip addr output](../assets/02-network-recovery/dhcp-failure.png)
*`eth0` moves to "connecting (getting IP configuration)" but fails to reserve an address; `ip addr` confirms `eth0` is UP but has no IPv4 address.*

### Reading the error

"IP configuration could not be reserved" means NetworkManager brought the link up but **DHCP never handed back an address** — the request timed out. From `ip addr`, `eth0` was `UP` with a MAC and a link-local IPv6 address, but **no IPv4 address**, which is the signature of a DHCP failure rather than a dead interface.

I also checked the VirtualBox adapter configuration to rule out the hypervisor side:

![VirtualBox adapter settings](../assets/02-network-recovery/vbox-adapter-settings.png)
*VirtualBox adapter settings — confirming the VM's virtual NIC was attached and configured.*

**Diagnosis:** the link layer was healthy (interface up, cable "connected"), but DHCP address assignment was failing. That points at the DHCP step, not the hardware.

---

## The fix: static IP + routing

Since DHCP wasn't producing an address, I assigned one manually to restore connectivity:

```bash
ip route                                   # inspect the current routing table first
sudo ip addr add 192.168.12.250/24 dev eth0 # give eth0 a static address on the LAN subnet
```

| Command | What it does | Why |
|---|---|---|
| `ip route` | Shows the kernel routing table | Confirm whether there's a default gateway and what routing already exists before changing anything |
| `ip addr add … dev eth0` | Manually assigns an IPv4 address/mask to the interface | Gets `eth0` back onto the `192.168.12.0/24` LAN without waiting on DHCP |

![Assigning a static IP to eth0](../assets/02-network-recovery/static-ip.png)
*Manually adding `192.168.12.250/24` to `eth0` to bypass the failed DHCP lease.*

I chose `.250` deliberately — high in the range, where it's unlikely to collide with an address the router's DHCP pool would hand out.

> [!NOTE]
> **Persistence caveat:** `ip addr add` configures the address *for the current session only* — it does not survive a reboot. For a permanent fix I'd either resolve the underlying DHCP issue (restart NetworkManager / the router's DHCP, check for lease exhaustion) or define a saved static connection profile (`nmcli connection add …`). The manual command is the right *recovery* step; the permanent fix depends on the root cause.

---

## What I Learned

- **Troubleshoot in layers.** Interface present? → up? → has an address? → can route? Each `nmcli`/`ip` command answered one layer, which turned a vague "no internet" into a specific "DHCP didn't assign an address."
- **The error text is the diagnosis.** "IP configuration could not be reserved" is literally DHCP telling you it couldn't get a lease — reading it carefully saved a lot of blind guessing.
- **A static IP is a fast recovery, not always the cure.** It restores connectivity now; the durable fix is addressing why DHCP failed and making the change persistent.
- **Rule out each layer, including the hypervisor.** Checking the VirtualBox adapter confirmed the problem was inside the guest, not the VM config.

---

## Skills Demonstrated

Linux networking · NetworkManager / `nmcli` · `ip` addressing and routing · DHCP troubleshooting · Root-cause analysis · Systematic diagnosis · VirtualBox administration

---

[← Back to repository index](../README.md)
