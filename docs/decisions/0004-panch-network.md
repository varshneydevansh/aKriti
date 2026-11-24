# 0004: How nodes agree on what happened (the Panch network)

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/panch-network/

## The question
What mechanism lets courts and companies agree on an add-only history of case steps, with no single trusted operator, on poor links? The answer must be our own code, give the same verdict on every CPU, and be small enough for one person.

## The options
Terms used below:
- **Bahi**: one authority's add-only log. **Checkpoint**: the signed size and root hash of a Bahi.
- **Witness**: another organisation's node that checks a new checkpoint and **co-signs** it. A **verifying** witness also re-runs Niyam's kernel on every new entry header.
- **Fork**: one log shown as two different histories. **Seal**: the officer's daily legal signature (DSC) on a checkpoint, from 0008.
- **Voting protocol (BFT)**: nodes vote in rounds to fix one shared order of entries.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. A Bahi per authority, verifying witnesses co-sign** (the plan; advocate 1) | no votes, no timers; co-signatures can arrive hours late; about 0.5–0.7 MB a day per witness | needs 4 operators we do not have; the registry can still refuse to log; 17 flaws found, the joined model unrun | 12–14 weeks without borrowed log code (cross-examiner) |
| **B. Hyperledger Fabric** (advocate 2) | other courts re-running rules is built in; government staff know it | about 400,000 lines of another project's Go; a peer needs 2 GB and 200 GB; on NIC's chain NIC is the single operator | permissions, not weeks: no published way in |
| **C. Our own voting protocol** (advocate 3) | any honest node can propose, so a registry cannot block a step; orders keys shared by courts | 2f+1 nodes must be online together; one locking bug makes two histories; reopens 0006 | 4,000–5,000 lines, 16–20 weeks (cross-examiner) |
| **D. No network in v1: seal, receipts, parties compare** (cross-examination) | nobody to recruit; no court data leaves the court; legal weight already sits on the seal | detects a fork, does not prevent one; time to detect is unmeasured; the draw's timing proof has no witnesses | 2–3 weeks on top of Bahi (my estimate) |
| **E. Two classes of witness** (cross-examination) | outside witnesses see only size and root; one history is still enforced | never modelled; a double allocation is caught afterwards, not blocked; still needs operators | A's cost plus a new model |

## Decision
**A, built in two stages with D as stage one:** each authority is the only writer of its own Bahi and others co-sign it; v1 ships with no outside witness, and the verifying witness is added, same message and same checking code, when a partner brings four operators.

- **Where the line falls.** Stage one is everything a party's phone can check alone: the checkpoint in every receipt, the daily seal, and two phones comparing checkpoints. Stage two is everything that needs another organisation's server: the witness service, the quorum (n=4, k=3), stored copies, fork queries. A checkpoint note carries any number of signature lines, so the receipt format does not change between stages.
- **No vote is needed, and no court would accept one.** A record with one writer needs no agreement protocol (arxiv.org/abs/1906.05574). No High Court answers to another, so a foreign node that orders or blocks its entries has no authority. C buys a shared order that only keys spanning courts need.
- **B is refused** on constraints 1, 3 and 4. Its rule-running shims exist only in Go and Node.js, which 0006 and 0007 remove. On the government chain it fails the question itself.
- **Witnesses wait because the obstacles are not code.** Earlier networks died for lack of joiners (master spec §6.1). National court software shares NIC's cloud, so four "independent" nodes may be one operator. Draft Reg. 48(1) needs written authorisation before headers leave a court. BSA s.63(4) puts the legal weight on the officer's certificate, not on co-signatures. In the two-party room both sides and the centre sign every step, so three signatures are already the quorum.

## What we give up
- **Prevention in v1.** A registry can show two histories or log two allocations for one case. Two disagreeing sealed checkpoints prove it afterwards; nothing blocks it.
- **A live draw and cross-court keys in v1.** The draw's "committed before the random round" proof needs f+1 witness timestamps, so the draw only audits an existing allocation (shadow mode, roadmap V8.2). `claimOnce` and the government-chain anchor leave v1: a case has one home log and moves by transfer steps; a matter seen in two logs is flagged.
- **Protection against a registry that refuses to log,** at every stage. It shows only as a signed step with no receipt.

## What would change this decision
- **Slow detection.** In the first-step simulator, p95 time for a party to detect a fork is over 24 hours (one seal period) with parties syncing once a day. Then outside witnesses that see only size and root (option E's outer class) join v1.
- **Shared keys are common.** The week-9 court-data study or a partner shows over 5% of steps need a key unique across authorities. Then one voting chain per circle (C) is judged again, for those keys only.
- **Stage two fails its own limits.** p95 time to k co-signatures over 60 s at 50 kbit/s with 5% loss, Panch plus Bahi over 8,000 lines, or a partner refuses to let outside witnesses see headers. The first two reopen this record; the third moves to E.

## First step
One experiment, five days, on the M4, card committed before the run: extend `sim/vinti-protocol` into one deterministic simulator that runs seal-and-compare, verifying co-signing (n = 4 and 7) and two-class witnesses on a 50 kbit/s link with 5% loss, 500 ms delay and hourly outages at 2,000 steps a day. Sweep cross-authority keys at 0, 1, 5 and 20% and a registry censoring 1% of steps. Record p95 time to final, bytes per node, time to detect a fork, and own lines.

## Touches
- **0006 Languages:** depends on it for line counts only. The choice fits its limits: blocking sockets, under 1,000 connections, no gossip, no votes. Witness state is our own files, not SQLite.
- **0007 Niyam:** a witness re-runs the kernel only. A failed replay withholds its co-signature; it never removes an entry from the court's own Bahi. Table flags never block.
- **0008 Identity:** depends on the daily seal; it is v1's only outside check. One disagreement: the draw compares witness timestamps, which is a witness's clock read as signed integers. 0008's "no clock" must state that exception before stage two.
- **Audited Rust cryptography (open):** Panch needs SHA-256 and Ed25519 checking only, in pure Rust that builds for the browser. Every node and phone runs one verifier, so a quorum cannot split on an edge signature unless builds differ; 0008's strict pre-check and vectors gate stage two. Co-signing traffic is signed notes and needs no TLS, so rustls enters only if headers travel outside. No audited package is named yet; 0008's half-day table decides, with P-256 as its fallback.
- **Daftar:** witnesses fetching random file pieces before co-signing waits for stage two.
- **Roadmap:** V5.1–V5.4 move behind V8.3 (a partner). V7.3 (anchor) leaves v1. New V5.0: two phones compare checkpoints. V8.1 tests that on two laptops.
- **Numbering:** `lipi` already has a 0004. Renumber one.
