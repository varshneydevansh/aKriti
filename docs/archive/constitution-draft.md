# Constitution of the lipi family (Shruti, aKriti, Vinti)

**Draft 0.1, 2026-11-10. Status: draft, awaiting Devansh's decisions in §6. Amendments proposed on 2026-11-17 are in §7.**

> **Motto: account for every bit.**

When adopted, this file moves to the repository root as `CONSTITUTION.md`, recorded as ADR-0001. Research and sources: `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/research-codebase-constitution.md`.

Each article has a rule and a reason.

---

## 1. Articles

**Art. 1. Precedence.** This file outranks `AGENTS.md`, decision records and every other document. Code and tests outrank prose. It changes only by a decision record and a commit that touches nothing else.
*Reason: one short, stable set of rules is the only kind that gets followed.*

**Art. 2. One concept per commit.** Each commit teaches one idea, stays near 150 hand-written lines, builds, passes `just check`, and uses the commit template. History on `main` is linear and never rewritten after pushing.
*Reason: the history is the course. A step that does not build cannot be learned from.*

**Art. 3. Explain before commit.** Nothing is committed that the owner cannot explain line by line. See §4 for the three zones.
*Reason: the purpose is understanding. Code nobody understands is debt on day one.*

**Art. 4. Names carry kind and unit.** A name has the shape `[state_]noun[_unit][_qualifier]`, with units from the glossary. Booleans start with `is`, `has`, `can` or `should`. A kind that crosses a public boundary is its own type.
*Reason: the compiler sees `u32`. Only the name or the type can say bytes, aksharas or page number.*

**Art. 5. Native style in every language.** Rust follows rustfmt, clippy and the API Guidelines. Go follows gofmt and Code Review Comments. Python follows ruff and PEP 8. C++ inside or beside LibreOffice follows LibreOffice style, prefixes included.
*Reason: fighting a community's tools costs more than a house preference returns.*

**Art. 6. Machines enforce what machines can.** Formatting, lints, tests, licences and message format are checked by `just check` and CI, with zero warnings.
*Reason: attention is scarce. Spend it on names and design.*

**Art. 7. Predictable shape.** Flat `crates/`, one concept per file, no `util`, a six-line header on every file, method names from the verb table.
*Reason: a reader or an agent should find things by guessing the name.*

**Art. 8. A bug is fixed when its test exists.** Tests ship in the same commit as the code. In the core, the known-answer vector is written first.
*Reason: untested fixes return.*

**Art. 9. The determinism zone.** Code whose output is hashed uses integers only, explicit widths, ordered iteration, exactly pinned dependencies and no ambient state. It passes the same golden vectors on three platforms.
*Reason: "same bytes on every machine" is the product.*

**Art. 10. Limits and assertions.** Every loop, buffer and input has a named maximum with a unit. Functions assert their invariants.
*Reason: unbounded input is a failure mode in a court system.*

**Art. 11. Errors are values; panics are bugs.** Libraries return typed errors and never panic on input, print or log. Logs never contain document content, transcripts or party names.
*Reason: callers must be able to handle failure, and court material must not leak.*

**Art. 12. Unsafe is quarantined.** `unsafe` is forbidden except in the named FFI crate, where each block has a `SAFETY` comment, a safe twin and a Miri run.
*Reason: memory safety is why we chose Rust.*

**Art. 13. Dependencies are liabilities.** Each is added in its own commit with a written reason, and passes the licence and advisory check.
*Reason: every dependency is code that must be trusted, updated and explained.*

**Art. 14. Measure, budget, record.** No optimisation without a benchmark. No hot function without a budget on the reference machine. No allocation in hot loops. Binary size is tracked.
*Reason: efficiency is a measured property, not an intention.*

**Art. 15. Write once.** A concept has one implementation, in the lowest crate its users share. Agreement across languages is proven by shared test vectors.
*Reason: duplicated logic diverges, and here divergence changes hashes.*

**Art. 16. One home per fact.** See §5.
*Reason: records kept elsewhere or later are records not kept.*

**Art. 17. Documents have a kind and a status.** Every document says what it is (tutorial, how-to, reference, explanation, decision, research, archive) and whether it is active. Superseded documents are moved and marked the same day. At most about 15 documents are active.
*Reason: stale plans mislead people and agents equally.*

**Art. 18. Reproducible by default.** Toolchains pinned, lockfiles committed, and every experiment records commit, config, data hash, seed and hardware.
*Reason: a result that cannot be rebuilt cannot be trusted or taught.*

### Articles 19–26: the engineering philosophy

Added 2026-11-10 and 2026-11-11 at Devansh's request. The models are George Hotz (comma.ai, tinygrad), Terry A. Davis (TempleOS), Leslie Lamport and Elon Musk. Together: one person can understand the whole system, constraints are chosen on purpose, the design is written down and checked before the code, and nothing is optimised that should not exist.

**Art. 19. A line budget.** Each core crate has a maximum line count, written in its header and checked by CI. Raising it needs a decision record. Starting budgets: `lipi-core` 2,000 lines, the integer verifier kernel 1,000.
*Reason: tinygrad keeps a hard line limit on its core. A limit forces the simple design and keeps the code readable in one sitting.*

**Art. 20. Our own implementation.** Restated by Devansh on 2026-11-11.
- **Everything we ship is our own code:** engines, runtimes, decoders, checkers, services, apps. No other project's engine or code is integrated or copied.
- **Borrowed on purpose, and listed in the glossary:** published standards; the compiler and operating system; Unicode's data files; audited cryptography (we never write our own); and open weights as declared starting material, with licence and lineage recorded in the model's manifest.
- **Other projects may be run in experiments** as baselines to beat and as references to check our output against. They are never shipped.
*Reason: you cannot promise identical results, or explain every line, for code you do not control. Cryptography is the exception because a home-made cipher is a known way to fail.*

**Art. 21. Fixed covenants.** A few formats are fixed forever and written in the glossary: audio is 16 kHz mono 16-bit; verifier images are 8-bit grey at one stated resolution; scores are 32-bit integers in basis points; hashes are SHA-256.
*Reason: TempleOS fixed its screen at 640×480 in 16 colours so that everything above it stayed simple. A covenant removes a whole class of options and bugs.*

**Art. 22. Replay is the regression test.** Every release replays recorded inputs through the whole pipeline and must reproduce the recorded outputs byte for byte.
*Reason: comma tests openpilot this way. It is the system-sized form of our golden vectors, and determinism makes it free.*

**Art. 23. The reference machine is a cheap one.** Budgets are set on an inexpensive Android phone and an old court laptop, named in the glossary. The developer's Mac is not the target.
*Reason: compute is scarce where this will run. If it is fast there, it is fast everywhere.*

**Art. 24. Say what was used.** The project states openly that AI tools (Codex, ChatGPT, Claude) helped with research and code, and each such commit carries an `Assisted-by:` line.
*Reason: honesty about method is part of work that others can learn from.*

**Art. 25. Specify before you code.** Anything that is distributed, concurrent or hashed gets a short written specification first: what it does, and the properties that must always hold. Where it can be executed as a model, it is.
*Reason: Lamport's rule that writing is how you find out you have not thought it through. Our own Vinti model found 17 flaws that prose had hidden.*

**Art. 26. Question, delete, simplify, speed up, automate, in that order.** First ask whether the requirement is right. Then remove the part or step. Only then simplify, then make it fast, then automate it.
*Reason: Musk's five steps. The commonest waste is optimising something that should not exist. Our rule "remove a friend before optimising it" is this article applied.*

---

## 2. Naming

### 2.1 Why not literal LibreOffice prefixes in Rust and Go
- LibreOffice's required prefixes (`r`, `p`, `x`, `a`) carry what C++ cannot show at the point of use: reference, pointer, UNO reference, value.
- Rust's types already show that, and the Rust compiler warns on `nCount`, `rDoc` and `bDone`.
- What no language shows is the **unit** and the **state** of a value. Those mistakes break hashes and misplace boxes.

So the rule keeps the purpose of the LibreOffice convention: the name tells you what you are holding.

| Instead of | Write | Because |
|---|---|---|
| `start` | `start_byte` | a byte offset is not a character position |
| `count` | `akshara_count` | says what is counted |
| `page` | `page_idx` (from 0) or `page_no` (from 1) | off-by-one errors live here |
| `text` | `text_nfc` or `raw_text` | only normalised text may be hashed |
| `width` | `width_px` | LibreOffice's own unit names: `px`, `pt`, `twip`, `mm100` |
| `score` | `score_bp` | basis points; integers, not fractions |
| `len` | `len_frames`, `len_ms` | audio lengths differ by 100× between units |

### 2.2 Rust

| Item | Convention | Example |
|---|---|---|
| Crate | `product-role` | `lipi-core`, `shruti-render` |
| Module, file | `snake_case` noun; no `mod.rs`, no `util` | `akshara.rs` |
| Type | `UpperCamelCase`, no product prefix | `Akshara`, `CanonError` |
| Unit type | `<Noun><Unit>` over a fixed-width integer | `PageIdx(u32)`, `ByteOffset(u32)`, `BasisPoints(u16)` |
| Function | `snake_case`, verb first | `segment_aksharas` |
| Number | `noun_unit[_qualifier]` | `line_len_bytes_max` |
| Boolean | `is_`, `has_`, `can_`, `should_` | `is_orphan` |
| Constant | `SCREAMING_SNAKE` with unit | `PAGE_COUNT_MAX` |
| Error | `<Module>Error` enum | `CanonError::FloatNotAllowed` |
| Test | `<subject>_<situation>_<expectation>` | `segment_leading_matra_is_orphan` |

### 2.3 Method verbs (closed list; a new verb needs a glossary entry)

| Template | Meaning |
|---|---|
| `new`, `with_<x>`, `from_<x>`, `try_from_<x>` | construct; `try_` can fail |
| `as_<x>` / `to_<x>` / `into_<x>` | free view / costly conversion / consuming conversion |
| `is_<x>`, `has_<x>`, `can_<x>` | question; returns `bool`; no side effects |
| the noun, with no `get_` | getter |
| `len_<unit>()`, `count_<things>()` | extent, always with a unit |
| `parse_<x>` | text to value; can fail |
| `encode_<x>` / `decode_<x>` | value to bytes and back |
| `read_<x>` / `write_<x>` | to or from an I/O handle |
| `load_<x>` / `save_<x>` | to or from a path |
| `check_<x>` | validate; no mutation |
| `verify_<x>` | check a proof or signature |
| `<x>_into(&mut out)` | fill a caller's buffer; does not allocate |

### 2.4 Go (Vinti)

| Item | Convention | Example |
|---|---|---|
| Package | short, lower-case, one word; never `util` | `ledger`, `witness` |
| Layout | `cmd/<binary>/main.go`; the rest under `internal/` | `cmd/vintid` |
| Number | noun then unit, mixedCaps | `offsetBytes`, `pageIdx`, `feePaise`, `scoreBp` |
| Unit type | defined type | `type PageIdx uint32` |
| Boolean | `is`, `has`, `can` | `isSealed` |
| Getter | the noun, no `Get` | `l.Root()` |
| Errors | `ErrNotFound` values; wrap with `%w` | |

### 2.5 Python (training only)
- `snake_case`, the same unit suffixes as Rust: `clip_len_ms`, `page_idx`.
- Tensors carry a shape suffix defined in the module header: `logits_btv`, `mask_bt`.
- Constants with units: `SAMPLE_RATE_HZ`.
- Type hints on every public function.

### 2.6 C++ and UNO code for LibreOffice
LibreOffice style, unchanged: `x` UNO reference, `p` pointer, `r` reference, `n` integer, `b` boolean, `s` string, `a` value object, `m_` members, `lcl_` file-local. Match the file being edited.

The automated fetch of the LibreOffice wiki was blocked, so compare this list with the wiki's `Development/LO_Code_Style` page before treating it as exact.

---

## 3. Commits

### 3.1 Template (`.gitmessage`, checked by a hook)

```text
<type>(<scope>): <imperative summary, at most 72 characters>

Why:       The problem or question this step answers.
What:      What changed, in plain words. Name the one new concept.
Builds on: <short sha or chapter tag> and what that step left open.
Verify:    The exact command, and what you should see.
Read:      Where to start reading; spec section; further reading.

Lesson: <one sentence worth remembering>
Changelog: added | changed | fixed | removed | security | skip
Bench: <benchmark> <before> -> <after> <unit> @ <machine id>
Refs: ADR-0007, EXP-0012
Assisted-by: <tool and model>; explain-back done
```

- `type`: `feat`, `fix`, `test`, `refactor`, `perf`, `docs`, `build`, `ci`, `exp`, `data`, `chore`.
- Always required: subject, `Why`, `What`, `Verify`, `Lesson`, `Changelog`.

### 3.2 Rules
1. If the subject needs "and", split the commit.
2. About 150 changed hand-written lines. Above 400 needs a sentence of justification.
3. A dependency, a rename, and a formatting change are each their own commit.
4. Every commit passes `just check`.
5. Chapters are tags (`ch01-normalize`, `ch02-akshara`). Checking out a tag gives a working system that does one more thing.
6. `just course` builds the course index from the `Lesson:` lines.
7. After pushing, mistakes are corrected by a new commit with `Corrects: <sha>`. The correction is itself a lesson.

---

## 4. Who writes what

| Zone | What | Rule |
|---|---|---|
| **A. Core** | `lipi-*`, integer decoders, hashing, canonical forms, the allocation rules | An agent drafts it in teaching-size commits. It merges only after Devansh passes the explain-back checklist **and** works one input through by hand. *(Decided 2026-11-11.)* |
| **B. Glue** | CLIs, training scripts, CI, build files, workbench UI | An agent may draft. Commit after the checklist, with `Assisted-by:`. |
| **C. Generated** | lockfiles, bindings, snapshots | Regenerated by a `just` recipe. Never hand-edited. |

**Explain-back checklist:**
1. I can say in one sentence what this commit does and why, without looking.
2. I traced one concrete input through every new line by hand.
3. For each new dependency, allocation or `unwrap`, I know why it is there and what the alternative was.
4. I can name an input that would break it, and the test that covers it.
5. I predicted the test result before running it.
6. I could rewrite this from a blank file tomorrow.
7. The diff contains nothing I did not ask for.

If any answer is no, the commit shrinks until it is yes.

---

## 5. One home per fact

| Record | Holds | Written |
|---|---|---|
| Commit message | the why and how of one step; the lesson | every commit |
| `CHANGELOG.md` | what a user would notice | same commit as the change |
| `docs/decisions/NNNN-*.md` | a decision costly to reverse | before the code |
| `experiments/EXP-NNNN/card.md` | hypothesis, metric, **kill threshold**, budget; later the result | card committed **before** the run |
| `GLOSSARY.md` | terms and the unit registry | the commit that first uses a term |
| `STATE.md` | where the project is now; 60 lines at most | any commit that changes the answer |

A 15-minute weekly close checks for stale experiments, stale drafts and an old `STATE.md`.

**File header, every source file:**

```rust
// SPDX-License-Identifier: Apache-2.0
//! <One sentence: what this module is for.>
//!
//! Why it exists: <what would be wrong or missing without it>.
//! Invariants:    <what is always true of the values here>.
//! Units:         <which suffixes appear, e.g. offsets in _bytes>.
//! Determinism:   <integer-only, hashed | float allowed, not hashed>.
//! Limits:        <maximum input size, depth, count>.
//! Spec:          <standard section, decision record, glossary entries>.
```

---

## 6. Decisions for Devansh

1. ~~Repository shape.~~ **Direction given 2026-11-11:** separate repositories. Shruti and aKriti public, Vinti private, and a small public core repository shared by both (name to confirm). See the build plan §3.
2. **Naming.** Recommended: kind-and-unit (§2). Alternative: literal `n_`, `b_` prefixes, which pass the Rust compiler but add no information the type lacks.
3. **Commit size limits** (150 and 400 lines).
4. **Reference machines** for benchmarks (Art. 23): which cheap phone and which old laptop.
5. ~~Zone A strictness.~~ **Decided 2026-11-11:** an agent writes the code; Devansh explains it back and works one input by hand before it merges.

---

## 7. Amendments proposed 2026-11-17

These follow Devansh's rulings of 2026-11-16. **Adopted in `lipi` on 2026-11-17** (commit `e9eafdb`, version 0.3, decision record `lipi-0005`): the motto and Articles 27 to 29. **Still proposed:** the changes to Art. 5, Art. 20 and Art. 23 below. Each needs its own decision record and commit (Art. 1).

**Motto.** *Account for every bit.* Every binary, byte and detail has a reason we can state. Toward a case it means: prepare it, never judge it.

**Art. 5, changed.** Go is removed. All our code is Rust (arch-0006). C++ is used only inside LibreOffice and Python only for training. §2.4 (Go naming) is retired, and §2.1 applies to Rust alone.

**Art. 20, exceptions restated.** Borrowed on purpose: open weights for aKriti's reader only; an audited cryptography library; the court's own web server as the network door; the Rust compiler, the operating system and the browser; public data such as Unicode tables and speech recordings; Python training tools that never ship; calling into LibreOffice. Shruti takes no outside weights.

**Art. 27. Accuracy before size.** A model is first made accurate enough for a court. Only then is it made small. Each model ships in two tiers from one runtime: an accurate tier, and a small tier for light uses where some mistakes are acceptable.
*Reason: a wrong word in an order costs more than memory does. A small model that mishears is a proof that small is possible, not a product.*

**Art. 28. Bits go where measurement says.** The precision of each layer, and the size of each model, are chosen from a measured curve of accuracy against size. No size is set by taste.
*Reason: this is Art. 14 applied to models.*

**Art. 29. Every shipped file is in the ledger.** One file lists each binary and model file we ship, with its size, peak memory, speed on the reference machine and the reason it exists. The build fails if a file is missing from the ledger or grows past its budget.
*Reason: the motto, made checkable by a machine (Art. 6).*

**Art. 23, note.** The cheap phone and the old court laptop stay the reference for the small tier and for every screen. The accurate tier gets one more named reference machine when the first one is measured.
