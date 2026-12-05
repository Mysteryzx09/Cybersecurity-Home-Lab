# Lab 04: Cowrie SSH Honeypot Deployment

> [!NOTE]
> **Status: deployed and operational. Attacker-activity analysis is the planned next step** (see [Next Steps](#next-steps)). This writeup covers the build and the troubleshooting; the analysis will be added as its own section once collected.

| | |
|---|---|
| **Type** | Blue team / deception / tooling |
| **Goal** | Deploy a Cowrie SSH honeypot to capture login attempts and attacker activity for later investigation |
| **Tools** | Cowrie 3.1.9 · Python virtual environments · Git · Linux administration |
| **Systems** | Ubuntu 24.04 (honeypot host) · Kali Linux (analysis workstation) |

---

## Why a honeypot?

A honeypot is a system that exists *to be attacked*. It has no real purpose except to look tempting, so anything that interacts with it is suspicious by definition — which makes it an excellent, low-noise source of attacker behavior. [Cowrie](https://github.com/cowrie/cowrie) emulates an SSH (and telnet) service: it accepts logins, presents a fake shell, and records every command, credential, and downloaded file. I wanted hands-on experience with the kind of tool a SOC or DFIR analyst actually uses to study attacker activity.

---

## Environment

| Role | System |
|---|---|
| Honeypot host | Ubuntu 24.04 |
| Analysis workstation | Kali Linux |
| Honeypot software | Cowrie 3.1.9 |
| Hypervisor | Oracle VirtualBox |

---

## Deployment walkthrough

### 1. Install prerequisites

```bash
sudo apt install git python3 python3-pip python3-venv libssl-dev libffi-dev build-essential -y
```

Cowrie is Python and compiles some crypto libraries, so this pulls in Git, Python with venv support, and the build/SSL/FFI headers those libraries need.

### 2. Create a dedicated service user

```bash
sudo adduser cowrie
```

**Why:** the honeypot runs under its own unprivileged account, isolated from normal users. If anything about the honeypot were ever abused, it has as little access as possible — standard least-privilege practice for any exposed service.

### 3. Get the code and set up an isolated Python environment

```bash
git clone https://github.com/cowrie/cowrie.git
cd cowrie
python3 -m venv cowrie-env       # create an isolated Python environment
source cowrie-env/bin/activate   # activate it  → prompt shows (cowrie-env)
```

**Why a virtual environment:** it keeps Cowrie's Python packages separate from the system Python, so its dependencies can't break anything else on the box. Virtual environments are everywhere in security tooling, so this was worth getting comfortable with.

### 4. Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Problems encountered (and how I worked through them)

This is the part I'm most glad I documented — the deployment did *not* go smoothly, and working through it taught me more than a clean install would have.

### Problem 1 — old tutorials, newer software

Older guides said to start Cowrie with:

```bash
bin/cowrie start
```

which failed:

```text
No such file or directory
```

The current version of Cowrie has a different project layout — `bin/cowrie` no longer exists where the tutorials assumed.

### Problem 2 — `ModuleNotFoundError`

Trying to run Cowrie directly gave:

```text
ModuleNotFoundError
```

Cowrie's own package hadn't been installed *into* the virtual environment yet — the requirements were there, but the project itself wasn't importable.

### Troubleshooting — read the project, not more tutorials

Instead of trying more random commands, I investigated the actual project structure:

```bash
find . -iname "*cowrie*"     # locate the real entry points
cat pyproject.toml           # read how the project defines itself
```

- `find` revealed the real script path: `src/cowrie/scripts/cowrie.py`
- `pyproject.toml` confirmed the package name (`name = "cowrie"`) and that it's meant to be installed as a package

That told me the fix: install the project itself in editable mode.

### Resolution

```bash
pip install -e .    # install the local Cowrie project into the venv (editable)
```

```text
Successfully installed cowrie-3.1.9
```

> [!TIP]
> **The real lesson here:** when a tool won't start, reading its own config and source (`pyproject.toml`, the actual script paths) is faster and more reliable than retrying commands from an outdated blog post. Project documentation beats stale tutorials.

---

## Configuration & launch

```bash
cp src/cowrie/data/etc/cowrie.cfg.dist etc/cowrie.cfg   # create the main config from the template
ls etc                                                   # confirm cowrie.cfg exists
python -m cowrie.scripts.cowrie start                    # start the honeypot (new module path)
python -m cowrie.scripts.cowrie status                   # confirm it's running
```

```text
cowrie is running (PID: 32247)
```

The honeypot is up and listening, ready to record authentication attempts and shell activity.

---

## Safe-deployment note

> [!WARNING]
> A honeypot is deliberately attractive to attackers, so **where** you run it matters. For a home lab the safe choices are an isolated/internal VirtualBox network (collect attacks generated from my own Kali box) or a disposable cloud VM that's firewalled off from everything I care about — **never** port-forwarded straight onto my home LAN. I'm treating this as an internal lab sensor first and will only consider internet exposure on a throwaway cloud host.

---

## MITRE ATT&CK (what this sensor is built to catch)

Once collecting, Cowrie is positioned to observe:

| Attacker behavior Cowrie records | Tactic | Technique |
|---|---|---|
| Login attempts / credential guessing | Credential Access | [T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) |
| Commands run in the fake shell | Execution | [T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) |
| Tools/malware pulled onto the host | Command & Control | [T1105 Ingress Tool Transfer](https://attack.mitre.org/techniques/T1105/) |

---

## What I Learned

- **Not every tutorial matches the current software.** Cowrie's structure changed, and the deployment hinged on noticing that rather than fighting the error.
- **Virtual environments are a core skill**, not an afterthought — most security tooling assumes them.
- **Least privilege starts at install time** — a dedicated `cowrie` user is a small step that limits blast radius.
- **Troubleshooting is most of the job.** Getting the service to run took longer than everything else combined, and that's realistic.

---

## Next Steps

This is where the honeypot becomes a real investigation, mirroring what I did in [Lab 03](03-ssh-deployment-and-auth-investigation.md):

1. Generate attacker activity against it from Kali — logins, shell commands, a simulated tool download.
2. Analyze Cowrie's structured logs (`var/log/cowrie/cowrie.json`) — top usernames/passwords tried, commands run, any files fetched.
3. Write up the findings as a SOC-style incident report, with an attacker timeline and ATT&CK mapping.

---

## Skills Demonstrated

Linux administration · Python virtual environments · Git · Service deployment · Root-cause troubleshooting · Reading project config/source · Security monitoring · Deception technology · Least-privilege design

---

[← Back to repository index](../README.md)
