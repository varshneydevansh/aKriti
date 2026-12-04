# 0014: How Shruti gets its own hearing model

> **[SUPERSEDED 2026-11-29]** Superseded by `lipi/CONSTITUTION.md` Art. 20 (permissive open weights under Apache-2.0, MIT, and OpenMDW-1.1 are permitted for both `aKriti` and `Shruti` behind canonical contracts) and `Shruti/docs/BLUEPRINT_2026_11.md` §9. Kept for historical record.

**Date:** 2026-11-11. **Status:** superseded. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/shruti-own-model/

## The question
Shruti may ship no borrowed model weights (ADR-0004), so how does one person with a Mac and about 117 L4 hours a month train a hearing model for Hindi, English and Hinglish from nothing? In what order do the three proposed methods come, and how well will the result hear?

## The options
Terms used below:
- **Word error**: the share of words written wrong, in percent; lower is better. **Raw** counts a right word in the wrong script as wrong; **script-neutral** does not.
- **Gain**: always relative. Going from 40 to 36 is a gain of 10%.
- **Streaming**: the model writes while you speak and hears at most about half a second ahead.
- **CTC**: the simplest way to train a speech model. For each short slice of sound it scores every letter, and one loss teaches it.
- **Pretraining (BEST-RQ)**: first teach the model on audio that has no transcript, by hiding stretches and making it guess them; train on transcripts afterwards.
- **L4 hour**: one hour on the Colab GPU. **Labelled hours**: audio that comes with a human transcript.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Labelled speech only** (advocate 1) | about 1,950 labelled Hindi hours exist; one loss, one stage; one run fits a month | its proof models started from English weights, not from nothing; public speech is news and interviews, not dictation; runtime planned at 1 week | 10 weeks claimed; 16–20 with the real runtime |
| **B. Pretraining first** (advocate 2) | uses Vaani's 13,900 hours that have no transcript; one model seeds later languages; adapts on the device without labels | gain is 32% with 10 labelled hours and 4% with 100, and we have 1,950; takes a month's allowance; a second loss to explain | 10 weeks claimed; two months of allowance |
| **C. Devansh's voice first** (advocate 3) | tested on the real task; his typed text settles the script of each word; tunes overnight on the Mac | no published result from nothing; its 400-hour base is expected at 35–45%; may learn one voice and one microphone | 6–8 weeks claimed, plus 10 hours of recording |
| **D. Staged: A's training, C's test and speech from the first run, B behind a gate** (chosen) | one pipeline, one loss; judged on own speech from week 1; no month spent on a 4% gain | strangers wait for version 2; Devansh records 2.5–10 hours; Vaani's untranscribed hours idle until month 4 | 3 months to first own use, 5 with the integer runtime, 9 to version 2; ₹0–3,000 |

## Decision
**Option D:** one streaming CTC model of about 20 million parameters, built in this order: (1) week 1, a three-run test on the Mac; (2) weeks 2–4, licence ledger, label normaliser and feature files; (3) weeks 5–8, version 1 trains on the L4 on about 1,950 labelled Hindi hours plus 300 English, with Devansh's speech in every batch, while the Rust runtime is written in floats; (4) weeks 9–12, our decoder, a word table from his typed text, a copy tuned to him overnight on the Mac, and the kill check; (5) months 4–9, the integer runtime, then version 2 on more data.

- **The labels exist and one run fits.** IndicVoices 803 h, Vaani about 1,000 h and Kathbath about 150 h are all CC-BY-4.0 (cross-examination §2). One 20M run takes 65–85 of the 117 L4 hours (estimate from `evidence/research-compute-efficiency.md` §2.2).
- **Pretraining pays only when labels are scarce.** With 10 labelled hours it cut error by 32%; with 100, by 4% (arXiv 2203.16973, as corrected in the cross-examination). One pass over 960 h cost 109 V100 hours (arXiv 2405.04296).
- **No public set is Hinglish dictation, and own speech costs no GPU.** No personal model trained from nothing is published, so week 1 measures the gain instead of assuming it.
- **The runtime is the larger cost, so the model keeps one shape and one loss.** The cross-examiner estimates 3–4 weeks in floats and 4–8 in integers; each brief allowed one week. Stock 8-bit runtimes agree on only 958–965 of 1,000 outputs across machines (arXiv 2609.16085), so Art. 22 needs our own integer kernels, and training imitates 8-bit rounding from the first run.

## What accuracy to expect, honestly
Nothing below is measured. Months 3 and 9 are the cross-examiner's estimates; I made Hinglish worse because MUCS is now a test only. Week 1 is my estimate.

| When | Model | Data | Expected word error | How sure |
|---|---|---|---|---|
| Week 1 | 6–8M, trained on the Mac | 100 public hours, then plus 2 own | read Hindi 45–55; own dictation 60–80. It ranks the options; it is not a product number | Low |
| Month 3 | version 1: about 20M, streaming, 8-bit | 1,950 h Hindi, 300 h English, 2–10 h own | read Hindi (Kathbath) 20–28; Hinglish (MUCS, raw) 35–45; own dictation, tuned, script-neutral 22–35; strangers' Hinglish 35–50 | Low: nobody has published a Hindi model of this size trained from nothing |
| Month 9 | version 2 | version 1's data plus Vaani hours labelled by our own model | read Hindi 14–19; Hinglish (MUCS, raw) 28–38; own dictation 12–20; strangers' Hinglish 25–35 | Low |

The kill rule (30% script-neutral on own dictation, spec §4.2) is a coin toss at month 3.
For comparison, large open models: IndicWhisper (0.8B) scores 10.3 on Kathbath; the 0.6B streaming model scores 6.8–8.1 on Hindi (FLEURS) and 42–56 raw on a community Hinglish set, mostly from writing the wrong script; the 30B model scores 19.3 on MUCS. The other team's 30 MB model scores 35.2 on MUCS, with MUCS in its training data and a borrowed start.

## Data we may use
| Dataset | Hours | Licence | Usable in a shipped product? |
|---|---|---|---|
| IndicVoices Hindi (interviews) | 803 | CC-BY-4.0, behind a sign-up gate | Yes, once the gate terms are read |
| Vaani Hindi, transcribed | about 1,000 | CC-BY-4.0 | Yes |
| Vaani Hindi, no transcript | about 13,900 | CC-BY-4.0 | Yes, from month 4, labelled by our own model |
| Kathbath Hindi (read aloud) | about 150 | CC-BY-4.0 (its card also says CC0) | Yes |
| LibriSpeech (read English) | 960 | CC BY 4.0 | Yes; use about 300 h. American accent: no licensed Indian-English set is found yet |
| Devansh's own recordings | 2.5, then up to 10 | ours | Yes; 30 unscripted minutes are locked as the test |
| MUCS Hindi-English lectures | 90 | CC BY-SA 4.0 | Test only: share-alike may bind our weights, and a third of its test sentences sit in its training part |
| Shrutilipi Hindi (radio news) | about 1,558 | CC-BY-4.0 tag | No, until two things are settled: the radio's permission, and that a borrowed model matched its text to its audio |
| SPRING-INX Hindi | 316 | not read | No, until read |
| GigaSpeech | not counted | research only, no commercial use | No |

Rule applied: labels written by someone else's model are borrowed weights by another road, so they are out; labels written by our own model are in. ADR-0004 is silent on this. Devansh confirms it.

## What we give up
- **Hearing as well as the large models.** At month 3 we expect 20–28 on read Hindi where a 0.8B open model scores 10.3. Strangers' Hinglish at 35–50 cannot be released.
- **An app this year.** Devansh's first daily use is month 3 at the earliest, and only if the kill check passes. Everyone else waits for version 2.
- **Three kinds of help, for now.** Vaani's 13,900 untranscribed hours, pretraining's reusable starting weights, and MUCS and Shrutilipi as training data.

## What would change this decision
- **Kill check at month 3.** Own dictation above 30% script-neutral after tuning, or the right word among the model's alternatives less than 90% of the time (spec §4.6): no app work; go straight to version 2. Still above 30% at month 9: training from nothing has failed at this budget, and the choice is to reopen ADR-0004 or stop.
- **Pretraining returns** when a like-for-like run (same model, labels and steps) beats a random start by 10% or more on own dictation, or when a new language has under 100 labelled hours.
- **Data.** If IndicVoices' gate terms bar a shipped product, version 1 falls to about 1,150 hours and clearing Shrutilipi becomes the first job. If going from 1,000 to 1,950 labelled hours gains under 10%, version 2 grows the model, not the data.

## First step
One experiment on the Mac, this week. Record 2.5 hours of your own speech: 2 hours reading text you have already typed, and 30 unscripted minutes that you type out by hand and lock as the test. Train a 6–8M streaming CTC model on 100 public hours (70 Kathbath Hindi, 30 LibriSpeech), about 10 hours a run, three runs: (1) plain one-directional convolutions; (2) a Conformer (convolution plus attention) that looks at half-second chunks; (3) the better of the two plus your 2 hours.

Report script-neutral word error on the locked 30 minutes, and how often the right word is among the alternatives. Run 1 within 10% of run 2: convolutions win, because they need fewer kinds of operation in Rust. Run 3 gains 30% or more: record 10 hours before version 1. Keep clips under 20 seconds, because the Mac's CTC loss is wrong for long label rows (spec §7.4). Score the open 0.6B model on the same 30 minutes as the bar to beat.
