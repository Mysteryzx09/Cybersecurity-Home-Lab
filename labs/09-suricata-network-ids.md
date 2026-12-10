# Lab 09: Network Intrusion Detection with Suricata

> [!NOTE]
> After brute-forcing and detecting attacks *by hand* in earlier labs, I wanted to run detection the way a SOC actually does it: a **network IDS** sitting on the wire, matching traffic against signatures and raising alerts automatically. I deployed **Suricata** on my Ubuntu host, attacked it from Kali, triaged the alerts, and wrote my own detection rule. All on systems I own, in my isolated lab.

| | |
|---|---|
| **Type** | 🔵 Blue team / network detection |
| **Goal** | Deploy a network IDS, detect live attacks, triage the alerts, and author a custom rule |
| **Tools** | Suricata 7.0.3 · Emerging Threats Open ruleset · `jq` · Nmap (attacker) |
| **Systems** | Ubuntu `192.168.12.149` (sensor + target) · Kali `192.168.12.106` (attacker) |

---

## Objective

An IDS (Intrusion Detection System) watches network traffic and alerts when it matches known-bad patterns. I wanted hands-on experience with the full loop a SOC runs on: **deploy the sensor → load detection rules → generate attacks → triage the alerts → tune/author rules.**

🎯 **MITRE ATT&CK:**
- [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) (the Nmap scans I detected)
- [T1595 — Active Scanning](https://attack.mitre.org/techniques/T1595/) (recon traffic against the host)

---

## Design choice: where the sensor goes

In production an IDS sits on a **tap or SPAN port** that mirrors all traffic. That's awkward in VirtualBox, and on a switched/host-only network a sensor only sees its own traffic anyway. So for this lab **the sensor is the target**: Suricata runs on the Ubuntu host and watches its own interface, and Kali attacks Ubuntu directly — so Suricata sees 100% of the attack traffic inbound. This is exactly how you'd monitor a single important host, and it's the setup that reliably *detects*. (A mirrored-tap build to watch third-party traffic is a logical next step.)

---

## Step 1: Install Suricata & load the ruleset

On **Ubuntu**:

```bash
sudo apt update
sudo apt install -y suricata jq
suricata --build-info | head        # confirm AF_PACKET support
```

`AF_PACKET` support is the key feature — it's the capture method Suricata uses to sniff a live interface. Then I pulled the **Emerging Threats Open** ruleset, a large community library of detection signatures:

```bash
sudo suricata-update
```

This loaded **69,646 rules (53,669 enabled)** into `/var/lib/suricata/rules/suricata.rules` — a 45 MB signature set.

---

## Step 2: Configure HOME_NET and the capture interface

Suricata needs to know **what network is "us"** (`HOME_NET`) and **which interface to watch**. I backed up the config first, then set both:

```bash
sudo cp /etc/suricata/suricata.yaml /etc/suricata/suricata.yaml.bak
# HOME_NET = my lab subnet
sudo sed -i 's#^\(\s*HOME_NET:\).*#\1 "[192.168.12.0/24]"#' /etc/suricata/suricata.yaml
# capture interface (default was eth0; mine is enp0s3)
sudo sed -i 's/^\(\s*-\s*interface:\)\s*eth0/\1 enp0s3/' /etc/suricata/suricata.yaml
# validate the config
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

![HOME_NET set and config test passing](../assets/09-suricata-network-ids/fig1-config-hostnet-test.png)
*Figure 1: `HOME_NET` set to `192.168.12.0/24`, the capture interface changed to `enp0s3` in all three locations, and the `-T` config test running clean.*

---

## Step 3: Go live

```bash
sudo suricata -c /etc/suricata/suricata.yaml -i enp0s3
```

![Suricata engine started](../assets/09-suricata-network-ids/fig2-engine-started.png)
*Figure 2: Suricata 7.0.3 running in IDS mode — "Engine started", capture threads live on `enp0s3`.*

---

## Step 4: Attack from Kali, watch it detect

With Suricata sniffing and `tail -f /var/log/suricata/fast.log` open, I ran reconnaissance from **Kali** against the Ubuntu host:

```bash
sudo nmap -sS -sV 192.168.12.149     # SYN + service/version scan
sudo nmap -A 192.168.12.149          # aggressive: OS detection + scripts
```

The alert log lit up immediately.

![Alerts firing in fast.log](../assets/09-suricata-network-ids/fig3-alerts-firing.png)
*Figure 3: Live alerts — an **ET INFO "Possible Kali Linux hostname in DHCP Request"** (Priority 1), plus a stream of **ICMPv4** events from `192.168.12.106 → 192.168.12.149` as the scans probe the host.*

Two very different detections came out of this:

| Alert | SID | Priority | What it caught |
|---|---|---|---|
| ET INFO Possible Kali Linux hostname in DHCP Request | 2022973 | 1 (high) | Kali **outed itself** by broadcasting its hostname in a DHCP request — an unauthorized attacker box on the network, flagged before it attacked anything |
| SURICATA ICMPv4 unknown code | 2200025 | 3 (low) | The Nmap host-discovery probes — individually low-signal, but a *burst* of them is the fingerprint of a scan |

---

## Step 5: Triage like an analyst

I summarized the alerts with `jq` the way you'd build the top of an incident report — ranking signatures by volume:

```bash
sudo jq -r 'select(.event_type=="alert") | .alert.signature' /var/log/suricata/eve.json | sort | uniq -c | sort -rn
```

![Triage count summary](../assets/09-suricata-network-ids/fig4-triage-count.png)
*Figure 4: 11 alerts, 2 signatures — 10 ICMPv4 scan events and 1 Kali-hostname detection.*

And the richer per-alert view with severity and source → destination:

```bash
sudo jq 'select(.event_type=="alert") | {sig:.alert.signature, sev:.alert.severity, src:.src_ip, dst:.dest_ip}' /var/log/suricata/eve.json | head -40
```

![Triage detail view](../assets/09-suricata-network-ids/fig5-triage-detail.png)
*Figure 5: Per-alert detail — the Kali-hostname alert at severity 1 (DHCP broadcast `0.0.0.0 → 255.255.255.255`), and the ICMP events at severity 3 between attacker and target.*

**Analyst read:** *an unauthorized Kali host (high severity) conducting ICMP-based reconnaissance against 192.168.12.149.* That's a complete, defensible tier-1 finding straight from the sensor.

---

## Step 6: Write a custom detection rule

The real detection-engineering skill is authoring your own signature. I added one to `/var/lib/suricata/rules/local.rules`, included it in the config (`rule-files:`), and tested it:

```bash
echo 'alert icmp any any -> $HOME_NET any (msg:"LAB09 Custom - Inbound ICMP ping detected"; itype:8; sid:1000001; rev:1;)' | sudo tee /var/lib/suricata/rules/local.rules
sudo sed -i 's#^rule-files:#rule-files:\n  - local.rules#' /etc/suricata/suricata.yaml
sudo suricata -T -c /etc/suricata/suricata.yaml      # validate
```

**Rule anatomy:** `action proto src_ip src_port -> dst_ip dst_port (options)`
- `alert icmp any any -> $HOME_NET any` — alert on ICMP from anywhere into my network
- `itype:8` — ICMP echo request (a ping)
- `msg` — what shows in the alert · `sid:1000001` — unique ID (the `1000000+` range is reserved for local rules) · `rev:1` — revision

---

## Problems & fixes (the real troubleshooting)

**1. Ubuntu rebooted mid-lab (out of memory).** Running Suricata with 53k+ rules on a 4 GB / 1 vCPU VM, while being scanned, exhausted RAM and the VM reset. Nothing was lost — the config and logs are on disk — but I bumped the VM to 8 GB / 2 vCPU afterward. *Lesson: an IDS loading a full ruleset is memory-hungry; size the sensor accordingly.*

**2. My custom rule didn't fire at first.** I'd written it as `alert icmp $EXTERNAL_NET any -> $HOME_NET any`, but **Kali (`192.168.12.106`) is inside `HOME_NET` (`192.168.12.0/24`)**. The traffic was `HOME_NET → HOME_NET`, so the `$EXTERNAL_NET` source never matched and the rule stayed silent. Changing the source to `any` fixed it. *Lesson: a rule's network direction has to match where the traffic actually originates — a classic detection-engineering mistake, and exactly the kind of thing you validate by triggering the rule and confirming the hit.*

**3. Running commands on the wrong host.** Suricata and its logs live on the Ubuntu sensor; I briefly ran `grep` for alerts on Kali and got "no such file." *Lesson: in a multi-host setup, always know which box the data lives on — the attacker and the sensor are different machines.*

---

## What I Learned

- **An IDS turns raw packets into triage-able events.** Suricata + a good ruleset detected both a *host* (Kali via DHCP) and an *activity* (ICMP recon) with zero manual log-reading — the automation leap over my earlier `journalctl` labs.
- **HOME_NET / EXTERNAL_NET is the backbone of rule logic.** Get the network direction wrong and a perfectly good rule never fires. Validating a rule means *triggering it*, not just loading it.
- **Severity and volume both matter in triage.** One Priority-1 host detection is worth more than ten Priority-3 ICMP events — but the *burst* of low-severity events is itself a scan signature. Reading both is the analyst's job.
- **Sensors need resources.** A full ruleset is memory-hungry; an undersized sensor will fall over under load.

---

## Next Steps

- Forward Suricata's `eve.json` into a **SIEM (Splunk)** and build an IDS dashboard + alerting — chaining this lab into centralized detection.
- Run Suricata **inline as an IPS** to *block* the attack instead of only alerting, and compare.
- Point the real exploit traffic from the [Metasploitable pentest](05-metasploitable2-pentest.md) at the sensor and see which exploits the ET ruleset catches.
- Build a proper **tap/SPAN** setup to monitor traffic between two *other* hosts.

---

## Skills Demonstrated

Network intrusion detection · Suricata deployment & configuration · Emerging Threats ruleset · signature-based detection · alert triage (`jq`, `eve.json`) · **detection engineering** (authoring & debugging a custom rule) · HOME_NET/EXTERNAL_NET logic · MITRE ATT&CK mapping · sensor resource sizing

---

[← Back to repository index](../README.md)
