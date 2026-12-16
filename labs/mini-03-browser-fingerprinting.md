# Mini-Lab 03: Browser Fingerprinting Showdown (Chrome vs Brave vs LibreWolf)

> [!NOTE]
> **Status:** complete. I tested three browsers on my own laptop against public fingerprinting test sites. My public IP is redacted in every figure.

| | |
|---|---|
| **Type** | 🔵 Blue: privacy / OPSEC (how trackers identify a browser, and which defenses work) |
| **Goal** | Measure how identifiable each browser is, and whether its fingerprint **survives a full restart** |
| **Tools** | [EFF Cover Your Tracks](https://coveryourtracks.eff.org) · [BrowserLeaks Canvas](https://browserleaks.com/canvas) · [BrowserLeaks WebRTC](https://browserleaks.com/webrtc) |
| **Browsers** | Google Chrome 159 · Brave 1.101 (Chromium 159) · LibreWolf 162 (Firefox 162). All on default settings, Windows 11 |
| **ATT&CK** | [T1592.004: Gather Victim Host Information: Client Configurations](https://attack.mitre.org/techniques/T1592/004/) (the reconnaissance technique fingerprinting performs) |

---

## Why this lab

Cookies are easy to clear. **A fingerprint is not.** A site can run a few lines of JavaScript and read:
- your screen and window size
- your installed fonts
- your timezone and language list
- how your graphics stack draws an image

Combined, these often make your browser **unique**, with no cookie needed. The same data is useful to an attacker doing reconnaissance (T1592.004), for example a drive-by page that only serves its exploit to one browser, OS and language.

I wanted to know three things:
1. How unique is a default browser?
2. **Does the fingerprint survive closing and reopening the browser?** That's what makes tracking across visits possible.
3. Which defensive strategy actually works?
   - **randomizing:** Brave's "farbling" adds random noise to fingerprint values
   - **standardizing:** LibreWolf's `resistFingerprinting` reports common, generic values so users look alike

**My prediction before testing:**
- Chrome: unique and stable.
- Brave: randomized every session.
- LibreWolf: blends into the crowd, not unique.

---

## Method

I ran the same three tests in each browser, Chrome first as the baseline:

1. **EFF Cover Your Tracks.** Tests whether ads and invisible trackers are blocked, how unique the fingerprint is, and how many "bits of identifying information" each attribute gives away.
2. **BrowserLeaks Canvas.** Records the canvas signature, then I **fully closed the browser, reopened it and re-ran the test**. If the signature is the same, the browser can be tracked across visits.
3. **BrowserLeaks WebRTC.** Checks whether WebRTC leaks a local or real IP address.

> **What "bits" mean:** each bit halves the crowd you hide in. Thirty-three bits is enough to single out one person on Earth. Cover Your Tracks maxes out at **18.28 bits**, which means "unique in our dataset of ~319,000 browsers" (2^18.28 ≈ 319,000).

---

## Results at a glance

| | Chrome | Brave | LibreWolf |
|---|---|---|---|
| Blocks tracking ads / invisible trackers | ❌ / ❌ | ✅ / ✅ | ✅ / ✅ |
| EFF fingerprint verdict | **Unique** | **Randomized** | **Unique** (!) |
| Canvas signature after a full restart | **Identical** (trackable) | Changed | Changed |
| Timezone reported | Real (America/New_York) | Real (UTC−5 offset) | **Spoofed** (Atlantic/Reykjavik = UTC) |
| Accept-Language header | Full personal list (4 languages) | Trimmed to `en-US,en` | `en-US,en` |
| WebRTC IP leak | None | None | None |

**Bottom line:**
- **Chrome** leaks a stable, unique ID.
- **Brave** is unique on any one visit, but the ID changes every session, so trackers can't link visits together.
- **LibreWolf** proved my prediction wrong. The reason is the most interesting finding of the lab (see below).

---

## Walkthrough

### Chrome: the baseline (unique and stable)

![Chrome Cover Your Tracks verdict](../assets/mini-03-browser-fingerprinting/fig1-chrome-unique.png)
*Figure 1: Chrome on defaults. It blocks no tracking ads and no invisible trackers, and has a fingerprint unique among 319,217 browsers tested in the last 45 days.*

The detailed view showed which attribute did the damage. It wasn't something exotic. It was the **language header**:

![Chrome Accept-Language header](../assets/mini-03-browser-fingerprinting/fig2-chrome-accept-language.png)
*Figure 2: The `Accept-Language` header lists English plus three Spanish variants. **That header alone was 18.28 bits: unique by itself.** For comparison, the User-Agent string was only 5.95 bits (1 in 62).*

One ordinary personal setting, adding languages, made this browser one of a kind. Chrome sends that list to **every** site in **every** request header, so a site doesn't even need JavaScript to read it.

![Chrome canvas before and after restart](../assets/mini-03-browser-fingerprinting/fig3-chrome-canvas-persistent.png)
*Figure 3: The canvas signature `8C781E6C…` was **identical after a full restart**. Sixty-six other browsers share it, so it isn't unique alone. Combined with the language header, timezone and fonts, though, it's a stable ID that survives clearing cookies.*

### Brave: randomize everything

![Brave Cover Your Tracks verdict](../assets/mini-03-browser-fingerprinting/fig4-brave-randomized.png)
*Figure 4: Brave on defaults: "strong protection against Web tracking." It blocks ads and invisible trackers, and its **fingerprint is randomized**.*

![Brave canvas before and after restart](../assets/mini-03-browser-fingerprinting/fig5-brave-canvas-randomized.png)
*Figure 5: The canvas signature **changed after a restart** (`A9AFCC…` became `D0896A…`). Each one was "100% unique," but a fingerprint that changes every session is useless for linking visits.*

Brave also **trimmed the language header** to `en-US,en`, even though it uses the same Chromium engine and the same OS profile as Chrome. That removed the single attribute that made Chrome unique. Plugin details showed up as "randomized by first party domain," which means each website sees different values.

### LibreWolf: standardize, but I wasn't in the crowd

![LibreWolf Cover Your Tracks verdict](../assets/mini-03-browser-fingerprinting/fig6-librewolf-unique.png)
*Figure 6: LibreWolf blocks ads and trackers (uBlock Origin is built in), but the EFF still rated the **fingerprint as unique**. My prediction was wrong.*

![LibreWolf timezone and window size](../assets/mini-03-browser-fingerprinting/fig7-librewolf-timezone-window.png)
*Figure 7: This shows **why**. The timezone was successfully spoofed to `Atlantic/Reykjavik` (UTC), which hides my real location. But the **window size `958x918`** was worth **15.7 bits (1 in 53,214)**, because I had the window snapped to half the screen.*

![LibreWolf canvas before and after restart](../assets/mini-03-browser-fingerprinting/fig8-librewolf-canvas-randomized.png)
*Figure 8: LibreWolf's canvas also **changed after the restart**. Note the image is just 8 colors and about 390 bytes, versus about 220 colors and 5.6 KB in Chrome. LibreWolf draws a noise image instead of the real rendering, so the canvas reveals nothing about my GPU.*

**Why "standardize" failed here:** the strategy only works if **you look exactly like everyone else using it**. Three things broke that:
1. **The crowd is small.** LibreWolf has far fewer users than Chrome, so a Firefox 162 User-Agent alone narrowed me to 1 in 70.
2. **The window size was unusual.** A snapped half-screen window is rare. Tor Browser handles this with **letterboxing**, which rounds the window to standard sizes. In LibreWolf that's a separate setting.
3. **One snapshot can't separate rare from stable.** The EFF score measures how rare I am right now. My window size changes whenever I resize, and the canvas changes every restart, so a tracker would have a harder time linking my visits than the "unique" label suggests. Still, "unique" is a worse result than I predicted.

### WebRTC: no leaks anywhere

![WebRTC leak test](../assets/mini-03-browser-fingerprinting/fig9-webrtc-no-leak.png)
*Figure 9: All three browsers showed **No Leak**: no local LAN IP was exposed (LibreWolf shown, public IP redacted). Modern browsers hide local addresses behind random mDNS names.*

WebRTC leaks matter most **on a VPN**. A leaking browser can reveal your real IP behind the tunnel. That connects to [Mini-Lab 01](mini-01-home-network-traffic-mitm.md), where a VPN was the fix for ARP-spoofing surveillance. A VPN only helps if the browser doesn't leak around it.

---

## Re-test: LibreWolf with letterboxing

To test my explanation, I changed **exactly one variable**: I set `privacy.resistFingerprinting.letterboxing = true` and kept the window snapped to half the screen, as in the first run.

![LibreWolf letterboxing re-test](../assets/mini-03-browser-fingerprinting/fig10-librewolf-letterboxing-retest.png)
*Figure 10: With letterboxing on, the window size was rounded from `958x918` to **`800x900`**. That cut it from **15.7 bits (1 in 53,214)** to **10.45 bits (1 in 1,395)**, and the EFF verdict moved from **unique** to **nearly unique**. The canvas still changed after a restart (`4029D340…` → `83E01DD1…`).*

| | Letterboxing OFF | Letterboxing ON |
|---|---|---|
| EFF verdict | Unique | **Nearly unique** |
| Window size reported | 958x918 (15.7 bits) | 800x900 (10.45 bits) |
| Canvas after restart | Changed | Changed |

**The hypothesis was partly confirmed.** Window size was the main problem, and rounding it made the crowd for that attribute about 38x bigger. It still didn't reach "not unique," because **few people use letterboxing**, so even the rounded sizes are uncommon in EFF's dataset. That's the small-crowd limit of the standardize strategy, and it's why Tor Browser, with a huge crowd of identical users, does it best.

**Updated verdict:** **Brave still wins on fingerprinting**, since "randomized" is the best result the test gives. LibreWolf with letterboxing is now close behind, and it beats Brave on **location hiding** (spoofed timezone) and **canvas protection** (fully fake image instead of noised real image).

---

## Problems & Fixes

### Problem: my hypothesis about LibreWolf was wrong
I expected LibreWolf to "blend in." It scored unique. Instead of brushing it off, I opened the detailed view and found the cause: the window-size attribute (Figure 7). That changed the takeaway. **Standardization is only as good as the crowd you're in, and one unusual setting breaks it.** I then enabled letterboxing and re-tested, and the verdict improved to "nearly unique" (see [Re-test](#re-test-librewolf-with-letterboxing)).

### Problem: "unique" doesn't always mean "trackable"
Both Brave and LibreWolf produced "100% unique" canvas signatures. At first that looks bad. The restart test is what showed the real story: those values **changed every session**. A fingerprint has to be both **unique and stable** to track someone. Measuring uniqueness without testing stability would have given the wrong conclusion.

### Problem: my public IP was visible in the screenshots
The WebRTC page prints your public IP. I redacted it in every published figure before committing.

---

## What I Learned

- **Fingerprinting needs no cookies and no permission.** It just reads what the browser already reports to every site.
- **One personal setting can make you unique.** My language list alone did it in Chrome. Customization is a privacy cost.
- **There are two defensive strategies:**
  - **Randomize** (Brave): be different every time, so you can't be linked across visits.
  - **Standardize** (LibreWolf / Tor Browser): be the same as everyone, so you can't be singled out. Standardizing needs a big crowd and disciplined settings.
- **Stability matters as much as uniqueness.** Always test a fingerprint across a restart.
- **Blocking trackers and resisting fingerprinting are different defenses.** LibreWolf did the first perfectly and the second only partly.
- **Attackers use fingerprints too.** In reconnaissance (T1592.004), an attacker uses your browser and language to decide what to serve you. Defenders use the same data in fraud detection.

## Next Steps

- [x] Re-test LibreWolf with **letterboxing enabled**: unique → nearly unique.
- [ ] Re-test LibreWolf with letterboxing **and a maximized window**.
- [ ] Re-test Brave with Shields set to **Aggressive** fingerprint blocking.
- [ ] Add [amiunique.org](https://amiunique.org) as a second dataset to cross-check EFF's numbers.
- [ ] Test **Tor Browser** as the gold standard for "standardize."

## Skills Demonstrated

Browser fingerprinting analysis · privacy and OPSEC evaluation · hypothesis-driven testing with a control (Chrome baseline) · stability vs uniqueness reasoning · HTTP header analysis (`Accept-Language`, `User-Agent`) · canvas and WebRTC leak testing · MITRE ATT&CK mapping (T1592.004) · evidence redaction
