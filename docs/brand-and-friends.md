# Brand and little friends: aKriti and Vinti

**Date:** 2026-11-11. **Status:** active. The engine detail is in the [master spec](master-spec-2026-11.md) §4.5, §5.3 and §6.7.

The friends are not decoration. Each one is one part of the engine, and each measures or checks a different thing. They do not vote: a study of AI judge panels found nine judges worth about two, because their mistakes coincide.

Artwork lives in `images/aKriti assets context/`. Shruti's brand file is in the Shruti repo at `docs/BRAND_AND_FRIENDS.md`.

## 1. Three sister brands

| Project | Lead colour | Main character | Friends |
|---|---|---|---|
| aKriti | red `#ff1022` | Kriti the Seer | Bindu, Rekha, Kagaz, Uljhan, Mohar, Phoolu |
| Shruti | purple `#5b3aa4` | Shruti the Listener | Lehar, Saans, Lipi, Naam, Ank, Uljhan |
| Vinti | not chosen | Vinti the Asker | Tula, Paasa, Ghadi, Bahi, Pratyaksh, Kasauti |

- Shared: warm cream paper, crayon line, Barriecito / Delius / Delius mono.
- **Uljhan** appears in both aKriti and Shruti, unchanged. Doubt works the same way in documents and in speech.
- Kriti and Shruti are drawn from Devansh's sisters.

## 2. aKriti's seven: what each one measures

| Friend | Measures | Shows in the workbench as |
|---|---|---|
| **Kagaz** the Page | rotation, skew, which scripts are present, scan or born-digital, whether the hidden text layer matches the pixels | page badge and rotation overlay |
| **Rekha** the Line | lines, reading order, tables, boxes snapped to the ink | line and box overlays |
| **Bindu** the Dot | confusable characters, scored as a margin against each rival: ब/व, घ/ध, भ/म, द/ध, त/ट, ि/ी, ं/ँ, 0/O/० ; ordered ink counts | per-akshara candidates with margins |
| **Mohar** the Stamp | ink that is not text: stamps, seals, signatures over text | stamp overlay; also the "read and checked" seal on an accepted block (it was "verified by Mohar", which could be read as "this stamp is genuine") |
| **Uljhan** the Fuzzy One | disagreement between sources; what goes to human review | the purple scribble on a doubtful block |
| **Kriti** the Seer | the Zone 2 reasoning layer & guide's voice (separate from `Pramana` / `score_bp`, the Zone 1 integer checker score) | "I spotted something. Wanna take a look?" |
| **Phoolu** the Flower | is it well-formed: dates, section numbers, case numbers | format flag on a field |

**How the readings combine (`Pramana` / `score_bp`):**
1. Hard gates first (for example, an upside-down page is fixed before anything is read).
2. A monotone integer scorecard.
3. One threshold with a stated error rate.

All seven readings are integer and reproducible, so two machines reach the same verdict.

Corrections by the user are recorded for every friend as a hash-chained record; they are not one friend's job.

## 3. Vinti's seven: a checklist

These are rule checks. A case step is complete when all that apply have passed.

**Jobs proposed on 2026-11-17 to match the new design,** in which Vinti is a pre-processor for courts ([projects/vinti-architecture.md](projects/vinti-architecture.md)). The earlier jobs are in the table below them.

| Friend | Checks, in the new design |
|---|---|
| **Vinti** the Asker | the case is fetched and its case sheet is complete; every field says where it came from |
| **Tula** the Scale | work left: the case's judge-minutes weighed against the diary of sitting minutes |
| **Paasa** the Dice | random samples: accepted fields re-checked by chance. Later, the audit of a judge draw |
| **Ghadi** the Clock | dates: limitation, a firm date for every case, and whether the case is ready for it |
| **Bahi** the Ledger | every step is written to the log, which is the record |
| **Pratyaksh** the Eyewitness | the supervising court replayed the entries and countersigned |
| **Kasauti** the Touchstone | feedback: actual time against the estimate, and a check for drift in every input |

Earlier jobs (2026-11-11):

| Friend | Checks |
|---|---|
| **Vinti** the Asker | the pre-check tool; the filing is received and given a typed state |
| **Tula** the Scale | the tilt: judges carrying less load get a slightly higher chance |
| **Paasa** the Dice | the draw matches the judge pool committed before the public random round |
| **Ghadi** the Clock | timers: limitation and statutory clocks; the effort estimate for the case file |
| **Bahi** the Ledger | every step is written to the log, which is the record |
| **Pratyaksh** the Eyewitness | enough other organisations have re-run the rules and cosigned; some keep copies |
| **Kasauti** the Touchstone | the running audit of the draw; one random sample that checks storage, the reading and the error rate |

- Pratyaksh means "seen directly". It signs only a log state it has verified, never one it was told about.
- Ghadi estimates the **case file**, never a person. The Supreme Court's draft AI regulations ban scoring people.
- Vinti's characters are named but not drawn yet.

## 3b. Roster rules (proposed 2026-11-22)

Devansh's idea: each agent has its own expertise, taste and identity, like the legends in Apex Legends. We already have the roster, seven and seven. What it needs is discipline in how it is shown. One difference stays in view: a friend in aKriti is a measurement and a check in Vinti is a rule. Neither holds an opinion, and no screen may suggest it does.

| # | Bolio, aKriti and LibreOffice | Inside courts (Vinti) |
|---|---|---|
| 1 | One friend, one measurement, one overlay colour | One check, one rule number, one row. The plain name comes first: "Dates (Ghadi)" |
| 2 | Every friend's name sits beside a plain word: "Mohar · stamp" | No faces, no speech bubbles, no first person. Objects only, such as a clock or a ledger |
| 3 | Only Kriti speaks in sentences. The other six show marks and numbers | Nothing speaks. Fixed verbs only: checked, counted, differs, missing, signed |
| 4 | Friends never talk to each other. Disagreement is Uljhan's mark | Independent readers appear as a tally ("3 of 3 agree"), never as a dialogue |
| 5 | Every line a friend shows is a fixed, hand-written string. No model writes it | Every row shows the rule, its inputs with their page, the result and who signed |
| 6 | A "plain names" switch turns the characters off | Plain mode is the only mode on printouts, receipts and exports |
| 7 | One flat colour and one simple shape each, readable at 16 pixels | Character art lives in training material and the About page |

Three risks to fix:

- **Tula's scales** are the world's picture for judging. Tula weighs minutes of work. Inside courts, label the unit every time or drop the picture.
- **Paasa's dice** beside a case suggest chance in justice. Inside courts call it "random re-check".
- **Mohar's seal** now says "read and checked", because aKriti cannot say whether a stamp is genuine.

Each friend gets a one-page character sheet: its one ability, colour, shape, and the one line it may show.

## 4. Open brand items

0. Motto for all three projects, decided 2026-11-16: **Account for every bit.** Inside courts, speech is shown as a feature of Vinti, not under the name Shruti.

1. Vinti's lead colour and character designs.
2. Shruti's artwork (prompts are in the Shruti brand file).
3. ~~Shruti's public product name.~~ **Settled 2026-11-22:** the product is **Bolio**, built on Shruti. Shruti stays the name of the engine and the model family, as the Shruti repository's `BOLIO_PRODUCT_LANE.md` already says. Three other products use "Shruti" for speech (NIC's AI Shruti, Gujarat's Nyaya Shruti, Udgam Labs' model), so the public name avoids the clash.
