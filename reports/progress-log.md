# 📈 Lab Progress Log

A running journal of how my home SOC lab evolves — what I built, what broke, and how I fixed it. In security work the **troubleshooting is the skill**, so I log the failures and root-cause analysis, not just the finished screenshots. All work was performed on systems I own, in isolated lab networks.

---

## 2026-12-17 — Lab 10: Full-Chain Attack → Detect → Respond (the flagship)

Ran the whole SOC as one system for the first time: a single SSH brute-force from Kali against the Ubuntu host, hunted across **Splunk, Security Onion, and Wazuh**, then an automated fail2ban response — verified by re-attacking.

**The headline wasn't "everything caught it" — it was finding out what *didn't*, and why:**
- ✅ **Splunk** attributed all 9 failed logins to `192.168.12.106` and the **Lab 08 alert fired automatically** (High) on this fresh attack — detection engineering paying off end-to-end.
- ❌ **Security Onion saw zero packets.** Alerts was empty; a hunt for the attacker IP across all datasets returned 0; `* | groupby event.module` showed **604 events, all `elastic_agent`** (the box monitoring itself). Root cause: its monitor NIC is on an isolated internal network (`opn-lan`) off the path of the bridged-LAN attack — a **sensor-placement blind spot**, exactly the caveat I called out in Lab 09, now proven.
- ✅ **Wazuh caught it too — and flagged the compromise.** It was unreachable at first (indexer down after the cold boot — a **kernel soft-lockup**, not the disk; `df` was 22%). A clean reboot brought the indexer back **green**, and querying the agent's data showed **23 alerts from `192.168.12.106`**, including rule **40112 (level 12) "multiple authentication failures followed by a success"** — Wazuh correlated the brute-force with the successful login and flagged an actual compromise. The fail2ban-blocked re-attack shows **no** 40112/5763, corroborating the response worked.

**Response verified:** brought fail2ban back, re-ran the identical attack, and the `sshd` jail banned `192.168.12.106` after **4 tries** — the brute-force cut off long before the real password (position 10).

**Troubleshooting along the way:** Kali's GUI froze mid-lab (OS stayed pingable; confirmed from the defender side that the frozen re-attack never landed, then hard-reset); the Kali VM reverts disk on reset so the wordlist had to be rebuilt. Documented as [Lab 10](../labs/10-full-chain-attack-detect-respond.md) with 5 figures.

**Next:** fix Security Onion's sensor placement (the one remaining blind spot), then re-run so all three sensors confirm the same attack and build one correlated timeline. *(Wazuh indexer: recovered and confirmed detecting — done.)*

---

## 2026-12-11 — Standing up a multi-tool SOC (Security Onion + Wazuh)

In a focused ~24-hour sprint I expanded the lab from a handful of VMs into a working **multi-tool Security Operations Center**: a full network-security-monitoring platform, an XDR/SIEM with a live enrolled agent, and a firewall build in progress — plus a lot of real-world troubleshooting along the way.

### 🧅 Security Onion 2.4 — Network Security Monitoring / SIEM

Deployed Security Onion in standalone (EVAL) mode on Oracle Linux 9 and drove the full `so-setup` wizard to completion. End state: a live analyst console with the complete NSM stack running — **Suricata** and **Zeek** sensors, **Strelka** file analysis, and the **Elastic** back end — reachable over HTTPS on the lab network.

Getting there meant working through four separate, unrelated blockers:
- **Out-of-memory crashes** during setup → right-sized the VM's resources.
- **Soft-lockups mid-install** → root-caused to the host laptop sleeping; disabled host sleep/hibernate so long installs survive.
- **Console password lockout** → recovered the account through the GRUB `rd.break` single-user path, then fixed the login by forcing a full **SELinux relabel** (`touch /.autorelabel`) so the shadow file's security context was correct under enforcing mode.
- **Dashboard wouldn't come up** → the automatic SaltStack highstate had stalled, so I ran `salt-call state.highstate` by hand to finish bringing the containers online, then opened analyst access through the host-based firewall (`so-firewall includehost analyst`).

### 🛡️ Wazuh 4.12 — XDR/SIEM + Agent Enrollment

Imported the Wazuh OVA appliance and brought up its dashboard, then completed the headline goal: **enrolling an agent and confirming it reporting as `Active`**. An Ubuntu 24.04 endpoint now registers with the manager and continuously ships data for **log collection, File Integrity Monitoring (FIM), and CIS Security Configuration Assessment (SCA)**.

The enrollment surfaced a genuinely instructive bug worth documenting:

> **Symptom:** every enrollment attempt failed with `ERROR: Duplicate agent name … (from manager)`, yet the manager's agent list and API showed **zero** registered agents. The error pointed at naming; the real problem was somewhere else entirely.
>
> **Root cause:** the manager's disk was **100% full**. Wazuh's **Vulnerability Detector** had grown to ~20 GB (its `vd_updater` CVE-feed staging directory alone was 15 GB) on a 25 GB disk. With no space, `wazuh-authd` physically couldn't write the agent database — so registrations half-completed and left phantom records that blocked retries. A service restart then failed outright with `Couldn't create PID file: No space left on device`, which is what finally exposed the disk as the true cause.
>
> **Fix:** cleared the Vulnerability Detector data, **disabled the module** in `ossec.conf` so it can't refill a small-appliance disk, restarted the manager cleanly, enrolled the agent under a fresh name, and removed the leftover phantom records with `manage_agents`.

Along the way I also worked hands-on with the moving parts of Wazuh enrollment — `wazuh-authd`, `remoted`, `wazuh-db`, `client.keys`, the `manage_agents` CLI, and the REST API on port 55000 — and had to force the agent package download over IPv4 because the bridged VM had no working IPv6 route.

**Lesson:** the first error message is a symptom, not a diagnosis. Disk, memory, and clock are always worth checking before you trust what a service *says* is wrong.

### 🔥 OPNsense — Firewall / Gateway

Built the OPNsense VM and mapped out its role for a future lab: placing it inline as the gateway so it can see **all** network traffic and feed a monitoring sensor — the foundation for a "monitor my own network" NSM exercise. Installation is staged but not yet finished.

### 🧰 Supporting work

- Added a **Suricata network-IDS project** to my résumé (see [Lab 09](../labs/09-suricata-network-ids.md)).
- Explored **local, uncensored LLMs** (abliterated models) from a defender's perspective — understanding how attackers use uncensored models for phishing/social-engineering, and why that makes AI-generated-threat *detection* a growing blue-team skill.
- Hardened the lab workflow: disabled host sleep and guest auto-lock so long-running installs and investigations don't get interrupted.

### 📊 Environment status at end of sprint

| Component | Role | Status |
|---|---|---|
| Security Onion 2.4 | NSM / SIEM (Suricata, Zeek, Strelka, Elastic) | 🟢 Operational |
| Wazuh 4.12 | XDR / SIEM manager | 🟢 Operational |
| Wazuh agent (Ubuntu 24.04) | Monitored endpoint — logs, FIM, SCA | 🟢 Active |
| OPNsense 26.7 | Firewall / gateway | 🟡 Built, install pending |
| Kali / Metasploitable / honeypot VMs | Attack + target hosts (earlier labs) | 🟢 Available |

### ⏭️ Next up

- **Lab 10 — Full-Chain: Attack → Detect → Respond.** Launch an attack from Kali and watch it surface across **both** Security Onion and Wazuh, then investigate and respond end-to-end. This is the flagship that ties the whole SOC together.
- **Lab 08 — Mini-SOC in Splunk** (log ingestion, SPL detections, dashboards, alerting).

---

## 2026-12-11 — Mini-Lab: Home Network Traffic Analysis (ARP MITM)

A quick single-session experiment to answer a concrete question: **"if someone's on my Wi-Fi, how much of my 'encrypted' browsing can they actually see?"** I put Kali in the middle of my **own phone's** traffic with ARP spoofing (on my own network, household aware), captured it, and analyzed the metadata — then flipped to the defensive side.

Built the full MITM by hand with the classic `arpspoof` + `tcpdump` + `tshark` chain (bettercap wasn't installed, and the manual version is better for actually *understanding* ARP spoofing): enabled IP forwarding so the target stayed online, poisoned ARP in **both directions** (fooling the phone *and* the router), captured to a 6.3 MB pcap, and watched the phone's DNS lookups scroll by live.

**The payoff — encryption hides content, not metadata.** From traffic that was almost entirely HTTPS, I still reconstructed where the device went:
- **42 unique DNS domains** (plaintext by default) and **15 unique TLS SNI** server names.
- **38 of 38 TLS ClientHellos leaked the destination hostname in cleartext** — Encrypted Client Hello (ECH) wasn't deployed on a single connection.

Instructive problems along the way:
- The target first appeared on a `10.x` carrier/VPN address — **a VPN alone would have defeated the entire attack**, which became the lab's headline defensive lesson.
- `arpspoof` ignores `SIGTERM`; it only runs its ARP-restoring cleanup on `SIGINT` (`pkill -INT`) — important so the victim's ARP table heals on exit.
- An empty SNI result briefly looked like ECH; I **verified instead of assuming** and found it was a mistyped command, not a real finding.

Documented as [Mini-Lab 01](../labs/mini-01-home-network-traffic-mitm.md) (hostnames anonymized to categories; no raw capture published) and mapped to **MITRE ATT&CK** T1557.002 (ARP cache poisoning), T1040 (network sniffing), and T1590 (victim network info). Added the defensive countermeasures too: VPN, encrypted DNS + ECH, and Dynamic ARP Inspection / `arpwatch` detection.

---

## 2026-12-12 — Mini-Lab: Deploying & Configuring an OPNsense Firewall

Turned the lab's "built but unfinished" OPNsense VM into a **working firewall/router** — and the finish turned out to be mostly detective work and networking fundamentals, not an install.

First surprise: the OS was **already installed and booting from disk** (the live-media `installer` account was rejected while `root`/`opnsense` worked — proof I was on an installed system, not the ISO). A reinstall refused with *"No disk(s) present to configure"* because the target disk held the **running root filesystem + active swap** (`gpart destroy` → `Device busy`) — you can't wipe the disk you're booted from. So I kept the clean default install and **configured** it instead.

The real bug was that WAN had no internet because the **interfaces were assigned backwards**: WAN sat on the isolated NIC (no DHCP → no lease) and LAN on the NAT NIC. I matched guest NICs to host adapters by MAC and reassigned `WAN → vtnet0` (NAT) and `LAN → vtnet1`; the WAN pulled `10.0.2.15` immediately and `ping 8.8.8.8` confirmed routing.

To manage the GUI from the host I created a dedicated VirtualBox **host-only adapter** (needs a Windows UAC approval — it installs a virtual NIC), moved LAN onto it, and set **LAN = 192.168.165.2/24** with DHCP `.100–.200` via the console. With the host at `192.168.165.1` the firewall answered on `ping`, and I finished in the web GUI setup wizard: Unbound resolver, **timezone America/New_York** (so firewall/IDS/SIEM clocks agree), WAN hardening (Block RFC1918 + bogon), and a **strong new root password** off the default.

Instructive snags: the login account tells you *where* you are (live vs installed); OPNsense's root shell is **`tcsh`**, so `2>/dev/null` is a syntax error; and a firewall's very first config check should always be *which physical NIC is WAN vs LAN*.

Documented as [Mini-Lab 02](../labs/mini-02-opnsense-firewall-setup.md). This is the perimeter the later labs can route through — next up is placing a VM behind it and enabling inline detection (Suricata / Zenarmor).

---

## 2026-12-14 — Lab 08: Mini-SOC in Splunk

Closed the gap between "I found the attack by reading logs" (Lab 06) and "the SOC found it for me." Installed **Splunk Enterprise** on the Windows host, deployed the **Universal Forwarder** on Ubuntu to ship `/var/log/auth.log` (sourcetype `linux_secure`) over TCP 9997, and opened exactly one firewall port for it, scoped to the lab subnet.

Ran the Lab 06 attack twice so the SIEM would capture both outcomes: **Round 1** with fail2ban paused (10 failures, then an `Accepted password` from the attacker's IP: a confirmed compromise) and **Round 2** with fail2ban on (8 failures, then a ban). Hunted it with SPL (`rex` field extraction, `stats count by src_ip`, `timechart`), built a three-panel **SSH Attack Monitor** dashboard, and saved a scheduled alert (**SSH Brute-Force Detected**, every 5 minutes) that **fired on its own** during a third test attack.

Instructive problems:
- The first Linux link was full Splunk Enterprise, not the forwarder; the URL path (`products/universalforwarder/`) is how you tell them apart.
- The forwarder runs as the unprivileged `splunkfwd` user and can't read `auth.log` until it's in the `adm` group; without that, it connects and silently sends nothing.
- The alert dialog defaulted to a **weekly** schedule; I switched it to cron `*/5 * * * *` and verified the saved settings via the REST API.
- **Detection tuning:** my first threshold (`count >= 5`) missed the test attack because fail2ban banned Kali after only 4 failures. Lowering it to `>= 3` (fail2ban's own `maxretry`) made it fire.

Documented as [Lab 08](../labs/08-splunk-mini-soc.md), mapped to **MITRE ATT&CK** T1110 and T1021.004. Ran on the 60-day Enterprise trial, since the Free license has no alerting.

---

## 2026-12-15 — Mini-Lab 03: Browser Fingerprinting Showdown

Tested how identifiable Chrome, Brave and LibreWolf are on default settings, using EFF Cover Your Tracks and BrowserLeaks (canvas + WebRTC). The key method was a **restart test**: record the canvas signature, fully close the browser, reopen it and compare. A fingerprint has to be both unique *and* stable to track someone.

- **Chrome:** no tracker blocking, unique among ~319k browsers, and the **same canvas signature after a restart**. The biggest giveaway was the `Accept-Language` header: my language list alone was 18.28 bits, unique by itself.
- **Brave:** blocks trackers, trims the language header, and **randomizes** the fingerprint, so the canvas signature changed after the restart.
- **LibreWolf:** blocks trackers, spoofs the timezone to UTC and noise-fills the canvas, which also changed after the restart. But it still scored **unique**, which disproved my prediction. The cause was a half-screen window size (15.7 bits) plus a small user base. Standardizing only works if you match the crowd, and that needs letterboxing.
- No browser leaked a local IP over WebRTC.

Documented as [Mini-Lab 03](../labs/mini-03-browser-fingerprinting.md) with 9 figures (public IP redacted). **Follow-up re-test (same evening):** with letterboxing on (one variable changed), LibreWolf's window size was rounded from 958x918 to 800x900 (15.7 → 10.45 bits) and the verdict improved from unique to **nearly unique**. Brave still scored best ("randomized"), but the gap narrowed. Next: Brave on Aggressive, and LibreWolf maximized.

---
