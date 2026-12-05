# Lab 03: SSH Server Deployment & Authentication Log Investigation

| | |
|---|---|
| **Type** | Blue team / log analysis (with a bit of server administration) |
| **Goal** | Stand up an SSH server, generate real authentication events, then investigate the logs like a SOC analyst |
| **Tools** | OpenSSH · `systemctl` · `journalctl` · Kali (as the client) |
| **Systems** | Ubuntu 24.04 (server, `192.168.12.149`) · Kali Linux (client, `192.168.12.250`) |

---

## Why this lab

Anyone can install SSH. What I actually wanted to practice is the **defender's side**: when someone tries to log into a server, what does that look like in the logs, and can I reconstruct what happened? So I deliberately generated a mix of good and bad login attempts and then investigated them from the logs alone — the core loop of a SOC analyst.

---

## Part 1: Deploying the SSH server

On the Ubuntu server:

```bash
sudo apt update
sudo apt install openssh-server    # install the OpenSSH daemon
sudo systemctl enable ssh          # start SSH automatically on boot
sudo systemctl start ssh           # start it now
sudo systemctl status ssh          # confirm it's running
```

| Command | What it does | Why |
|---|---|---|
| `apt install openssh-server` | Installs the SSH service | This is the thing that accepts remote logins |
| `systemctl enable ssh` | Marks the service to start at boot | A server that forgets to run after a reboot isn't much of a server |
| `systemctl start ssh` | Starts it immediately | So I don't have to reboot to test |
| `systemctl status ssh` | Shows service state + recent log lines | Confirms `active (running)` and gives a first peek at logs |

![systemctl status ssh showing active (running) and recent sshd log lines](../assets/03-ssh-investigation/ssh-service-and-logs.png)
*`systemctl status ssh` — the service is `active (running)`, and even here the recent-log preview already shows `Failed password` and PAM authentication lines from my test logins.*

---

## Part 2: Generating authentication events

From Kali, I deliberately produced one of each outcome a SOC would care about:

| # | Event | Command (from Kali) | Expected result |
|---|---|---|---|
| 1 | **Invalid username** | `ssh fakeuser@192.168.12.149` | Fails — user doesn't exist |
| 2 | **Valid user, wrong password** | `ssh emmanuel-falana@192.168.12.149` (bad password on purpose) | Fails — wrong credentials |
| 3 | **Successful login** | `ssh emmanuel-falana@192.168.12.149` (correct password) | Succeeds |

The point was to create a known "ground truth" so I could then check whether the logs let me reconstruct it accurately.

---

## Part 3: Investigating the logs

On the server, I pulled the SSH service logs:

```bash
sudo journalctl -u ssh
```

- **What it does:** `journalctl` reads the systemd journal; `-u ssh` filters to just the SSH unit.
- **Why:** instead of scrolling through everything the system logged, this shows only SSH's own records — exactly the authentication story I was after.

### What each event left behind

| My action | Log evidence | Interpretation |
|---|---|---|
| Invalid username | `Invalid user fakeuser` | A login used a username that doesn't exist on the system |
| | `Failed password for invalid user fakeuser` | Authentication failed for that non-existent user |
| Wrong password (real user) | `Failed password for emmanuel-falana` | A real account, but the credentials were wrong |
| Successful login | `Accepted password for emmanuel-falana` | A valid user authenticated successfully |

### Reconstructed timeline

| Event | Result |
|---|---|
| `fakeuser` login | **Failed** (invalid user) |
| Wrong-password login | **Failed** (bad credentials) |
| Correct-password login | **Successful** |

The logs matched my ground truth exactly — the authentication records were enough to reconstruct the full sequence of who tried to log in, how, and whether they got in.

---

## Why this matters for a SOC

The distinction the logs preserve is the one analysts live on:

- **`Invalid user …`** → the username doesn't exist. A burst of these from one source is classic **username enumeration / spray**.
- **`Failed password for <real user>`** → the account exists but the password was wrong. Many of these against one real account is a **brute-force / password-guessing** signal.
- **`Accepted password for …`** → a successful login. The one that matters most *after* a string of failures, because that's a possible **compromise**.

A real investigation chains these: lots of `Failed password` followed by an `Accepted password` from the same source IP is the pattern that turns "noise" into "incident."

---

## MITRE ATT&CK Mapping

| Observed in logs | Tactic | Technique |
|---|---|---|
| Failed logins against a valid account | Credential Access | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) |
| `Invalid user` attempts | Credential Access | [T1110.004 Credential Stuffing / user enumeration](https://attack.mitre.org/techniques/T1110/) |
| Valid remote SSH session | Initial Access / Lateral Movement | [T1021.004 Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/) |

---

## What I Learned

- **Every authentication attempt leaves a distinct fingerprint.** The log wording alone tells you whether the *username* or the *password* was the problem — and that difference drives the investigation.
- **`journalctl -u <service>` is the fast path.** Filtering to one unit turns a firehose into a readable story.
- **Logs let you reconstruct activity after the fact.** I recovered the exact order of events from records alone — which is the entire premise of incident investigation.
- **Generating your own events is a great way to learn detection**, because you know the ground truth and can check whether the evidence agrees.

---

## Next Steps

- Add [fail2ban](https://github.com/fail2ban/fail2ban) and watch it ban a source after repeated failures, then confirm the ban in its logs.
- Forward these logs to a SIEM (e.g. a free Wazuh/ELK stack) and build an alert for "N failed logins followed by a success."

---

## Skills Demonstrated

Linux administration · OpenSSH · `systemctl` service management · Log analysis · `journalctl` · Authentication/event investigation · Security monitoring · Reconstructing activity from evidence

---

[← Back to repository index](../README.md)
