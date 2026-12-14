# Lab 08: Mini-SOC in Splunk (SIEM Detection, Dashboard & Alerting)

> [!NOTE]
> In [Lab 06](06-purple-team-ssh-bruteforce.md) I caught an SSH brute-force attack by reading `journalctl` by hand. In this lab I did it the way a SOC does: I **forwarded the Linux auth logs into a SIEM (Splunk)**, ran the attack again, **hunted it with SPL**, built a **dashboard** that tells the whole story at a glance, and set up an **alert that fires on its own**. All on systems I own, on my home lab network.

| | |
|---|---|
| **Type** | 🔵 Blue team / SIEM & detection engineering |
| **Goal** | Ingest logs into a SIEM, detect a brute-force attack with SPL, visualize it, and alert on it automatically |
| **Tools** | Splunk Enterprise 10.6 (60-day trial) · Splunk Universal Forwarder 10.6 · SPL · Hydra (attacker) · fail2ban (defense) |
| **Systems** | Windows 11 host `192.168.12.241` (Splunk indexer) · Ubuntu `192.168.12.149` (log source + SSH target) · Kali `192.168.12.106` (attacker) |

---

## Objective

A **SIEM** (Security Information and Event Management) collects logs from many machines into one place, so an analyst can search, correlate, visualize and alert on them. I wanted to run the full SOC loop end to end:

**ship logs → confirm ingestion → generate an attack → hunt it with searches → build a dashboard → automate the detection with an alert → test that it fires.**

🎯 **MITRE ATT&CK:**
- [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) (Hydra password guessing against SSH)
- [T1021.004 — Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/) (the successful login in Round 1)
- Mitigation: [M1036 — Account Use Policies](https://attack.mitre.org/mitigations/M1036/) (fail2ban lockout)

---

## Architecture

```mermaid
flowchart LR
    KALI["🐉 Kali 192.168.12.106<br/>Hydra attacker"] -- "SSH brute-force" --> UBU
    subgraph UBU["🐧 Ubuntu 192.168.12.149"]
        SSHD["sshd → /var/log/auth.log"] --> UF["Splunk Universal Forwarder"]
        F2B["fail2ban"]
    end
    UF -- "TCP 9997" --> SPL["💻 Windows host 192.168.12.241<br/>Splunk Enterprise (indexer + search head)"]
```

The **Universal Forwarder** is a lightweight agent: it doesn't search or index anything itself, it just tails log files and ships them to the indexer. That's the standard Splunk deployment model, and the same idea as a Wazuh or Elastic agent.

---

## Step 1: Install Splunk & open the receiving port

On the **Windows 11 host**, I installed **Splunk Enterprise** (60-day Enterprise trial; see the licensing note below) and logged into the web UI at `http://localhost:8000`.

Then I enabled receiving from forwarders: **Settings → Forwarding and receiving → Configure receiving → New Receiving Port → `9997`.**

Windows Firewall blocks inbound connections by default, so I added one tightly scoped rule:

```powershell
New-NetFirewallRule -DisplayName 'Splunk Forwarder Receive (Lab 08)' -Direction Inbound `
  -Protocol TCP -LocalPort 9997 -RemoteAddress 192.168.12.0/24 -Action Allow
```

This is **least privilege** in practice: one port, one purpose, only from my lab subnet, instead of turning the firewall off. Without this rule the forwarder's data silently never arrives, which is the classic "why is Splunk empty?" gotcha.

---

## Step 2: Deploy the Universal Forwarder on Ubuntu

```bash
wget -4 -O splunkforwarder.deb "https://download.splunk.com/products/universalforwarder/releases/10.6.2.5/linux/splunkforwarder-10.6.2.5-b07ce3b48d58-linux-amd64.deb"
sudo dpkg -i splunkforwarder.deb
sudo usermod -aG adm splunkfwd          # let the forwarder read auth.log
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

- `wget -4` forces IPv4, since this VM's bridged network has no IPv6 route (the same issue I hit installing the Wazuh agent).
- **`usermod -aG adm splunkfwd` is the important one.** Recent forwarders run as an unprivileged `splunkfwd` user, and on Ubuntu `/var/log/auth.log` is readable only by `root` and the `adm` group. Without this, the forwarder runs happily and sends **nothing**, with no error. Running the agent as a low-privilege user and granting only the group it needs is the right design.

Instead of the interactive CLI, I configured the forwarder with its two config files, which is also how forwarders are deployed at scale (pushed from a deployment server or config management):

**`/opt/splunkforwarder/etc/system/local/outputs.conf`**: *where* to send data
```ini
[tcpout]
defaultGroup = lab08

[tcpout:lab08]
server = 192.168.12.241:9997
```

**`/opt/splunkforwarder/etc/system/local/inputs.conf`**: *what* to send
```ini
[monitor:///var/log/auth.log]
index = main
sourcetype = linux_secure
disabled = false
```

`linux_secure` is Splunk's built-in sourcetype for Linux authentication logs, so it parses the timestamps and fields correctly. After `sudo /opt/splunkforwarder/bin/splunk restart`, the Windows host showed an **established TCP connection from 192.168.12.149 on port 9997**.

---

## Step 3: Confirm ingestion

```spl
index=main sourcetype=linux_secure | stats count by host
```

![Data ingested from the Ubuntu host](../assets/08-splunk-mini-soc/fig1-data-ingested.png)
*Figure 1: Splunk is receiving the Ubuntu auth log: 1,018 historical events from `emmanuel-falana-VirtualBox`. The pipeline works before any attack happens.*

---

## Step 4: Round 1, attack with no defense

I paused fail2ban on Ubuntu (`sudo systemctl stop fail2ban`) to simulate an unprotected server, then ran Hydra from **Kali** with my Lab 06 wordlist (11 candidate passwords):

```bash
hydra -l emmanuel-falana -P ~/passwords.txt -t 4 -I ssh://192.168.12.149 2>&1 | sed -E 's/(password: ).*/\1********/'
```

The `sed` at the end masks the cracked password in the terminal output, so it never lands in a screenshot or this repo.

![Round 1: Hydra finds the password](../assets/08-splunk-mini-soc/fig2-hydra-round1-success.png)
*Figure 2: Round 1. Hydra cracks the account in about 10 seconds: "1 valid password found" (password masked).*

---

## Step 5: Hunt the attack with SPL

**The raw evidence:**
```spl
index=main sourcetype=linux_secure "Failed password"
```

![Failed password events in Splunk](../assets/08-splunk-mini-soc/fig3-failed-password-events.png)
*Figure 3: 10 `Failed password` events in a single minute (1:33 PM), all from 192.168.12.106, all against the same account, on rapidly changing source ports: the signature of an automated tool.*

**Who's attacking?** Failed logins counted per source IP:
```spl
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| sort -count
```
- `rex` uses a regex named capture group to pull the attacker's IP out of the raw log line into a field called `src_ip`.
- `stats count by src_ip` tallies attempts per IP. Kali (`192.168.12.106`) was the only source, at the top.

**Did they get in?**
```spl
index=main sourcetype=linux_secure "Accepted password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| table _time, src_ip, host
```

![Accepted password from the attacker's IP](../assets/08-splunk-mini-soc/fig4-accepted-password.png)
*Figure 4: An `Accepted password` at 1:33:50 PM from the **same IP** that just failed 10 times. A burst of failures followed by a success from one source is a **confirmed compromise**, which is exactly what a SOC analyst escalates.*

---

## Step 6: Round 2, the same attack against fail2ban

I turned fail2ban back on (`sudo systemctl start fail2ban`, jail `sshd`, ban after 3 failures) and ran the **identical** Hydra command, with the correct password still in the list.

![Round 2: Hydra blocked](../assets/08-splunk-mini-soc/fig5-hydra-round2-blocked.png)
*Figure 5: Round 2. "0 valid password found." The same wordlist that cracked the account a few minutes earlier gets nowhere.*

![fail2ban banned Kali](../assets/08-splunk-mini-soc/fig6-fail2ban-banned.png)
*Figure 6: The defender's view: fail2ban counted 8 failures and **banned 192.168.12.106**.*

Why 8 failures and not 3? Hydra runs **4 parallel tasks** (`-t 4`), so several guesses were already in flight when the ban landed. Real attackers parallelize the same way, which is why a lockout threshold limits the damage rather than stopping it at an exact number.

---

## Step 7: See both rounds in one chart

```spl
index=main sourcetype=linux_secure "Failed password" | timechart span=1m count
```

![Two attack spikes](../assets/08-splunk-mini-soc/fig7-timechart-two-spikes.png)
*Figure 7: Two spikes. 1:33 PM: 10 failures with no defense (and a successful login). 1:46 PM: 8 failures, then nothing, because the attacker was banned.*

---

## Step 8: Build the dashboard

I saved three searches as panels on a Classic dashboard called **SSH Attack Monitor**:

| Panel | Search | Visualization |
|---|---|---|
| Failed SSH Logins Over Time | `timechart span=1m count` of failures | Column chart |
| Failed Logins by Source IP | `rex` + `stats count by src_ip` | Bar chart |
| Successful SSH Logins | `"Accepted password"` + `table _time, src_ip, host` | Table |

![SSH Attack Monitor dashboard](../assets/08-splunk-mini-soc/fig8-dashboard.png)
*Figure 8: The finished dashboard tells the whole incident at a glance: when the attack happened, who did it (18 failures from one IP), and that one login succeeded from that same IP.*

---

## Step 9: Automate the detection with an alert

A dashboard only helps if someone is looking at it. An alert does the watching for you. My detection rule:

```spl
index=main sourcetype=linux_secure "Failed password"
| rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count >= 3
```

*"Any single IP with 3 or more failed SSH logins."* Saved as alert **SSH Brute-Force Detected**:

| Setting | Value |
|---|---|
| Schedule | Cron `*/5 * * * *` (every 5 minutes) |
| Time range | Last 5 minutes (matches the schedule, so no gaps and no double counting) |
| Trigger | Number of results > 0, once per run |
| Action | Add to Triggered Alerts, severity High |

Then I attacked again at 2:37 PM to test it end to end:

![Triggered alert](../assets/08-splunk-mini-soc/fig9-triggered-alert.png)
*Figure 9: **The alert fired** on its 2:40 PM scheduled run: "SSH Brute-Force Detected," with no human watching. Detection is now automatic.*

---

## Problems & fixes (the real troubleshooting)

**1. Downloaded the wrong package.** The first Linux link I grabbed was `products/splunk/...splunk-10.6.2.5-linux-amd64.deb`, which is a *full second Splunk Enterprise server*, not the forwarder. The forwarder lives under `products/universalforwarder/...splunkforwarder-...deb` and is far smaller. *Lesson: read the URL path and the package name before installing; "Splunk" is a whole product family.*

**2. My first alert threshold was too high, so the test attack slipped under it.** I first wrote the rule as `count >= 5`. On the alert test, fail2ban banned Kali after only **4** failures, so the rule would never have matched. I lowered the threshold to `>= 3`, matching fail2ban's own `maxretry`, and the alert fired on the next run. *Lesson: this is **detection tuning**. A threshold has to fit how the attack actually looks in *your* environment. Here, once the defense works, the attacker never gets to 5, but 3+ failures from one IP in 5 minutes is still worth an alert, because it means fail2ban is actively fighting something.*

**3. The first alert was saved with the wrong schedule.** The Save As Alert dialog defaulted to "Run every week, Monday 6:00," which would have checked once a week and never caught the test. The fix was **Run on Cron Schedule**, `*/5 * * * *`, with a 5-minute time range. I then verified the saved alert's settings through Splunk's REST API (`saved/searches`) rather than trusting the form. *Lesson: always verify a detection is configured the way you think, then prove it by triggering it.*

**4. Log access permissions (avoided).** The forwarder runs as the unprivileged `splunkfwd` user, which can't read `/var/log/auth.log` by default. I added it to the `adm` group before starting it. Skipping this is the most common reason a forwarder connects but sends no data.

---

## Licensing note (keeping it honest)

Splunk's permanent **Free** license has **no alerting and no user authentication**. I ran this lab on the **60-day Enterprise trial**, which includes alerting. Splunk itself warns that the scheduled alert will stop running when the trial expires. The SPL, dashboard and detection logic carry over to any Splunk deployment.

---

## What I Learned

- **A SIEM turns scattered logs into one searchable story.** The same brute-force I found in Lab 06 by scrolling `journalctl` took three short SPL searches here, and the dashboard shows it instantly to anyone.
- **Failures followed by a success from the same IP is the key brute-force pattern.** Counting failures finds the attack; correlating them with an `Accepted password` from the same source proves the compromise.
- **Field extraction is everything.** `rex` with a named capture group turned raw text into a `src_ip` field I could count, chart and alert on.
- **Detection and prevention work together.** fail2ban *stopped* Round 2, but Splunk is what *showed* that it worked and what tells a human it's happening.
- **Alerts need tuning and testing.** My first threshold missed the real attack. A detection isn't done until you've triggered it and watched it fire.

---

## Next Steps

- Forward Suricata's `eve.json` from [Lab 09](09-suricata-network-ids.md) into Splunk and correlate network IDS alerts with these auth-log events.
- Add a correlation search: **N failures followed by a success from the same IP within X minutes**, as a single high-confidence "compromise" alert.
- Use `iplocation` and lookups to enrich attacker IPs, as a SOC does with real internet-facing logs.
- Ship fail2ban's own log (`/var/log/fail2ban.log`) so ban events appear in Splunk next to the attack.
- Rebuild the same detection in **Wazuh** and **Security Onion** and compare the three SIEMs.

---

## Skills Demonstrated

SIEM deployment (Splunk Enterprise) · log forwarding (Universal Forwarder, `inputs.conf`/`outputs.conf`) · **SPL** (`rex`, `stats`, `timechart`, `table`, `where`) · field extraction with regex · threat hunting · dashboard building · **scheduled alerting & detection tuning** · least-privilege firewall rules · Linux permissions for log collection · attack simulation (Hydra) · fail2ban validation · MITRE ATT&CK mapping

---

[← Back to repository index](../README.md)
