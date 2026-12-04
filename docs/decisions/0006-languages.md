# 0006: Which language for which part

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/languages/

## The question
Which programming languages should the network services (Panch, Bahi, Daftar), the verdict path, the engines and the apps be written in? The verdict path is any code that leads to a hash or to an accept-or-refuse answer; Niyam, the checkers and every signature check are on it.

## The options
Terms used below:
- **TLS**: the encryption behind https. **Loopback**: an address that only programs on the same machine can reach.
- **Stock web server**: the one the operating system's maker supplies and patches (Apache, nginx, IIS). **The door**: whatever accepts connections from the public network.
- **Crate**: a Rust package. **Shell**: the thin native program that hosts a screen.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Go services, Rust core** (the written plan; advocate 1) | web server and TLS come with the Go compiler, no third-party code; one 6 MB file per node, built with no C compiler (measured on the M4); a Rust crash cannot stop the node | Go's signature check passes 4 of 12 edge cases that Rust's strict check refuses, so two verifiers; Go does not run on the phone, so proof code is written twice or reached through a child process; every Go security release rebuilds every node | about 3,000 Go lines in 20 commits (advocate 1, est.); a second toolchain and rule-checker; a language first met at week 34 |
| **B. Rust everywhere, our own https server** (advocate 2) | one language, one toolchain; Niyam linked directly, proof code written once; compiler rules for Art. 9, 11 and 12 already exist | rustls, another project's TLS engine: 5 or more crates, C or assembly inside, last audit 2020; our own parser faces hostile peers; 64 stalled connections stop a node of 64 threads | about 2,600 service lines (advocate 2, est.); a C compiler in the build; advisories to follow |
| **C. C core, Go edge** (advocate 3) | links into LibreOffice, Android and Go with no bridge; memory is never freed, so no use-after-free (half of Chromium's memory bugs); gcc and clang check each other | about 1,000 memory bugs per million lines against 0.2 for Rust (Android); undefined behaviour lets two compilers legally disagree, which is constraint 2's failure (admitted); Microsoft's compiler lacks the checked-arithmetic header the plan relies on | sanitizers, fuzzing and bounded proofs on every commit; 504 hand-written lines and the lints redone; seven languages in all |
| **D. Rust everywhere, the host holds the door** (cross-examination; chosen) | no TLS, no certificate code and no third-party network crate in our program; one language; slow clients and connection counts are the stock server's problem | two parts per node, and one wrong setting can expose the loopback port; needs a ruling that a stock web server counts as "operating system" (Art. 20); untested | B's lines without the transport crate (uncounted); one config file and one self-test per kind of server |

## Decision
**D: every line of ours that computes, decides, stores or serves is Rust and listens on loopback only; the door is the host's stock web server or load balancer on a node and the operating system's https client on a phone; C++ only inside LibreOffice, Swift and Kotlin only as shells, JavaScript only to draw screens, Python only for training.**

- **Where the line falls.** Ours, in Rust: one program per node that parses, checks signatures, runs Niyam, signs and writes files. Borrowed: the door. The log is "static resources which can be fetched with HTTP GET" (c2sp.org/tlog-tiles), so the stock server serves files; a write, such as a phone upload or the standard's `POST add-checkpoint`, is passed on to loopback. Neither standard requires TLS (both read today). Every payload is signed, so a faulty door can leak or block but cannot forge.
- **Go's last benefit is the door, and the host already has one.** Constraint 1 bars Tessera, Torchwood and wazero, the reasons Go was chosen. Constraint 2 bars Go from checking a signature: 4 of 12 edge cases differ (github.com/novifinancial/ed25519-speccheck, read today). A Go program that only carries bytes does what Apache or NIC's load balancer (cloud.gov.in, read today) does with none of our lines. Decision 0004 ships v1 with no outside witness, so Go would be learned at week 34 for one upload door.
- **Neither TLS is audited, so we ship neither.** Go's 2025 audit says "TLS and X.509 were not in scope". rustls was last audited in 2020 and had five advisories in September and October 2026, one a handshake fault that no audit of primitives covers (cross-examination). A TLS engine is another project's engine, not "audited cryptography".
- **C is refused; the engines stay Rust.** Agents write and one person reviews. At Android's rate an 8,000-line C core carries eight memory bugs, about four with no `free` (advocate 3's own figures), and in a checker one wrong accept is the failure. The float code that runs a model gets its own crate outside the determinism zone (Art. 9); nothing it outputs is hashed until an integer check has read it.

## What we give up
- **A node that is one file.** A node is our program, a stock server, and a config we write and test for each kind of server. The operator patches the server; we do not control it.
- **A second implementation as a cross-check.** One copy of the proof code means one bug is everywhere. Shared test vectors and the replayed model attacks (V5.5) are the only guard.
- **The language that is easier to say aloud.** Both rivals say Go and C explain faster than Rust, and Devansh's three years of C++ count for less. Nobody measured it.

## What would change this decision
- **The door cannot be borrowed.** Devansh rules that a stock web server is not "operating system", or a partner's host may run none. Then a two-day `/add-checkpoint` test: rustls in one transport crate takes the door, unless it needs over 1,500 own lines or fails `deny.toml`'s licence and advisory check; in that case a Go program that only carries bytes to loopback takes it. The node stays Rust either way, so 0007 does not move.
- **No audited Rust cryptography.** 0008's table finds no audited SHA-256 and Ed25519 checker in Rust that builds for laptop, phone and browser. Then an audited C library enters through the one `unsafe` crate (Art. 12) and nowhere else.
- **LibreOffice reviewers refuse a Rust-built library** (roadmap A6.4). The 1,000-line checker kernel gets a C++ twin held to the shared vectors. Nothing else moves.

## First step
One experiment, three days, on the M4 (not a reference machine), with its card committed before the run (constitution §5). Day 1: a Rust program using only the standard library writes tiles and a checkpoint as files; macOS's own Apache serves them; a second copy pulls with `curl`, checks them, and publishes its co-signature the same way. Day 2: Apache passes `POST /add-checkpoint` on to the program on loopback. Day 3: both run at 50 kbit/s with 5% loss and 64 stalled clients, with the attacks of `sim/vinti-protocol` replayed. Record own lines (limit 1,500), third-party crates other than 0008's hash and signature (must be 0), p95 time to co-sign (limit 60 s), and whether the loopback port answers from another machine (must not).

## Touches
- **One ruling, three records.** "Is a stock web server the operating system?" (here), "is the browser?" (0007) and "is a container runtime?" (deploy and operations) are one question. Put it to Devansh once.
- **0004 Panch:** push or pull stays its choice; both fit. A pull-only witness departs from tlog-witness, where the log posts to the witness. Its line "rustls enters only if headers travel outside" becomes "the door encrypts them".
- **0007 Niyam:** a node links the kernel directly; no WebAssembly runtime ships in a node.
- **0008 Identity:** one Rust verifier on node, phone and browser; it names the audited crates. A certificate at the door is never a node's identity.
- **Deploy and app shells:** each release carries the server config and the self-test. Shells hold nothing on the verdict path.
- **Constitution:** §2.4 and Art. 5's Go clause go out of use, in their own commit (Art. 1). Art. 12 names one `unsafe` crate; fast number kernels (SIMD, the processor's many-at-once instructions) need a second, opened only if roadmap S3.2's benchmark misses 400 ms on the reference phone.
- **Art. 23:** name the laptop's Windows version (Rust and Go both need Windows 10) and the phone's word size.
- **Older pages still say Go:** architecture §2 and §8, master spec §7.2, `vinti.md`, roadmap V2 and V4 to V7b, `lipi` record 0001.
