# 0013: How a node is installed, updated and kept safe

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/deploy-ops/

## The question
How does a court registry or a company install, update, back up and watch a Vinti node, and whom must the design withstand? The answer must run on the court laptop as found, be our own code, and stay small enough for one person.

## The options
Terms used below:
- **Node**: the one machine at an authority that writes its Bahi and Daftar. **Desk**: a staff computer with its own key that talks to the node (0009).
- **Release note**: a one-page PDF giving a release's number, size and SHA-256, signed with a **DSC** (the legal signing token of 0008).
- **Checkpoint**: the signed size and root hash of Bahi. **Sealed page**: the officer's daily DSC-signed PDF stating it (0008).
- **Container**: a packaged program run by a host program such as Docker; an **orchestrator** (Kubernetes) starts and replaces containers. **Appliance**: a disk image holding a Linux kernel and our program only.
- **Stale restore**: bringing back a copy older than the last thing the node signed.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. One file that updates itself; releases signed by 2 of 3 keys** (advocate 1) | a 6 MB update resumes on a bad link; nobody at the court acts; no host software | three keys held by one person are one key; its defence against a frozen node needs peers, and v1 has none (0004); puts a signature check on the update path before 0008 names an audited one | 1,200+ lines, 6–8 weeks (cross-examiner; the brief said 600 and 3) |
| **B. Container image run by the host's orchestrator** (advocate 2) | NIC's cloud offers it; the host restarts and health-checks; someone else is on call | does not run on the reference laptop (the brief admits it); the orchestrator's administrator reads the key; a default update runs two signers and a roll-back restores old state | A's cost plus each host's onboarding (cross-examiner) |
| **C. Appliance image on a named mini PC** (advocate 3) | one machine to test; a failed update falls back by itself; no login for the local administrator | we distribute and patch a kernel (constraint 1); until the TPM work a USB boot stick copies the key; a third reference machine | 2,500+ lines, 8–12 weeks, a weekly kernel watch (cross-examiner) |
| **D. One file, no updater: an officer checks and swaps it** (cross-examination; chosen) | no fetch code, no release keys, no signature check of ours; stop, swap, start is the same on Linux and Windows; the only release secret is one hardware token | a fix waits for a person at every node; the officer can skip reading the note; no automatic fall-back | about 500 lines, 2–3 weeks (my estimate; the cross-examiner put the check alone at 150) |

## Decision
**D now, A's self-update later:** a node is one static Rust file, one data folder and one service entry; an update is a file the officer checks against a release note signed with Devansh's DSC and swaps by hand; no receipt leaves before its entry is on two disks.

- **Where the line falls.** v1 is what one officer can check with tools the court already has. `node check <file> <sha256>` hashes the file, refuses a lower release number and replays the vectors (Art. 22); Adobe Reader or LibreOffice checks the note. Desks update the same way; phones through the app store. Fetching, threshold keys and peers that report a frozen node arrive with Panch stage two, because they need the same peers.
- **B and C break fixed constraints.** Court laptops run Ubuntu 18.04 and 20.04 (0009) and Docker Engine needs 22.04 (Docker's docs, via advocate 1); advocate 2 concedes constraint 3. C makes us a kernel distributor at 2,500+ lines. Both stay possible as wrappers round the same file: a 10-line `FROM scratch` image, written only when a named host asks in writing, run as one copy, stop-then-start.
- **Backup is a commit rule, not a nightly job.** Every brief restored from peers, and v1 has none (cross-examination). So Bahi and Daftar are flushed to a second disk before a receipt is released. The key and statement counter are never copied. Every restore makes a new key bound by the authority's root key (0008) and logs a restore step; a copy kept off-site is stale and takes the same path.
- **Threat model, most likely first.** (1) Dead disk or power cut: two disks, one commit point (0005). (2) A release changed on the way: its hash is in the signed note, so the transport needs no trust. (3) The developer's Mac, where agents with shell access write code: the release key is a hardware token, plugged in only to sign, with no agent running. (4) The registry's own administrator, who is root: not prevented at any stage (0004). A rolled-back node is exposed when a desk, a phone or a sealed page holds a newer checkpoint than the node shows.

## What we give up
- **Fast fixes and fall-back.** A security fix reaches a node only when a person there acts. A bad release is undone by hand, and only until the authority logs the new `RuleModule` step (0007).
- **Protection from a skipped human step, and a second signer.** If the officer does not open the note and read the signer's name, a forged note passes. One token is one point of failure.
- **Knowing how nodes fare, and one-disk nodes.** Nothing is sent to us, so a full disk reaches us by phone call. A node needs a second disk; a USB drive counts.

## What would change this decision
- **Manual updates stop scaling.** 3 or more nodes at 2 or more organisations, one fix taking over 7 days to reach every node, or fewer than 4 of 5 clerks finishing an install, an update and a restore in 30 minutes from one page. Then A's signed record and fetch are built (limit 1,000 lines) on the one verifier 0008 names.
- **The first step fails.** One acknowledged entry lost, one stale restore that nothing exposes, or a 30-page filing passing 10 s to its receipt on a hard disk. Then backup is judged again before any packaging work.
- **Hosts refuse a bare file.** Of the first five prospective hosts, three or more require a container or a sealed box in writing. Then that wrapper is built and tested for them; the file inside does not change.

## First step
One experiment, five days, on the M4, card committed before the run (Art. 25). A stub node (append, checkpoint, `check`, `status`, restore; limit 600 lines) on Ubuntu 20.04 and Windows 10 virtual machines with zero peers, over the simulated disk from 0005's first step. Run 1,000 random power cuts during appends and swaps, and 100 restores from a day-old copy, with and without the two-disk rule. Record acknowledged entries lost (must be 0 with the rule), stale restores that no desk or sealed page exposes (must be 0), human steps and minutes per restore including the new key binding, own lines, and whether two machines build identical bytes.

## Touches
- **0006 Languages (depends on it):** one static Rust file. The door is the host's stock web server, so `node install` also writes that server's config and tests that the loopback port is shut from outside. v1 needs no ruling on container runtimes.
- **0007 Niyam (depends on it):** tables and trust-root changes are entries signed by the court, not software releases; only the binary is this record's channel. The node hashes its own file at each start and logs it: self-reported, but it returns the "hash of the running bytes" 0007 gave up.
- **0008 and the open cryptography problem (depends on it):** this record adds no cryptography. The update path uses SHA-256 only, and existing readers check the DSC. aws-lc-rs is refused for both briefs' uses: its tested build needs CMake and Go, it is C and assembly, and beside a pure-Rust browser verifier it makes two verifiers. Nobody has timed the restore ceremony (root key plus DSC); the first step does.
- **0004 Panch (depends on stage one):** desks keep the newest checkpoint they saw and raise an alarm on an older one; that is V5.0's phone comparison reused. The restore step was never modelled (protocol v0, open item 9), so it is modelled before it is coded.
- **0005 Daftar:** its commit point becomes "flushed to both disks, then rename". The 500-line writer limit must hold with that.
- **0009 Screens:** screens run on loopback, so they need no LAN certificate. The registry desk shows `node status`: release hash, log size, age of the last seal, free space, second-disk state. Desk-to-node headers cross the LAN in clear until someone issues the stock server a certificate. Open.
- **Law:** for CERT-In's 2022 directions the node keeps an operations log with no case content (Art. 11) for 180 days; clock sync is the host's job and no verdict reads it. If government hosting needs an audit per release (unverified), self-update is barred there and D already fits.
- **Roadmap and constitution:** V8.1 becomes install, update and restore on two laptops from one page. Art. 19 gains a 600-line budget for node operations. Devansh buys one DSC token.
