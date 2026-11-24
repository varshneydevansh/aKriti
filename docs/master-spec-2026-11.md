# Master spec v2: Shruti → aKriti → Vinti

**Date:** 2026-11-11. **Status:** active plan of record. It replaces v1 of this file (10 Nov) and the [5 Nov blueprint](akriti-vinti-shruti-blueprint-2026-11.md) wherever they differ.

**Companions:** [constitution draft](constitution-draft.md), [learning ladder](learning-ladder.md), [brand and friends](brand-and-friends.md).

**What changed in v2:** ten more reports. Two of them executed the designs; they did not just read about them. Several ideas from v1 and from my own proposals were killed. §12 lists them.

## 0. How to read the evidence

Every claim in this spec has one of these grades. Only the top two are results of ours.

| Grade | Meaning | Examples |
|---|---|---|
| **Run by us** | executed on this Mac, code kept | Vinti protocol model; allocation simulation; ink-count test on four fonts; classical-maths scripts |
| **Computed** | arithmetic or simulation on synthetic or hand-made inputs | Hindi numeral confusion table; certificate sizes |
| **Read** | taken from the primary source | Supreme Court draft regulations; model cards; eCourts manual |
| **Search summary** | seen only as a search result | most 2026 arXiv prior-art checks |
| **Unmeasured** | no evidence yet | every accuracy and speed figure for our own engines |

Evidence and code (local, git-ignored): `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/` and `.../sim/`.

| New report (10–11 Nov) | Covers |
|---|---|
| `vinti-protocol-v0-and-model.md` + `sim/vinti-protocol/` | protocol spec, 17 flaws found by an executable model, fixes |
| `vinti-allocation-simulation.md` + `sim/vinti-allocation/` | nine lottery mechanisms simulated; proofs; recommendation |
| `verify-vinti-india-2026-11-10.md` | primary-source check of government and legal claims |
| `verify-speech-docs-2026-11-10.md` | primary-source check of speech and document claims |
| `invent-shruti-by-analogy.md` | 24 ideas from stenography, input methods, DNA sequencing |
| `invent-akriti-by-analogy.md` | 26 ideas from coding theory, physics triggers, compression |
| `invent-vinti-by-analogy.md` | 28 ideas from software supply chains, air traffic, type systems |
| `frontier-scan-and-deepseek-moves.md` | new releases; DeepSeek's method; storage design |
| `classical-maths-tricks.md` + `sim/classical-maths/` | 34 classical results tested with scripts |
| `deep-links-tested.md` + `sim/deep-links/` | eight proposed cross-links tested for novelty |

---

## 1. The central idea

Three agents reached the same split from different directions.

> **An untrusted machine does the heavy work. A small integer check, identical on every CPU, makes the result trustworthy. The check scores each unit against its rivals and says plainly what it cannot see.**

| Project | Heavy, untrusted | Small, trusted |
|---|---|---|
| aKriti | any model drafts the text, anywhere | per-akshara margin check against the ink |
| Shruti | any recogniser, local or server | per-unit margin check against the audio; spot-check audit |
| Vinti | a registry proposes each step | witnesses re-run the rules; anyone replays the draw |

**The honest limits (tested):**
- Invented and dropped passages are caught. Honest errors are bounded.
- A dishonest drafter that tries many look-alike swaps will get one through. This design does not prevent that.
- Homophones, script choice and identical-looking glyphs are declared outside the verdict.
- A score for a whole line is nearly useless (0.61, where 0.5 is chance). Scoring per unit is required.

Each project also has its own organising principle:
- **Shruti:** minimise the user's correction effort, not the error rate.
- **aKriti:** a page is a redundant code; checking is cheaper than reading.
- **Vinti:** a case is one typed object moving through a witnessed log; allocation is a random draw anyone can replay.

---

## 2. Order

Shruti first, then aKriti, then Vinti. The reasons are unchanged from v1. Vinti's pre-check tool (§6.1) and its data study can start as side tracks, because neither needs a model.

---

## 3. Corrections in this round

| v1 claim | Finding | Grade |
|---|---|---|
| Nobody has measured the open streaming model on Hinglish | A community repo has: 56% word error with Hindi pinned, 42% on automatic. With Hindi pinned it writes **0%** of words in Roman; people wrote **40%**. Base-model outputs inferred; not the standard benchmark. | read |
| The second pass is free | Each lookahead is a separate exported model in the shipping engine. A second pass needs a second model loaded. | read |
| Reward-based training passes on fewer teacher errors | For Hindi it made error slightly worse (27.0 → 28.3). The student was not a streaming model. | read |
| The big Hinglish teacher needs a data centre | It lists a single 48 GB or 80 GB GPU. Rentable. | read |
| "Exactly 1/n for every case, with a cap on imbalance" | Proved impossible. See §6.3. | run |
| Majority of witnesses is enough; standard witness software will do | Both false. See §6.2. | run |
| One SQLite file per case is the record | The log is the record; SQLite is a rebuildable index. See §6.4. | design |
| The server "cannot invent text unnoticed" | False as stated. See §1. | read |
| About 2,100 checked blocks certify a 1% error rate | 1,200 at 95% confidence, 2,200 at 99%, at an observed 0.5%. A sequential test averages about 1,900 and stays valid if you look early. | computed |
| Courts' blockchain is barely used | Two chains. The Supreme Court's has 458 documents. Karnataka's has 17.5 lakh documents and 23 lakh verifications. | read |
| The national framework is "almost certainly Fabric" | No official source names it. The sandbox offers Fabric or Sawtooth. The full service is for government departments only. | read |
| ₹53.57 crore is a fund for AI and blockchain | It is 188 technical staff posts. | read |
| Adalat AI is mandated end to end in Andhra Pradesh | The circular mandates evidence recording and dictation only. | read |
| The public court dataset has party details | It is anonymised. | read |
| Bindu's pairs are all confirmed | ब/व, घ/ध, भ/म confirmed; द/ध, त/ट added. कि/की, कु/कू, ं/ँ are not in the published test and must be measured. | read |
| Supertonic 3 is a candidate Hindi voice | Its licence bars use "for administration of justice". Excluded. | read |
| Text-to-speech round trip returns the input | Only through the vocabulary: 91 of 130 test words have several spellings. | computed |

Confirmed as stated: the Supreme Court draft permits "docket prioritisation" and "defect scrutiny, record management and judicial resource allocation" with prior written approval (Reg. 19); the bans on scoring people and on surveillance (Reg. 20); Corda 5.2's contract-verifying notary; the Nemotron licence and Hindi error table; vocabulary boosting needing a revising search; the small Hindi voice models; the "nine judges worth two" numbers.

---

## 4. Shruti

### 4.1 Principle
**Dictation is a keyboard whose keystrokes are uncertain.** Chinese and Japanese input methods already turn sounds into ranked written forms and learn from the user's picks. Shruti is the same machine with uncertain input.

For each stretch of speech, choose the cheapest action in seconds of the user's time:

| Action | When |
|---|---|
| write it | confident |
| show a visible gap with the raw sounds | unsure; never guess a wrong word (the stenographer's rule) |
| ask for that word again | a name or number that matters |
| listen again with a second model | cheap and likely to help |
| wait | more speech will settle it |

Everything the user does to fix a word (pick, type a letter, say it again, spell it) is more evidence about the same word.

### 4.2 Why it is needed (measured by others)
With Hindi pinned, the open base writes no Roman words where people write four in ten. Much of its "error" is the right word in the wrong script. The renderer exists to close that gap.

**Kill rule, corrected:** judge the base on a script-neutral error rate first. If what remains is above 30% on your own audio, change the base.

### 4.3 Engine

| Part | Design | First test |
|---|---|---|
| **Correction cost** | the measure of quality, the trigger for a second listen, and a possible training reward | keystrokes-to-repair on your 30 minutes of audio |
| **Three text states** | tentative, settling, committed; committed text never changes | flicker rate |
| **Script renderer** | per-word Devanagari or Roman, your spelling, re-renderable later | simulated users |
| **Type to fix, across scripts** | typing `va` finds वार्ष्णेय among the words Shruti considered; Shruti as a system input method | needs lattice coverage ≥ 90% |
| **Checks already in Indian life** | PAN and GSTIN check characters, PIN codes against the list, weekday against date, figures against words, "does this section exist" | arithmetic on real output |
| **Numbers** | a mod-97 check, and read-back in two codes (§7.3) | phone test |
| **Honest confidence** | a quality score per word, recalibrated the way DNA sequencers do, kept honest by random spot-checks of words the user did not correct (about 250 checks certify "error ≤ 5%" at a true 2%) | calibration plot |
| **Scoped vocabulary** | per-case word lists loaded for one session, in both scripts; decoy tests | decoy error |
| **Repair** | ask only for the doubtful word; Hindi spell mode "क से कमल" | time to repair |
| **Second author** | late fixes arrive as tracked changes and never touch text the user typed | — |
| **Lattice store** | only if the right word is among the alternatives | coverage test |

**Demoted from v1:** the "free" second pass (needs a second model and a learned trigger); reward-based training (an experiment only).

**Three warnings from older research:**
1. Highlighting doubtful words did not speed correction in a 2001 study. Uljhan must change what Shruti does, not colour a word.
2. People miss about half of errors when they only listen. Read-back cannot be the only check.
3. A word the user did not correct is not proof it was right. Learning needs the random spot-checks.

### 4.4 Speaking
Unchanged from v1 except:
- Supertonic 3 is excluded as the borrowed voice.
- The round-trip test runs through the vocabulary.
- The schwa rule matched 94% of 130 hand-labelled words; the learned model reports 98%. Keep the learned model and use the rule as an explanation.

### 4.5 Friends

| Friend | Job in v2 |
|---|---|
| Shruti the Listener | recogniser and guide |
| Lehar the Wave | sound and features |
| Saans the Breath | pauses; "wait" |
| Lipi the Script | per-word script; type-to-fix |
| Naam the Name-tag | scoped vocabulary; decoys |
| Ank the Number | checks, mod-97, two-code read-back |
| Uljhan the Fuzzy One | chooses the action in §4.1; runs the spot-check audit |

### 4.6 Riskiest assumption
That the stored alternatives contain the right word often enough. Type-to-fix, scoped vocabulary and the lattice store all depend on it. Measure it before building any of them.

---

## 5. aKriti

### 5.1 Principle
**A page is a message sent through a noisy channel:** print, stamp, photocopy, scan. Reading is decoding. Checking a claimed reading asks "is this more likely than its confusable neighbours?", which is far cheaper. Refusing is rational: a known gap costs half what a silent error costs.

### 5.2 The check: margins, per akshara
- Score each akshara against its rivals and use the margin. Averaging over a 40-unit line turns a strong per-unit signal (0.99) into a weak one (0.64).
- **One pass scores every single-akshara swap.** A forward and a backward sweep give all of them at once. Verified equal to the slow way on 3,748 cases; 30× cheaper on a 30-unit line. *(run by us, synthetic)*
- Bindu and the "goodness of pronunciation" score from language-learning software are the same test. That gives published numbers to build on.

### 5.3 Three families of witness
The friends are worth more when they see different things.

| Family | What it is | Evidence |
|---|---|---|
| **Neural margin** | the small integer network | unmeasured |
| **Pixels only, no network** | ordered per-stem ink counts; a page-adaptive template comparison; bits needed to describe the ink as one shape versus its rival | counts separated 13 of 21 confusable pairs in four fonts; blind to vowel length unless position-aware; कि/की then 4 of 4; whole-word counts fail *(run by us, clean renders only)* |
| **Text rules** | Phoolu's formats; amounts that must add up; weekday against date; ब/व against b/v in the English copy | — |

**The fork experiment.** If the pixel-only checks reach 60% of the neural check's coverage at the same error rate, the network becomes an untrusted aligner. The "identical on every CPU" problem then shrinks to a few hundred lines of integer code. Run this before investing in neural integer kernels.

### 5.4 Other design changes

| Change | Source idea |
|---|---|
| **Tag-and-probe:** use boilerplate, where the answer is known, to measure hit rate and false-alarm rate on each file without labels | particle-physics triggers |
| **Decide once per shape:** group identical-looking shapes and judge each group once. Hard guard on small marks: a Xerox copier once swapped 6 and 8 this way. | JBIG2 compression |
| **Readability gate:** the headline stroke as a sharpness target; dirt found by stacking a file's pages | scanner test charts |
| **Photocopy family tree:** copies of one original count as one witness | manuscript studies |
| **Footer on pages we write:** about 150 bytes of per-line check codes | printed checksums |
| **Commit the checker's integer outputs:** a decision can be re-checked without the model | DeepSeek-style caching |
| **Server prepares, laptop verifies:** a 300-page case checks in an estimated 1.2 s | — |
| **Remove a friend before optimising it:** test whether each of the seven earns its place | DeepSeek's "delete parts" |

### 5.5 Arithmetic contract *(run by us, synthetic)*
- Wrap-around 32-bit integers give one result whatever the order of additions.
- Keeping activations to 7 bits makes the troublesome x86 instruction exact: 0 of 20,000 rows differed, against 68% at 8 bits.
- A Freivalds self-check costs under 1% and caught the faulty kernel 200 times of 200.

### 5.6 Certificate
- Use Wald's sequential test, so looking early does not break the guarantee.
- **One audit draw, three proofs:** it shows the file is retrievable, re-runs the checker bit for bit, and feeds the certificate.
- Always state the confidence level and report how often re-splits exceed the target.
- Integer scores are valid for the guarantee, but the threshold search needs at least 299 accepted items, and tied scores need a written order.

### 5.7 Models and tokens
- Qwen3.5's Hindi token cost: about 1.8× English, against 3.9× for the older tokenizer *(computed on 12 sentence pairs; repeat on a standard set)*.
- Add Xiaomi-OCR-0 (0.8B, permissive) to the count and the bake-off.
- No pruning of vision tokens in the drafter without a provenance check.

### 5.8 Riskiest assumption
Unchanged: a legally usable set of degraded court pages. Second: nobody has published how detection changes as a checker shrinks below 5M parameters. That curve is the first experiment and would be yours to publish.

---

## 6. Vinti

> **Superseded on 2026-11-17.** Vinti is now a pre-processor for courts, written in Rust, with no witness network and no live draw in the first build. The design of record is [projects/vinti-architecture.md](projects/vinti-architecture.md). This section is kept as history; see §14.

### 6.1 First product: a pre-check tool for one user
Corda's networks died because nobody gained until everyone joined. Go's package checksums and software signing solved the same problem with a private tool first and a shared log second.

| User | Gets, with no network |
|---|---|
| Advocate | limitation period computed from versioned rules; the court's defect checklist; a lockfile of the filing; page-level difference on re-filing |
| Registry | one complete defect notice in one pass; a proof to check instead of a search |
| Company | an evidence pack for unpaid invoices with the 15-day and 45-day clocks |

- It sits on the advocate's side, so it does not collide with Adalat AI's registry tools.
- **Kill test:** 20 advocates for 8 weeks. Stop if returned filings do not fall 30%, or fewer than half still use it.

### 6.2 Protocol v0.1 *(run by us)*
An executable model explored 6.2 million states with a dishonest registry, colluding witnesses, a dishonest litigant and a split network. The v1 design had **17 flaws**. With these rules, every checked property holds in every bounded configuration.

| Rule | Flaw it closes |
|---|---|
| Quorum k = ⌊(n+f)/2⌋ + 1 for n witnesses, f of them dishonest | majority allowed two histories |
| Parties discard checkpoints with fewer than f+1 cosignatures | forks were not provable |
| **Witnesses re-run the rules on entry headers** | two allocations for one case passed in a fully witnessed log |
| The uniqueness key is a public, deterministic hash | a salt hid the duplicate |
| Some witnesses keep copies (mirrors) | two parties alone cannot prove a fork |
| An override names the entry it replaces | override replay |
| A signer never signs two statements for one step | the Chief Justice signs two orders and the registry picks |
| A witness restored from backup counts as dishonest | rollback |
| The judge pool is committed before the random round, with f+1 timestamps | back-dated commitment: attacker 100% |
| The commitment covers that day's case batch; one commitment per case | late filing; double commitment: 100% |
| The court's secret is escrowed; the first draw always completes | refuse-and-redraw: 75% |
| No category edit after commitment | 75% |
| A matter key links duplicate filings | same matter twice: 100% |
| A unique key is final only at "witnessed" or "anchored" | offline double-claims |
| Every signer numbers its statements | rolled-back device |

After the fixes the attacker's chance in the draw is exactly fair.

**What still breaks, by assumption:** more dishonest witnesses than f; a stolen Chief Justice key; the registry and the random source colluding.

**Consequences:**
- **You write the witness.** No library checks what entries mean. This is the original Go engineering in Vinti.
- A verifying witness sees case headers. That is a privacy cost to weigh.
- The court-side secret does nothing against a dishonest registry. It protects only against a bad random source.

**Limits of the model:** at most 2 cases, 3 judges, 5 witnesses, 4 log entries. The log, draw and offline parts were checked separately. Cryptography is assumed perfect.

### 6.3 Allocation: the tilted lottery *(run by us, synthetic workloads)*
"Exactly 1/n with a cap" is impossible: a cap needs moments when some judge's chance is zero. Round-robin in weight tiers also let the score steer the judge (×1.4 to ×2.1) and did not balance weighted load.

**The rule.** Each eligible judge's chance is the fair share, tilted up for those carrying less load and down for those carrying more:

`chance = (1/m) × [1 + ε(2r − (m−1))/(m−1)]`, where m is the number of eligible judges and r is how many of them carry more load.

| Judges | ε | Chance ranges over | Spread in yearly load | Plain random | Least-loaded |
|---|---|---|---|---|---|
| 3 | 1/8 | 29% to 38% | 1.4% | 7.1% | 0.3% |
| 8 | 1/4 | 9% to 16% | 1.8% | 12.2% | 0.6% |
| 20 | 1/2 | 2.5% to 7.5% | 1.7% | 16.3% | 0.9% |

- The chance does not depend on the case's weight, number, timing or batch (proved; checked exhaustively).
- No strategy lifts one filing above 1+ε (proved). The best attack built reached ×1.2.
- Least-loaded balances better but is fully predictable: file dummies, withdraw the misses.

**Costs:** no hard cap; re-filing beats any lottery, so "first draw sticks" is required; each court tunes ε on its own filings.

**Audit:** a running bet on declared versus realised chances. Over 400 simulated years it false-alarmed 0.5% of the time and caught a seed-grinding registry in 52% to 74% of years.

### 6.4 Storage
- **The append-only log is the record.** SQLite is an index that can be rebuilt from it.
- Each case is a pack laid out like the proof tree, so finding a record and building its proof are plain arithmetic.
- Log entries hold salted digests, so content can be expunged when a court orders it.
- **Receipts:** 270 bytes for one line; about 2.5 KB with its proof; a day's slip fits a QR code at 294 bytes.
- **Custody:** three to five encrypted copies across courts, checked by small random challenges, with the key split so no single court can read another's file (66 bytes per court).
- DeepSeek's 3FS does not fit court laptops. Four of its ideas do: copy-on-write with one atomic commit, committed and pending versions, epoch numbers, recovery by difference.

### 6.5 Authority and procedure (candidates; need a lawyer and partner data)

| Idea | From | Status |
|---|---|---|
| Chief Justice as root key; roster, pools and rules are what the root signs | software update security | partly taken (a 2026 paper does this for published laws) |
| Release and compress: give up a date early and keep your place | air-traffic slots | closest prior work is a 2025 paper on a *paid* market; needs a full read |
| Priority inheritance: a stay inherits the urgency of the trial it blocks | operating systems | no court use found in one search |
| Proof of pendency: each litigant can check their case is counted | exchange audits | none found |
| Alarms on unusual input edits | drug-safety monitoring | none found |
| Procedure as a typed protocol with budgets that get used up | programming languages | — |
| Its own time: deadlines as integer date arithmetic on a signed court calendar; "not before" a random round and "not after" a co-signed checkpoint, with no trusted clock | how SpaceX counts its own seconds | a sharpening of the pre-check; see [projects/vinti.md](projects/vinti.md) |

Rejected because they break the draft regulations or judicial independence: paid slot markets, any scoring of judges or lawyers, timers that dispose of a case.

### 6.6 Government facts, corrected
- Hash verification of court records is in real use in Karnataka. What it lacks is what Vinti adds: typed states, re-checkable rules, receipts for parties.
- A High Court tender shows the entry bar: five years in existence, ₹5 crore turnover, four prior government blockchain projects. The route is a partner, a grant or an arbitration centre.
- The data-protection Act also exempts processing "necessary for enforcing any legal right or claim", which helps the private uses.

### 6.7 Friends

| Friend | Job in v2 |
|---|---|
| Vinti the Asker | the pre-check tool; receives and types a filing |
| Tula the Scale | the tilt: who is carrying more |
| Paasa the Dice | the committed, replayable draw |
| Ghadi the Clock | timers: limitation, statutory clocks, effort estimates for case files |
| Bahi the Ledger | the log as the record |
| Pratyaksh the Eyewitness | the verifying witness; mirror copies; random challenges |
| Kasauti the Touchstone | the running audit; one draw, three proofs |

---

## 7. Shared pieces

### 7.1 Kernels written once

| Kernel | Used by |
|---|---|
| Integer max-plus alignment with the one-pass swap scan | aKriti check; Shruti check |
| Integer arithmetic contract (§5.5) | every verdict path |
| Small weighted state-machine engine (about 1,200–1,800 lines, estimated) | renderer, formats, numbers; about four of the seven friends fit it |
| Check module: mod-97, PAN, GSTIN, dates | Ank; Phoolu; Vinti |
| Sequential certificate and audit draws | aKriti; Shruti; Vinti |
| Receipts and Merkle proofs | all three |

### 7.2 Languages

> **Superseded:** Rust for all our code, Vinti included (arch-0006, accepted 2026-11-16). Go is dropped. C++ only inside LibreOffice; Python for training only.

Unchanged: Python for training, Rust for the core, Go for Vinti's log and witness. The rules compile to one WebAssembly module run from Go. LibreOffice's Rust binding is experimental and not in standard builds, so an extension ships its own library.

### 7.3 Hindi numbers *(computed from a hand-made sound table; needs a speech test)*
- Of 4,950 pairs from 0 to 99, 117 sound close as words.
- A misheard number word can change two digits at once (उनतीस → उनतालीस is 29 → 39). Standard check digits miss 2–4% of these; mod-97 missed none.
- Digit-by-digit in Hindi leaves twelve weak pairs (mostly सात/आठ). English digits leave eight different pairs. Both together leave none.

### 7.4 Compute
- 200 Colab units a month is about 117 L4 hours.
- The Mac's CTC loss gives wrong gradients for label sequences of 512 or more in current releases; fixed in the development branch on 7 Nov.

---

## 8. What is new, after testing

"Open" means not found in a small number of searches. Each needs a proper pass before a paper.

| Idea | Verdict |
|---|---|
| Bit-exact per-unit margin checker with a signed receipt, shared across print and speech | partly new |
| Ordered ink syndromes as a check on a transcript | open |
| Tag-and-probe calibration from boilerplate | open |
| Photocopy family tree as witness counting | open |
| Correction cost as Shruti's objective | least prior work found |
| Hindi numeral confusion classes with a matching check and read-back | open (small) |
| Spoken receipt code in Devanagari syllables | open (small); must beat digits in a phone test |
| Witness that re-runs the rules for at-most-once | to be surveyed |
| Tilted block lottery with a proved ceiling | new for courts; proofs in the report |
| Court-run key escrow | open (small) |
| Proof of pendency; input-edit alarms; priority inheritance across courts | none found in one or two searches |
| One audit draw, three proofs | partly new |
| Detection versus checker size below 5M parameters | unpublished |

---

## 9. First experiments, cheapest first

| # | Experiment | Decides | Where |
|---|---|---|---|
| 1 | Script-neutral error of the base on your own 30 minutes | Shruti's base | Mac |
| 2 | Is the right word among the alternatives? | type-to-fix, vocabulary, lattice | Mac |
| 3 | Share of Hindi errors that are vowel length | how much Bindu matters for speech | Mac, an afternoon |
| 4 | Check-digit arithmetic on real number output | Ank | Mac, an afternoon |
| 5 | Hindi token count of four drafters on 50 court lines | aKriti's drafter | Mac |
| 6 | Ink syndromes on photocopied renders | the fork in §5.3 | Mac |
| 7 | Detection versus checker size | the central idea | Mac, then Colab |
| 8 | Run the Vinti model and the lottery code yourself | understanding | Mac, minutes |
| 9 | Vinti pre-check with five advocates | the first product | — |

---

## 10. Decisions that are yours

1. Shruti's public name.
2. Ownership amendment.
3. Repository shape.
4. Naming: kind-and-unit, or literal LibreOffice prefixes.
5. How strict "I write the core" is.
6. Reference machines: which cheap phone and old laptop.
7. Marking about 30 older docs as superseded.
8. **New:** whether Vinti's pre-check tool becomes the first Vinti deliverable.
9. **New:** whether verifying witnesses may see case headers.

---

## 11. Still unverified

- How High Court arbitration centres pick an arbitrator from a panel.
- Onboarding terms for the national blockchain framework.
- The base model's score on the standard Hinglish benchmark.
- The LibreOffice prefix table (the wiki blocks automated readers).
- Most 2026 prior-art checks, which rest on search summaries.
- Three legal questions for a practising lawyer, listed in `invent-vinti-by-analogy.md`.

---

## 12. Killed in this round

| Idea | Why |
|---|---|
| Random sampling by witnesses so a file "cannot go missing" | with 5–25 named courts, ask all of them |
| Erasure-coded storage across courts | saves about one disk a year; less available than three copies |
| Compression as an anomaly detector | fired on every new name; missed an inserted "न" |
| Read, render, read again as a quality score | a wrong reading renders back as itself |
| Low-discrepancy lottery | one draw per round becomes certain |
| Round-robin in weight tiers | steerable by the score; does not balance |
| Freivalds' check as an outside audit | re-running takes milliseconds |
| Residue number systems | four times the work; fails at comparisons |
| Pāṇini's ordering for class tests | a bit mask is as fast |
| Learning spelling by shortest description | plain counting was more accurate |
| Block designs for 5–7 courts | everyone signs for everyone; kept for 25 |
| Looped-depth models | confirmed dead by new results |
| DeepSeek's session-resume trick on verdict paths | only 6% of positions bit-identical |
| "Seven friends are seven state machines" | about four fit |

---

## 13. Added 2026-11-11

- **Vinti's whole system, with names:** [projects/vinti-architecture.md](projects/vinti-architecture.md). Panch (witness network), Bahi (log), Daftar (file store), Niyam (rules), six screens.
- **A speed rule:** every screen action answers within 400 ms or shows progress at once (the Doherty threshold, IBM, 1980s). It is a tested limit, not an aim.
- **aKriti in LibreOffice** is built into LibreOffice itself, not as an extension on TejOCR.
- **An idea to test later, not adopted:** "deletion tuning" (arXiv 2611.10866) adapts a model by zeroing under 0.05% of its weights, so the change is a small bit mask. If it works on small speech and vision models, a language or a court's vocabulary could ship as a mask over one pinned base. The abstract does not say which model sizes were tested, and the authors' posts describe 7B to 30B language models, so this is unproven at our sizes.

## 14. Added 2026-11-17

Rulings by Devansh on 2026-11-16. The dated list is in the [decisions index](decisions/README.md).

- **Motto:** account for every bit.
- **Accuracy before size.** Each model has an accurate tier (Vinti, courts) and a small tier (LibreOffice, Collabora Office, FilterTube, phones), from one Rust runtime. Bits are spent where measurement says they buy accuracy.
- **Vinti is a pre-processor for courts and never judges.** Fetch, read, case sheet, four passes, plan, court decides, events, feedback. Courts and government are the main user; companies get a separate product. Design: [projects/vinti-architecture.md](projects/vinti-architecture.md).
- **Vinti's network:** one add-only log per court, countersigned by the supervising court after replay. The witness network of §6.2 and the live draw of §6.3 are out of the first build. The draw returns later, auditing only.
- **Vinti connects to what government runs** (case number, digital signatures, the National Blockchain Framework) and depends on none of it. It stays separate from DRISTI.
- **Rust everywhere.** The agreed exceptions to "our own" are in the decisions index.
- **Shruti's voice is our own,** trained on open recordings after our own hearing model. Inside courts, speech is a feature of Vinti.
- **Corrections from this round:** a court model with invented rates overstated the gain (it is 1% to 8%, not 45%); copies of aKriti debating each other were cut, because independent readings with a vote score higher; "nothing like this exists" must not be claimed.
