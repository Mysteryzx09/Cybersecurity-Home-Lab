# 🛡️ Cybersecurity Home Lab

A hands-on security lab I built from scratch in VirtualBox to practice the full picture: **offense, defense, and the networking underneath both.** Each lab below is a self-contained writeup that explains not just *what* I ran, but *why* I ran it and *what it told me* — the way I'd document real work.

> **Who I am:** an aspiring security analyst building practical, documented skills across red and blue team work. Everything here was performed on systems I own, in isolated lab networks. Full write-ups, real evidence, and remediation — not just screenshots.

---

## ⭐ Featured Project — Metasploitable 2 Penetration Test

**[→ Read the full penetration test](labs/05-metasploitable2-pentest.md)** · **[📄 Formal PDF report](reports/Metasploitable2_PenTest_Report.pdf)**

A complete, methodology-driven pentest against a deliberately vulnerable Linux target in an isolated network. I enumerated 30 open ports, exploited **two critical ([CVSS 9.8](labs/05-metasploitable2-pentest.md)) supply-chain backdoors** to gain **two independent unauthenticated root sessions**, verified the access, captured the scan traffic in Wireshark, mapped everything to **MITRE ATT&CK**, and delivered a professional report with severity ratings and remediation.

| Finding | Service | CVE | Severity | Result |
|---|---|---|---|---|
| vsftpd 2.3.4 backdoor | FTP (21) | [CVE-2011-2523](https://nvd.nist.gov/vuln/detail/CVE-2011-2523) | 🔴 Critical (9.8) | Root session |
| UnrealIRCd 3.2.8.1 backdoor | IRC (6667) | [CVE-2010-2075](https://nvd.nist.gov/vuln/detail/CVE-2010-2075) | 🔴 Critical (9.8) | Root session |

---

## 📚 All Labs

| # | Lab | Focus | Key skills |
|---|---|---|---|
| 01 | [Lab Networking & Host Discovery](labs/01-lab-networking-and-discovery.md) | 🌐 Networking | VirtualBox NAT vs. bridged · Nmap host & service discovery · troubleshooting |
| 02 | [Network Recovery After a VM Crash](labs/02-network-recovery-after-vm-crash.md) | 🔧 Troubleshooting | DHCP failure diagnosis · `nmcli`/`ip` · static IP recovery · root-cause analysis |
| 03 | [SSH Deployment & Auth Log Investigation](labs/03-ssh-deployment-and-auth-investigation.md) | 🔵 Blue team | OpenSSH · `journalctl` log analysis · reconstructing login activity |
| 04 | [Cowrie SSH Honeypot Deployment](labs/04-cowrie-honeypot-deployment.md) | 🍯 Deception | Honeypot deployment · Python venvs · service troubleshooting |
| 05 | [⭐ Metasploitable 2 Penetration Test](labs/05-metasploitable2-pentest.md) | 🔴 Red team | Nmap · Metasploit · Wireshark · exploitation · reporting |
| 06 | [🟣 Purple Team — SSH Brute-Force Attack & Defense](labs/06-purple-team-ssh-bruteforce.md) | 🟣 Purple team | Hydra brute-force · `journalctl` detection · fail2ban defense · attack→detect→defend loop |
| 07 | [🔑 Password Strength Audit (John the Ripper)](labs/07-password-strength-audit.md) | 🔵 Blue team | Offline hash cracking · John the Ripper · hash formats · password auditing |
| 08 | [📊 Mini-SOC in Splunk — SIEM Detection, Dashboard & Alerting](labs/08-splunk-mini-soc.md) | 🔵 SIEM | Splunk Universal Forwarder · SPL threat hunting (`rex`/`stats`/`timechart`) · dashboards · scheduled alerting & detection tuning · MITRE ATT&CK |
| 09 | [🛰️ Network Intrusion Detection with Suricata](labs/09-suricata-network-ids.md) | 🔵 Blue team | Suricata IDS · Emerging Threats ruleset · alert triage (`jq`/`eve.json`) · custom rule authoring · MITRE ATT&CK |
| 10 | [🎯 Full-Chain — Attack → Detect → Respond](labs/10-full-chain-attack-detect-respond.md) | 🟣 Purple team | Multi-SIEM detection (Splunk · Security Onion · Wazuh) · **sensor-placement & detection-coverage analysis** · host-log vs network detection · fail2ban response & verification · MITRE ATT&CK |

### 🧪 Mini-Labs — focused, single-session experiments

| # | Lab | Focus | Key skills |
|---|---|---|---|
| M01 | [🕸️ Home Network Traffic Analysis (ARP MITM)](labs/mini-01-home-network-traffic-mitm.md) | 🟣 Purple | ARP cache poisoning · bidirectional MITM · `tcpdump`/`tshark` · DNS & TLS/SNI metadata analysis · defensive countermeasures |
| M02 | [🧱 Deploying & Configuring an OPNsense Firewall](labs/mini-02-opnsense-firewall-setup.md) | 🔵 Blue | OPNsense firewall deployment · WAN/LAN assignment · VirtualBox networking · FreeBSD console admin · DHCP/DNS · network troubleshooting |
| M03 | [🕵️ Browser Fingerprinting Showdown (Chrome vs Brave vs LibreWolf)](labs/mini-03-browser-fingerprinting.md) | 🔵 Blue | Fingerprinting analysis · privacy/OPSEC testing · HTTP header analysis · canvas & WebRTC leak testing · uniqueness vs stability · ATT&CK T1592.004 |

---

## 🧰 Skills & Tools

**Offensive:** Nmap (host discovery, service/version detection, full-port scans) · Metasploit Framework · exploitation of known CVEs · reconnaissance methodology (PTES)

**Defensive:** **SIEM (Splunk): log forwarding, SPL searches, dashboards, scheduled alerts & detection tuning** · Log analysis (`journalctl`, sshd logs) · authentication-event investigation · **network intrusion detection (Suricata IDS, Emerging Threats ruleset)** · signature-based detection & alert triage (`eve.json`/`jq`) · **detection engineering (custom rule authoring)** · host hardening (fail2ban) · honeypot deployment (Cowrie) · MITRE ATT&CK mapping · incident-style reporting

**Purple team:** running the full attack → detect → defend → verify loop against a single host (see [Lab 06](labs/06-purple-team-ssh-bruteforce.md)) — demonstrating both sides of an engagement

**Networking:** VirtualBox networking modes (NAT / bridged / host-only / internal) · DHCP & static addressing · `ip` / `nmcli` · packet analysis in Wireshark / `tshark` · **ARP cache poisoning & adversary-in-the-middle (`arpspoof`)** · **TLS SNI & DNS metadata analysis** · **OPNsense firewall deployment & configuration (WAN/LAN, DHCP/DNS, FreeBSD console)** · network troubleshooting

**Platforms & tooling:** Kali Linux · Ubuntu Server · Windows 11 · Oracle VirtualBox · Git · Python virtual environments · Linux administration (`systemctl`, user management)

---

## 🗺️ Lab Environment

```mermaid
flowchart TB
    subgraph HOST["💻 Windows 11 Host — Oracle VirtualBox"]
        subgraph ISO["Isolated Host-Only Net (192.168.56.0/24)"]
            KALI1["🐉 Kali — attacker"]
            META["🎯 Metasploitable 2 — target"]
        end
        subgraph LAN["Home LAN / Bridged (192.168.12.0/24)"]
            KALI2["🐉 Kali — recon & client"]
            UBU["🐧 Ubuntu — SSH server"]
            COW["🍯 Ubuntu — Cowrie honeypot"]
        end
    end
    KALI1 --> META
    KALI2 --> UBU
    KALI2 --> COW
```

I deliberately use different network modes for different jobs: a fully **isolated host-only network** for offensive testing against vulnerable targets, and a **bridged LAN** for blue-team labs where I want realistic traffic and discovery.

---

## 🧭 How I approach each lab

Every writeup follows the same structure, because consistency is part of doing this professionally:

1. **Objective** — what I set out to do and why it matters
2. **Walkthrough** — each command explained: *what it does · why I used it · what it showed me*
3. **Problems & fixes** — the real troubleshooting, not a sanitized happy path
4. **MITRE ATT&CK mapping** — framing the activity the way a SOC would
5. **What I learned & next steps** — honest takeaways and where I'd go further

A [lab template](templates/lab-template.md) captures this structure for future work.

---

## 📂 Repository Structure

```
Cybersecurity-Home-Lab/
├── README.md                ← you are here
├── labs/                    ← one write-up per project
├── assets/                  ← screenshots & evidence, grouped by lab
├── reports/                 ← formal deliverables (Metasploitable 2 PDF + Word)
└── templates/               ← reusable lab template
```

---

<sub>All testing was performed in isolated lab environments on systems I own and operate, for education and portfolio purposes. Readable on both GitHub and Obsidian.</sub>
