# 0007: How procedural rules are written and run (Niyam)

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/niyam-rules/

## The question
How should case states, allowed steps, deadline arithmetic and the judge draw be written so that every node runs the same rules and an old case stays checkable under the rules of its day? The answer must keep Vinti from deciding a case (constraint 6) and stay small enough for one person.

## The options
Terms used below:
- **Refuse**: a node will not co-sign (add its signature to) an entry. **Flag**: a recorded answer such as "late by 3 days" that blocks nothing.
- **Kernel**: the part of Niyam whose answer can refuse. **Row**: one fixed-layout line of a signed table.
- **Wasm** (WebAssembly): a portable compiled form of a program that every browser can run. **Vectors**: fixed inputs with their known right answers.

This is the re-run on all three briefs. D1 is the first pass. I disagree with it on two points: what the `rules` hash names, and keeping every old version in every node. D2 replaces it.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Rust built to one Wasm file, run on our own interpreter** (advocate 1) | every node runs the hashed bytes; an old case is a file lookup; any rule can be written | the interpreter and its validation are ours to write and keep; rules of 1,500 lines against Art. 19's 1,000; under 0006 it is a Rust machine running Rust | 8–10 weeks (cross-examiner; the brief said 5–7) |
| **B. Our own rules language** (advocate 2) | the hashed file is text a registrar can read; a changed law is a few rows, 8 KB; no loops, so every rule ends | the hash pins rows, but their meaning sits in unhashed built-ins; signatures and the draw stay native code; one `valid` range cannot hold the January 2022 order | 5–6 weeks (cross-examiner; the brief said 3) |
| **C. Written twice, Go and Rust, tied by vectors** (advocate 3) | no runtime; tables are plain data with no parser; vectors run at every start | 0006 leaves no Go node to hold the twin; breaks Art. 15 (write once); dates cannot be tested to exhaustion (about 10^16 cases) | 3 weeks, then two edits per rule change |
| **D1. Native Rust kernel, flag-only tables, every old version linked in** (first pass) | deadlines cannot refuse; one implementation; a changed law is new rows | the hash names source, not bytes; about 1,000 lines per version stay in every node for good | about 5 weeks |
| **D2. D1, with a hashed Wasm copy as the archive** (cross-examination, point 3; chosen) | the hash names bytes anyone can run; nodes stay small; protocol v0's `rules` field is unchanged | nodes run a native build, not the hashed bytes; old cases replay in a browser's engine, not ours | about 5 weeks: 2 now for tables, 3 after week 34 (my estimate) |

## Decision
**D2.** Niyam is a native Rust kernel that alone can refuse, signed per-court tables that only flag, and a Wasm copy of each kernel release whose SHA-256 is the `rules` hash.

- **Where the line falls.** Kernel: states, allowed steps, signers, uniqueness keys, statement numbers, replay of the draw. It refuses on form only, never on a date, a reason or a person. An `Override` is checked for signers and order, not for grounds. Tables: limitation periods, excluded intervals, defect checklists, holidays. None of the 14 step kinds in protocol v0 §1.4 has a date precondition, so the modelled protocol does not change.
- **Deadlines flag; they never refuse.** The court dismisses a late matter (Limitation Act s.3) and the court condones delay (s.5). A node that refuses a late filing has decided a case. The cross-examiner held this true under every option. Each flag carries its trace: the rows used and their citations.
- **Old cases.** Each release is built twice from one source: native, linked into nodes, and Wasm, kept by hash in Daftar. A node links the version in force and the one before it. Anything older is replayed from the hashed bytes in a browser, which is borrowed like an operating system. Each row carries the day it takes effect and the log position where it was published, so the January 2022 order ("as on 03.10.2021") cannot flip an earlier answer.
- **Why not A, B or C.** With every node in Rust (0006), A's interpreter buys only byte-pinning, and the browser gives that for nothing. C has no second host. B's narrower claim, "rules that change must be data", is adopted. Its language is not: fixed rows need no parser, and with no field for a person they cannot hold a score. One month rule lives in code (Himachal Techno Engineers, 2010).

## What we give up
- **Deadlines enforced by the network, and a general rules language.** A late filing is logged with a flag and a person acts on it. A rule that fits no row shape waits for a release.
- **Nodes running the hashed bytes.** A native build can differ from the Wasm copy. A comparison over 10^7 inputs at each release and a withheld co-signature catch that; nothing prevents it. The hash also does not cover signature checking (see 0008 below).
- **Old-case replay in our own code.** It needs a browser engine. A node more than one version behind cannot re-check old entries by itself.

## What would change this decision
- **Tables (the first step below).** Over 20% of rules fit no row shape, or the evaluator passes 400 lines. Then B's language replaces fixed rows, for the tables only.
- **Bytes (five days at the start of V3, only if the V2.10 kill test passes).** The Wasm hash differs between the M4 and x86 Linux after one week of pinning: go back to D1. One disagreement in 10^7 inputs between native and Wasm that traces to the compiler: A is judged again.
- **Size (same test).** `Filed`, `Allocated` and `Override`, scaled to all 25 statement kinds, pass 1,000 lines. Up to 1,500, a record raises the budget. Beyond 1,500, the state table becomes hashed data, as in C.

## First step
One experiment, five days, on the M4, with its card committed before the run (constitution §5). Take 40 reported judgments that state their dates and the last day for filing. Encode sections 4 and 12 of the Limitation Act, the month rule and the 2020–22 Supreme Court orders, in the order they were made, as rows plus one Rust evaluator. Record four numbers: the share of last days reproduced from dates alone; the share needing a judge's finding; answers that flip when the January 2022 order arrives (must be 0); and the evaluator's line count (limit 400). The pre-check tool needs only this part, at week 9.

## Touches
- **0006 Languages:** this record depends on it. If its test ever gives a node to Go, Go calls this kernel as a separate process. Niyam does not return to a Wasm runtime.
- **0008 Identity:** this record depends on it for row layout and table signing. The kernel holds no cryptography. SHA-256, the Ed25519 check and the beacon (BLS) check are calls into 0008's crate and the Wasm copy's only three imports, so 0008's choice of code never changes the hashed bytes.
- **Audited Rust cryptography (open, owned by 0008):** read today: `sha2` and `ed25519-dalek` claim no audit; `libcrux` claims formal verification, no audit, and is pre-release. The only audited BLS found is C (`blst`). Devansh must rule whether formally verified counts as audited.
- **Panch (0004):** kernel version 1 has no beacon check and no witness timestamps, because the v1 draw only audits. Both arrive in version 2 as integers handed in. The kernel parses no text and reads no clock.
- **Bahi and Daftar:** `rules` stays as modelled. `RuleModule` adds the source hash and the vectors hash. Daftar keeps every Wasm copy, tables file and calendar for good.
- **Screens:** a flag never says "rejected" or "barred". It shows the computed last day, the rows used, and that the court decides.
- **Repositories and budgets:** kernel and evaluator live in public `lipi`. Art. 19 gains two budgets, 1,000 and 400, by a `lipi` record.
- **Roadmap:** V3.4 stays. V3.5 becomes "link the kernel; load the Wasm copy on the verify page". V3.6 becomes "native, Wasm and the Python model agree". V2.2 to V2.6 are Rust rows and one evaluator.
