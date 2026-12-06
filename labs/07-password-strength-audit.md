# Mini-Lab 07: Password Strength Audit with John the Ripper

> [!NOTE]
> A short follow-up to the [Purple Team lab](06-purple-team-ssh-bruteforce.md). After brute-forcing an account over the network, I wanted to answer a different question — *how strong is the password itself?* — the proper way: **offline hash cracking** against my own account. All on my own systems.

| | |
|---|---|
| **Type** | 🔵 Blue team / password auditing |
| **Goal** | Measure a real account's password strength by cracking its stored hash offline |
| **Tools** | John the Ripper · `scp` · `/etc/shadow` |
| **Systems** | Ubuntu (hash source) · Kali (cracking) |

---

## Why offline cracking is the *real* test

In the purple team lab, Hydra "cracked" the account — but only because I'd put the real password in the wordlist on purpose, to demo the attack/detect/defend loop. **That proved nothing about password strength.** It just showed Hydra can read a file.

The honest way to measure strength is how a real attacker does it after stealing a password database: take the **hash** and crack it **offline** — no network, no login prompts, no rate-limiting, no fail2ban. Just raw guessing against the stored hash as fast as the hardware allows. If it falls quickly, the password is weak. If it survives, it isn't.

🎯 **MITRE ATT&CK:**
- [T1003.008 — OS Credential Dumping: /etc/passwd and /etc/shadow](https://attack.mitre.org/techniques/T1003/008/) (reading the hash)
- [T1110.002 — Brute Force: Password Cracking](https://attack.mitre.org/techniques/T1110/002/) (offline cracking)

---

## Step 1: Get the hash

Linux stores password hashes in `/etc/shadow` (readable only by root). On **Ubuntu**, I pulled my own account's line:

```bash
sudo grep "^emmanuel-falana:" /etc/shadow
```

The field after the username was the hash. The prefix tells you the algorithm:

| Prefix | Algorithm | Notes |
|---|---|---|
| `$1$` | MD5 | Ancient, weak — avoid |
| `$6$` | **sha512crypt** | ← **mine.** SHA-512, 5000 iterations — a slow, salted hash |
| `$y$` | yescrypt | Current Ubuntu default — even stronger |

Mine was **`$6$` (sha512crypt)** — a deliberately *slow* hash, which matters a lot (see below).

Then I moved just that line to Kali over SSH — reusing the service from my [SSH lab](03-ssh-deployment-and-auth-investigation.md) instead of fiddling with clipboards:

```bash
# Ubuntu: write the hash to a readable file
sudo grep "^emmanuel-falana:" /etc/shadow | sudo tee /tmp/hash.txt
# Kali: pull it over
scp emmanuel-falana@192.168.12.149:/tmp/hash.txt ~/hash.txt
```

> [!WARNING]
> The actual hash value is **not** shown in this writeup. A password hash is credential material — publishing it would let anyone crack it offline at their leisure. Screenshots that exposed the full hash were deliberately kept out of this repo.

---

## Step 2: Crack it

On **Kali**, I ran John against the hash:

```bash
john hash.txt
```

John auto-detected the hash type and worked through its default attack sequence: **single mode** (guesses built from the username and account info) → its **built-in wordlist** → **incremental** mode (brute-forcing character combinations).

![John detecting sha512crypt and starting](../assets/07-password-audit/fig1-john-start-sha512.png)
*Figure 1: John loads the hash, correctly identifies it as `sha512crypt` (`$6$`, 5000 iterations), and begins cracking.*

---

## Step 3: The result

I let it run for **13 minutes**, then checked:

```bash
john --show hash.txt
```

![john --show reporting nothing cracked](../assets/07-password-audit/fig2-john-show-none.png)
*Figure 2: `0 password hashes cracked, 1 left` — John never guessed it.*

![John status at 13 minutes, 0 cracked, now in incremental mode](../assets/07-password-audit/fig3-john-13min-held.png)
*Figure 3: Status after **13:17** — `0g` (nothing cracked) at ~**1,893 guesses/second**, having already cleared single mode and the built-in wordlist and moved into incremental brute-force. ~1.5 million attempts, no hit.*

**Verdict: the password held.** It wasn't in John's default wordlist, wasn't derivable from my username, and survived ~1.5 million incremental guesses. It is clearly **not a trivially weak password** — which corrects my earlier assumption that it would fall easily.

---

## The big lesson: slow hashes are a defense

The crack rate — **~1,893 guesses/second** — is the real story. That's *painfully slow* for an attacker, and it's by design:

| Hash type | Rough offline crack speed (single machine) | Why |
|---|---|---|
| Raw MD5 / SHA-1 (unsalted) | **billions/sec** | Fast, no salt, built for speed not security |
| **sha512crypt (`$6$`)** | **~thousands/sec** | 5000 iterations deliberately slow it down |
| yescrypt (`$y$`) | even slower | memory-hard, tuned against GPUs |

The same password behind a raw-MD5 hash might fall in seconds; behind sha512crypt it survived 13 minutes and barely scratched the keyspace. **The hashing algorithm is doing defensive work** — which is why modern systems use slow, salted hashes and why dumping a database of *fast*-hashed passwords is so much more dangerous.

---

## Honest limitations

Keeping this real, because a good analyst states what a test *didn't* prove:

- I ran John's **default** attack, not the full **`rockyou.txt` (14M) + mangling rules** run — so this rules out common and short passwords, not a determined, GPU-accelerated attack with huge wordlists.
- 13 minutes on one CPU is a small slice of the keyspace. "Held for 13 min" ≠ "uncrackable."
- A real audit would also run `john --wordlist=/usr/share/wordlists/rockyou.txt --rules` and ideally hashcat on a GPU.

**Bottom line:** the password is *not* weak in the obvious ways, but "survived a short default run" is a floor, not a guarantee.

---

## What I Learned

- **Online vs. offline cracking are completely different tests.** Hydra tests a login; John tests the *password itself*. Only the offline test measures real strength — and only if you don't seed the answer.
- **The hash algorithm matters as much as the password.** A slow, salted hash (`$6$`/`$y$`) turns "billions/sec" into "thousands/sec," buying enormous defensive margin.
- **State what a test doesn't prove.** Surviving a 13-minute default run is meaningful but limited — overclaiming ("uncrackable!") would be the kind of mistake that undermines a report.
- **`/etc/shadow` is the crown jewels.** This whole exercise depends on reading it — which is exactly why it's root-only and why credential-dumping is a high-severity event.

---

## Next Steps

- Re-run with the full `rockyou.txt` + rules, and try hashcat on a GPU, for a thorough audit.
- Deliberately set a *weak* password on a throwaway account and crack it — to see the contrast (it should fall in seconds) and make the lesson concrete.

---

## Skills Demonstrated

Password auditing · John the Ripper · hash formats (sha512crypt / yescrypt) · offline cracking methodology · secure file transfer (`scp`) · honest reporting of test scope · MITRE ATT&CK mapping

---

[← Back to repository index](../README.md)
