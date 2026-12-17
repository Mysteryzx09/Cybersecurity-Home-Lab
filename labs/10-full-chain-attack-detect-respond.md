# Lab 10: Full-Chain — Attack → Detect → Respond (across the SOC)

> [!NOTE]
> This is the flagship that ties the whole series together. I launched a real SSH brute-force from Kali against my Ubuntu host, then hunted it across my **SIEM stack** — Splunk, Security Onion, and Wazuh — and responded with an automated control. The most valuable result wasn't a wall of green checkmarks: it was discovering **which sensor saw the attack and which was blind, and why.** Everything here ran on systems I own, in my isolated lab.

| | |
|---|---|
| **Type** | 🟣 Purple team / full detection-and-response chain |
| **Goal** | Attack one host, detect it across multiple SIEMs, compare their visibility, and respond — then verify the response |
| **Tools** | Hydra (attacker) · Splunk · Security Onion (Suricata/Zeek/Elastic) · Wazuh · fail2ban |
| **Attacker** | Kali Linux `192.168.12.106` |
| **Target** | Ubuntu 24.04 `192.168.12.149`, user `emmanuel-falana` |
| **Sensors** | Splunk (host logs via Universal Forwarder) · Security Onion `192.168.12.111` (network) · Wazuh `192.168.12.123` (host agent) |

---

## Objective

Every earlier lab built one piece of a SOC. This one runs them **as a system** and asks the question a real analyst asks: *when an attack happens, which of my detection tools actually sees it?*

🎯 **MITRE ATT&CK:**
- [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/)
- [T1110.001 — Password Guessing](https://attack.mitre.org/techniques/T1110/001/)

The point was to generate **one** attack and watch it (or fail to be watched) across **three** different detection philosophies:

| Sensor | Detection philosophy | Data source |
|---|---|---|
| **Splunk** | Host-log SIEM | `auth.log` shipped by a Universal Forwarder |
| **Wazuh** | Host-agent XDR | agent on the endpoint reading auth events |
| **Security Onion** | Network IDS/NSM | Suricata + Zeek watching traffic on the wire |

---

## Topology

```mermaid
flowchart LR
    K["🐉 Kali<br/>192.168.12.106<br/>Attacker (Hydra)"] -- "SSH brute-force (T1110)" --> U["🐧 Ubuntu 24.04<br/>192.168.12.149<br/>Target + fail2ban"]
    U -- "auth.log via Universal Forwarder" --> SP["📊 Splunk<br/>192.168.12.241"]
    U -. "host agent" .-> WZ["🛡️ Wazuh<br/>192.168.12.123"]
    SO["🧅 Security Onion<br/>192.168.12.111<br/>monitor NIC on isolated segment"] -. "sees no LAN traffic" .-x U
```

---

## Phase 1 — 🔴 The attack

From **Kali**, a dictionary brute-force against the target's SSH, with the account's real password placed last in the list so a realistic run of failures precedes the hit (same technique as [Lab 06](06-purple-team-ssh-bruteforce.md), now run against the full SOC):

```bash
hydra -l emmanuel-falana -P ~/lab10-passwords.txt ssh://192.168.12.149 -t 4 -V
```

![Hydra brute-forcing SSH from Kali](../assets/10-full-chain-attack-detect-respond/fig1-hydra-bruteforce.png)
*Figure 1: Hydra working through the password list against `192.168.12.149` — nine wrong passwords before the real one.*

With fail2ban temporarily stopped for the detection phase, the attack completed: **9 failed logins, then success.** Now: who saw it?

---

## Phase 2 — 🔵 Detect (three sensors, three very different answers)

### ✅ Splunk — caught it cleanly

A single SPL search over the forwarded `auth.log` reconstructed the whole attack — source, target account, and the failure count:

```spl
index=main sourcetype=linux_secure "Failed password" earliest=-2h
| rex "for (?:invalid user )?(?<user>\S+) from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip, user | sort -count
```

![Splunk failed logins grouped by source IP](../assets/10-full-chain-attack-detect-respond/fig2-splunk-failed-logins.jpg)
*Figure 2: Splunk attributes **9 failed logins** for `emmanuel-falana` to the attacker at `192.168.12.106` — the brute-force fingerprint in one line.*

And the scheduled alert I built in [Lab 08](08-splunk-mini-soc.md) fired on this fresh attack **with no manual action** — the detection engineering paid off end-to-end:

![Splunk alert fired at High severity](../assets/10-full-chain-attack-detect-respond/fig3-splunk-alert-fired.jpg)
*Figure 3: The "SSH Brute-Force Detected" alert triggered automatically at **High** severity — my Lab 08 detection catching the Lab 10 attack.*

### ❌ Security Onion — completely blind (the key finding)

Security Onion's **Alerts** view showed **0 results**. That could mean "no rule matched" — so I widened the question and hunted for *any* record of the attacker's IP across **all** datasets:

```
192.168.12.106 | groupby event.dataset      →  Total Found: 0
```

Then I checked whether the sensor was ingesting anything at all:

```
* | groupby event.module                     →  604 events, ALL event.module = elastic_agent
```

![Security Onion seeing only its own agent telemetry](../assets/10-full-chain-attack-detect-respond/fig4-securityonion-blind.jpg)
*Figure 4: Over 24 hours Security Onion holds **604 events, every one `elastic_agent`** — the appliance monitoring itself. **Zero** Suricata, Zeek, or PCAP data. It never saw a single packet of the attack.*

**Why it was blind:** Security Onion sniffs on a **monitor interface attached to an isolated VirtualBox internal network** (`opn-lan`) with no other hosts on it. The attack traffic flowed over the **bridged `192.168.12.0/24` LAN**, which never reaches that interface. A passive network sensor only sees what crosses the segment it taps — and this one was tapping an empty wire. (This is exactly the caveat I flagged back in [Lab 09](09-suricata-network-ids.md): *"on a switched/host-only network a sensor only sees its own traffic."* Here I proved it the hard way.)

### ✅ Wazuh — caught it, and flagged the actual compromise

Wazuh was unreachable at first: after a cold boot its OS had **kernel soft-locked** and its **indexer (port 9200) never started**, so the dashboard reported valid credentials as "incorrect." A clean power-cycle recovered it (`df` showed the disk only **22%** full — the lockup, not disk space, was the problem), the indexer came back **green**, and I queried the agent's data straight from the indexer API. The Ubuntu agent had been capturing the attack the whole time — **23 alerts from `192.168.12.106`**, including three high-severity correlations:

| Rule | Level | Description |
|---|---|---|
| **5763** | 10 | sshd: brute force trying to get access to the system |
| **2502** | 10 | User missed the password more than one time |
| **40112** | **12** | **Multiple authentication failures followed by a success** |

Rule **40112** is the standout: Wazuh didn't just count failures, it **correlated the brute-force with the successful login** and flagged a likely **compromise** — a more advanced detection than a raw failed-login count. Pulling this from the indexer API (instead of fighting the dashboard UI) is also how an analyst actually works the data:

```bash
curl -sk -u <user>:<pass> \
  "https://localhost:9200/wazuh-alerts-*/_search?q=data.srcip:192.168.12.106%20AND%20rule.level:>=10"
```

### Detection scorecard

| Sensor | Saw the attack? | Why |
|---|---|---|
| **Splunk** (host logs) | ✅ Yes — full attribution + auto-alert | Reads the target's own `auth.log`; placement-independent |
| **Wazuh** (host agent) | ✅ Yes — incl. a level-12 "failures followed by a success" **compromise** alert | Reads the endpoint's auth events; placement-independent (recovered from an infra outage first) |
| **Security Onion** (network) | ❌ No — zero packets | Monitor NIC on an isolated segment, off the traffic path |

> **The lesson:** detection coverage is about **sensor placement and health**, not just having the tools. Two host-based sensors could see an attack a network sensor was blind to — because the network sensor wasn't on the path. Finding your own blind spots *before* an adversary does is the entire job.

---

## Phase 3 — 🟣 Respond, and verify

The host-based control is fail2ban. I brought it back up on the target and confirmed a clean jail:

```bash
sudo systemctl start fail2ban
sudo fail2ban-client status sshd      # Currently banned: 0
```

Then I **re-ran the identical attack** from Kali. This time the jail watched the failures accumulate and banned the attacker mid-run:

![fail2ban has banned the attacker IP](../assets/10-full-chain-attack-detect-respond/fig5-fail2ban-banned.png)
*Figure 5: After the re-attack, the `sshd` jail shows **Total failed: 4 → Currently banned: 1**, with **`192.168.12.106`** in the banned list. The brute-force was cut off at 4 tries — long before it could reach the real password at position 10.*

Same attack, two outcomes — the whole purple-team loop in one table:

| Run | fail2ban | Failures logged | Outcome |
|---|---|---|---|
| **Attack** | OFF | 9 + success | full brute-force, password cracked |
| **Re-attack** | ON | 4, then banned | **attacker locked out**, password never reached |

**Wazuh corroborates the response.** The re-attack's failures from `192.168.12.106` show up in the agent's data, but this time with **no rule 5763 and no rule 40112** — no brute-force escalation, no successful login. fail2ban cut the attack off before it could reach either threshold. The before/after of the control is visible inside the SIEM itself: undefended run → compromise alert; defended run → dead on arrival.

---

## Problems & fixes (the real troubleshooting)

**1. Security Onion saw nothing.** Diagnosed above — monitor interface on an isolated internal network, off the path of the bridged-LAN attack. *Fix (next step): re-home the sensor so attack traffic traverses it — put the monitored hosts on an internal network with the SO monitor NIC in promiscuous mode, or run SO inline. Documented, not yet implemented.*

**2. Wazuh unreachable after cold boot.** Dashboard up, indexer (9200) down → "incorrect password" for correct creds. The real root cause was a **kernel soft-lockup** (a watchdog call-trace on the VM console), *not* the disk — `df` showed only 22% used, which killed the old disk-full theory. *Fix (done): clean power-cycle → indexer came back `green` (all shards active) → confirmed via the indexer API that the agent had detected the attack all along. Resolved during the lab.*

**3. Kali GUI froze mid-lab.** The recurring GuestAdditions/VRAM idle-freeze. The OS stayed alive (still answered ping), so I confirmed from the **defender** side (fail2ban showed `Total failed: 0`) that the frozen re-attack never reached the target, then hard-reset Kali to a clean login. *Lesson: when the attacker box dies, the defender's logs are the source of truth for what actually happened.*

**4. The attacker's wordlist vanished after the reset.** The Kali VM reverts disk changes on reset, so `~/lab10-passwords.txt` was gone after the reboot — recreated it in seconds. *Lesson: know which of your VMs are non-persistent.*

---

## What I Learned

- **Having the tool ≠ having the coverage.** Security Onion was healthy and running, yet 100% blind to this attack because of where its sensor sat. Coverage is a property of **placement and health**, verified by testing — not of the logo on the dashboard.
- **Host-based and network-based detection fail differently.** Both host-based sensors — Splunk reading `auth.log` and Wazuh's agent — caught the attack regardless of network topology, and Wazuh even correlated it into a **compromise** alert. The network sensor's value depended entirely on being on the traffic path, and it wasn't. A real SOC needs both, placed deliberately.
- **Detection engineering compounds.** The alert I built in Lab 08 fired on a brand-new attack with zero extra work — proof that good detections keep paying off.
- **Verify the response, don't assume it.** Re-running the attack and watching fail2ban ban the source at 4 tries is the difference between "I installed fail2ban" and "I proved fail2ban stops this attack."
- **The defender's logs are ground truth.** When the attacker VM froze, fail2ban's counters told me definitively whether the attack had landed.

---

## Next Steps

- **Fix Security Onion's visibility:** re-home the monitor interface onto the attack path (internal network + promiscuous mode, or inline/SPAN), re-run the attack, and capture a live Suricata SSH-brute-force detection to sit alongside the Splunk one.
- ~~**Restore Wazuh**~~ ✅ **Done** — recovered the indexer (clean reboot, not a disk fix) and confirmed the Ubuntu agent had detected the attack, including the level-12 compromise correlation. Wazuh now stands as the **second confirming detection** alongside Splunk.
- **Correlate across tools:** once all three see the attack, build one timeline that lines up the host-log, host-agent, and network views of the same event.
- **Escalate the response:** compare fail2ban with an OPNsense/firewall block ([Mini-Lab 02](mini-02-opnsense-firewall-setup.md)) to move the control from the host to the perimeter.

---

## Skills Demonstrated

Full attack → detect → respond → verify chain · multi-SIEM detection (Splunk · Security Onion · Wazuh) · **detection-coverage analysis & sensor-placement diagnosis** · host-log vs host-agent vs network detection trade-offs · SPL threat hunting · Security Onion hunt queries (`event.dataset`/`event.module`) · automated alerting (reused from Lab 08) · fail2ban response & verification · SIEM infrastructure troubleshooting · MITRE ATT&CK mapping (T1110) · incident-style reporting

---

[← Back to repository index](../README.md)
