# cybersecurity-portfolio
For class
I came to cybersecurity the way a lot of people do: by taking things apart to see how they worked, then realizing I was more interested in *how they broke*. The first time I understood a system well enough to make it do something it was never meant to do, I was hooked — that mix of deep technical puzzle-solving and real-world consequence is what pulled me in and what keeps me here.

What I enjoy most is the moment a protocol or a binary stops being a black box and becomes something I understand well enough to predict, verify, and ultimately defeat. I gravitate toward the hands-on end of the field — reverse engineering, network forensics, password cracking, and applied cryptography — because it rewards curiosity and persistence in equal measure. This portfolio collects some of the work I'm proudest of as I build toward a career in offensive security and incident response.

## Reflecting on My CTF Experience

Competing in Capture the Flag events has been the fastest way I've found to build real, tested skill across the whole exploitation chain. In a single competition I'll move from cracking password hashes, to pulling apart encrypted network traffic packet by packet, to reverse-engineering a stripped binary, to escalating privileges on a Linux host — and each challenge forces me to actually *understand* the underlying mechanism rather than lean on a tool I can't explain.

Three habits came directly out of that experience and now shape how I approach every problem:

- **Proof over guessing.** I don't trust a result until it's cryptographically verified or reproduced end to end. CTFs broke me of the habit of accepting a plausible-looking answer.
- **Build the tool when the tool doesn't exist.** Several challenges simply didn't yield to standard utilities. The way through was to write a custom cracker or parser — and to validate it against a known-good control before trusting a single result.
- **Dead ends are progress.** Methodically eliminating hypotheses is what makes the real answer obvious. Documenting what *didn't* work is as valuable as documenting what did.

Those habits — verify everything, build what you need, document as you go — are the ones I carry out of CTFs and into real engagements.

## CTF Highlights

> These write-ups are from non-NCL CTF practice. In keeping with NCL policy, I do **not** publish challenge-specific write-ups for NCL events — that experience is showcased through my official score reports (below).

### Recovering a Wi-Fi WPS PIN by Hand (Pixie-Dust)

Given only a partial WPS registration handshake (messages M1–M3) and the registrar's Diffie-Hellman private key, I recovered a TP-LINK access point's full 8-digit WPS PIN — a problem that off-the-shelf tooling (`pixiewps`) could not solve, because the capture used a non-standard hash construction.

**Approach:**
- **Parsed the handshake** into WPS attribute TLVs to pull the AP's MAC, manufacturer, model, and the 1536-bit DH public keys.
- **Derived the WPS `AuthKey`** from the supplied registrar DH private key (DHKey → KDK → WPS KDF), then **proved it was correct** by recomputing the M2 and M3 message authenticators — both matched exactly, which locked down every cryptographic input.
- **Cracked a weak PRNG:** the AP's "random" nonces came from a time-seeded linear congruential generator. I brute-forced the 32-bit seed against the enrollee nonce, then read the enrollee secret nonces (`E-S1` / `E-S2`) straight out of the generator's output stream.
- **Brute-forced the two PIN halves** (10⁴ each) against `E-Hash1` / `E-Hash2`, after determining by hand that the challenge fed the raw ASCII PIN digits into the hash instead of the standard hashed PSK.

**Result:** the full PIN, verified by two independent HMAC-SHA256 matches **and** a valid WPS checksum — a false-positive probability of roughly 10⁴ / 2²⁵⁶, i.e. effectively zero.

**Takeaway:** the underlying weakness was textbook Pixie-Dust (a low-entropy, time-seeded RNG), but the custom plumbing meant no standard tool applied. Working it by hand forced me to understand the entire WPS key hierarchy — and reinforced that verifying each intermediate value is what lets you trust a final answer.

### Manually Decrypting TLS 1.3 to Recover Password Hashes

Using a captured key-log and packet capture, I manually decrypted AES-256-GCM-SHA384 TLS 1.3 traffic — reconstructing the HKDF-Expand-Label key schedule to derive the traffic keys — and extracted a set of `sha512crypt` password hashes from the decrypted application data. When standard crackers stalled, I wrote a **custom multithreaded C cracker** built on glibc's `crypt_r`, validating it against a planted known-password control before trusting its output.

**Takeaway:** real understanding of the TLS 1.3 handshake and key schedule is worth more than any single tool, and a correctness control is non-negotiable before you trust a brute-force result.

### Reverse-Engineering a `setuid` Bytecode VM

I reverse-engineered a stripped, position-independent, `setuid`-root C++ bytecode interpreter from static disassembly — identifying the implementation language and mapping the opcode-dispatch loop and its memory-bounds checks to locate a memory-safety flaw as a path to privilege escalation.

**Takeaway:** patience with static analysis — building a mental model of a custom VM one opcode at a time, without source or symbols — pays off.

## NCL Score Reports

I showcase my National Cyber League experience through my official score reports rather than challenge write-ups, in line with NCL policy. *(Each share link is set to public.)*

- **Individual Score Report:** 
- **Team Score Report:** 

## Core Skills & Tooling

- **Domains:** network forensics · password cracking · reverse engineering · Linux privilege escalation · wireless (WPS) attacks · applied cryptography · detection engineering
- **Tools:** John the Ripper · Hashcat · Wireshark / tshark · Zeek · YARA · radare2 · objdump · gdb · OpenSSL · CeWL · pixiewps · Nmap
- **Languages:** Python · C · Bash
- **Platforms:** Kali Linux · Unix / Linux
