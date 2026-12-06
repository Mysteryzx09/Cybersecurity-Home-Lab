# Lab 06: Purple Team — SSH Brute-Force Attack & Defense

> [!IMPORTANT]
> **Authorized, isolated lab.** Both machines are mine, on my own lab network. A brute-force tool pointed at a host you don't own is exactly the kind of activity that gets logged and investigated — everything here stayed between my own VMs.

| | |
|---|---|
| **Type** | 🟣 Purple team (offense + defense in one exercise) |
| **Goal** | Brute-force an SSH account, detect the attack in the logs, deploy a control, and prove it stops a repeat |
| **Tools** | Hydra · OpenSSH · `journalctl` · fail2ban |
| **Attacker** | Kali Linux (`192.168.12.106`) |
| **Target** | Ubuntu 24.04, OpenSSH server (`192.168.12.149`), user `emmanuel-falana` |

---

## Why this lab

My other labs are either pure offense ([Metasploitable pentest](05-metasploitable2-pentest.md)) or pure defense ([SSH log investigation](03-ssh-deployment-and-auth-investigation.md)). This one ties both sides together on the same host, in one sitting:

1. 🔴 **Attack** it like an adversary would,
2. 🔵 **Detect** the attack the way a SOC analyst would,
3. 🟣 **Respond** by deploying a control, then re-attack to **prove it works**.

That full attack → detect → defend → verify loop is what makes it a *purple* team exercise rather than just a red or blue one.

---

## Topology

```mermaid
flowchart LR
    K["🐉 Kali<br/>192.168.12.106<br/>Attacker (Hydra)"] -- "SSH brute-force<br/>(T1110)" --> U["🐧 Ubuntu 24.04<br/>192.168.12.149<br/>OpenSSH + fail2ban"]
    U -- "auth logs → journalctl" --> B["🔵 Analyst view"]
```

---

## Phase 0: Setup & Recon

Confirmed both VMs were up and could reach each other, and that SSH was listening on the target.

```bash
# On Ubuntu (target)
ip addr | grep "inet "          # → 192.168.12.149/24
sudo systemctl status ssh       # → ssh.service active (running)
```

![Target IP and SSH service status](../assets/06-purple-team/fig1-recon-target.png)
*Figure 1: Target Ubuntu box at 192.168.12.149 with OpenSSH active and running.*

The attacker box (Kali) sat at `192.168.12.106`, confirmed reachable with `ping`.

---

## Phase 1: 🔴 The Attack (SSH Brute-Force)

### Building the wordlist

I created a small password list (`passwords.txt`) of common weak passwords, with the account's **real password placed last**. Putting it at the end means the tool works through a realistic run of failures before the hit — which gives the blue phase a complete, believable pattern to detect.

```text
password
123456
admin
letmein
ubuntu
kali
toor
password123
qwerty
welcome
<real password — redacted>
```

> [!NOTE]
> The real password is intentionally **not** shown here. In a lab it's fine to include it in the file; in documentation it never belongs in the repo.

### Running Hydra

```bash
hydra -l emmanuel-falana -P passwords.txt -t 4 -V 192.168.12.149 ssh
```

| Part | What it does | Why |
|---|---|---|
| `-l emmanuel-falana` | Single **l**ogin name to target | Attacking a *known valid* user makes the logs realistic — "failed password for a valid user" rather than "invalid user" |
| `-P passwords.txt` | **P**assword list to try (capital = file) | The guesses |
| `-t 4` | 4 parallel tasks | Fast enough to demo, gentle enough that SSH doesn't choke |
| `-V` | **V**erbose — print every attempt | So each guess is visible as it happens |
| `192.168.12.149 ssh` | Target + service | Hydra's `host service` syntax |

Hydra worked through all 11 guesses and cracked the account:

![Hydra brute-force in progress](../assets/06-purple-team/fig2-hydra-round1.png)
*Figure 2: Hydra running against the target — 11 login tries, each guess printed as it's attempted. (Only the decoy passwords are shown; the successful line is redacted.)*

> [!WARNING]
> **A weak password fell in seconds.** The only thing standing between the attacker and the account was password strength — there was no rate-limiting, no lockout, nothing slowing the guessing down. That's the gap Phase 3 closes.

🎯 **MITRE ATT&CK:** [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/)

---

## Phase 2: 🔵 Detection (Reading the Logs)

Now I switch to the analyst's chair. The attack I just ran has to be *findable* in the logs — and it is, loudly.

### The wall of failures

```bash
sudo journalctl -u ssh --since "1 hour ago" | grep "Failed password"
```

![Failed password log entries](../assets/06-purple-team/fig3-failed-logins.png)
*Figure 3: A rapid burst of `Failed password for emmanuel-falana from 192.168.12.106` — many attempts within the same few seconds, all from one source IP. That timing and volume is the signature of an automated tool, not a human fat-fingering a password.*

### Quantifying it, and finding the breach

```bash
sudo journalctl -u ssh --since "1 hour ago" | grep -c "Failed password"   # count
sudo journalctl -u ssh --since "1 hour ago" | grep "Accepted password"    # the success
```

![Failure count and the accepted login](../assets/06-purple-team/fig4-count-and-accepted.png)
*Figure 4: **20 failed attempts**, followed by an `Accepted password for emmanuel-falana from 192.168.12.106`. A successful login from the exact same IP that just produced 20 failures is the textbook fingerprint of a brute-force compromise.*

### What the analyst concludes

| Evidence | Reading |
|---|---|
| 20 × `Failed password`, same user, same IP, seconds apart | Automated password-guessing against a valid account |
| `pam_unix(sshd:auth): authentication failure … rhost=192.168.12.106` | Confirms the source and that PAM rejected each bad credential |
| `Accepted password … from 192.168.12.106` right after | **The account was compromised** — the attacker guessed correctly |

This is the whole reason the [SSH investigation lab](03-ssh-deployment-and-auth-investigation.md) matters: the difference between `Failed` and `Accepted`, tied to a source IP and a timeline, is what turns raw logs into an incident.

---

## Phase 3: 🟣 Response (Deploy fail2ban)

Detection is good; stopping it is better. **fail2ban** watches the auth logs and automatically firewalls off any IP that fails too many times.

```bash
sudo apt update && sudo apt install fail2ban -y
sudo nano /etc/fail2ban/jail.local
```

```ini
[sshd]
enabled = true
backend = systemd
maxretry = 3
findtime = 10m
bantime = 10m
```

| Setting | Meaning |
|---|---|
| `maxretry = 3` | Ban after 3 failures… |
| `findtime = 10m` | …within a 10-minute window |
| `bantime = 10m` | Ban lasts 10 minutes |
| `backend = systemd` | **Read the systemd journal** instead of a log file (see below) |

### 🔧 Troubleshooting: the socket error

On the first start, `fail2ban-client status sshd` failed with:

```text
Failed to access socket path: /var/run/fail2ban/fail2ban.sock. Is fail2ban running?
```

The service had crashed on startup. The cause is a common one on **Ubuntu 24.04**: fail2ban's default SSH jail expects to read `/var/log/auth.log`, but modern Ubuntu sends SSH logs to the **systemd journal** instead — so fail2ban couldn't find its log source and died. Adding `backend = systemd` points it at the journal (the same place my `journalctl` detection was reading), and it came up cleanly.

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

![fail2ban baseline status](../assets/06-purple-team/fig5-fail2ban-baseline.png)
*Figure 5: The `sshd` jail active and healthy — `Currently banned: 0`. Baseline before the re-attack.*

🛡️ **MITRE ATT&CK mitigation:** [M1036 — Account Use Policies](https://attack.mitre.org/mitigations/M1036/) (automated lockout of a misbehaving source).

---

## Phase 4: 🔴 Re-Attack & ✅ Verify

The real test: run the **exact same Hydra command, with the same wordlist that already worked once.** If the control is real, it should fail this time.

```bash
hydra -l emmanuel-falana -P passwords.txt -t 4 -V 192.168.12.149 ssh
```

![Hydra blocked on the second run](../assets/06-purple-team/fig6-hydra-round2-blocked.png)
*Figure 6: Second run — Hydra finishes with **`0 valid password found`**. The real password was still in the list, but after 3 failures fail2ban firewalled Kali, so the remaining guesses never reached the SSH service. The attack that succeeded in Phase 1 was stopped cold.*

```bash
sudo fail2ban-client status sshd
```

![fail2ban ban confirmed](../assets/06-purple-team/fig7-fail2ban-ban.png)
*Figure 7: **`Currently banned: 1`** with **`192.168.12.106`** (Kali) in the banned IP list. The defender's view of the control doing its job.*

> To reset the lab afterward: `sudo fail2ban-client set sshd unbanip 192.168.12.106`

---

## Before vs. After

| | Phase 1 (no control) | Phase 4 (fail2ban) |
|---|---|---|
| Same attack, same wordlist | ✅ ran all 11 guesses | ⛔ cut off after 3 |
| Account outcome | 🔴 **Compromised** | 🟢 **Protected** |
| Attacker IP | free to keep trying | 🚫 banned (`192.168.12.106`) |
| Hydra result | password cracked | `0 valid password found` |

One config change turned a successful compromise into a blocked, logged, auto-banned attempt.

---

## MITRE ATT&CK Summary

| Phase | Tactic | Technique / Mitigation |
|---|---|---|
| Brute-force guessing | Credential Access | [T1110 — Brute Force](https://attack.mitre.org/techniques/T1110/) |
| Successful SSH login after cracking | Lateral Movement / Initial Access | [T1021.004 — Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/) |
| fail2ban auto-ban | Mitigation | [M1036 — Account Use Policies](https://attack.mitre.org/mitigations/M1036/) |

---

## What I Learned

- **Weak passwords are the whole ballgame on an exposed SSH service.** With no rate-limiting, a tiny wordlist cracked a real account in seconds.
- **A brute-force is loud.** 20 failures from one IP in a few seconds is trivially detectable — the hard part isn't *seeing* it, it's *responding* before the `Accepted password` line appears.
- **Detection and prevention can share one data source.** Both my `journalctl` hunting and fail2ban read the systemd journal — which is also exactly why the `backend = systemd` fix mattered.
- **Verifying a control is as important as deploying it.** Re-running the identical attack and getting `0 valid password found` is the proof. "I installed fail2ban" is a claim; "the same attack that worked now returns nothing and the IP is banned" is evidence.
- **Seeing both sides makes each side sharper.** Running the attack taught me exactly what the defense needs to catch, and building the defense taught me what the attack has to defeat.

---

## Next Steps

- Add **email/Slack alerting** on a ban so detection becomes notification, not just a log entry.
- Enforce **key-based authentication** and disable password login entirely — removing the attack surface instead of only slowing it down.
- Forward these events to a SIEM (Wazuh/ELK) and build a "N failures → success from same IP" correlation rule.

---

## Skills Demonstrated

Offensive security (Hydra, credential attacks) · Blue-team log analysis (`journalctl`) · Incident detection & triage · Security hardening (fail2ban) · Troubleshooting · MITRE ATT&CK mapping · End-to-end purple-team methodology

---

[← Back to repository index](../README.md)
