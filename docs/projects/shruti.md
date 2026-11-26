# Shruti

**One page. Updated 2026-11-17.** Detail: [master spec](../master-spec-2026-11.md) §4. Characters: Shruti repo `docs/BRAND_AND_FRIENDS.md`.

## What it is
Shruti is the speech engine. The product built on it is **Bolio** (Devansh, 2026-11-22; defined in the Shruti repository's `BOLIO_PRODUCT_LANE.md`).

Speech for people who speak Hindi, English and both mixed together. Dictation comes first. Then it reads text aloud, and then it holds a spoken conversation. Later it covers the other Indian languages.

## Who it is for
You first. Then advocates, doctors and anyone who dictates all day in Hinglish. Then LibreOffice users and court staff.

## How it works

1. **Hear.** Our own speech model, trained by us from scratch, turns sound into candidate words with scores.
2. **Decide.** For each stretch of speech Shruti picks the cheapest action for you: write it, show a gap, ask again, or wait.
3. **Write it your way.** Each word is written in Devanagari or Roman, with your spelling, and can be changed afterwards.
4. **Check.** Numbers, dates and IDs are checked with rules that already exist in Indian life.
5. **Fix cheaply.** Type two letters, say it again, or spell it "क से कमल".

## What is new

| New thing | Why it matters |
|---|---|
| It aims to reduce your effort to correct, not just the error rate | One wrong name that takes ten seconds to fix is worse than three small slips |
| Script chosen per word, learned from you | The open model writes no Roman words where people write four in ten |
| Type-to-fix across scripts | `va` finds वार्ष्णेय |
| Hindi numbers read back in two codes | उनतीस and उनतालीस (29, 39) cannot be confused |
| Random spot-checks keep its confidence honest | A word you did not correct is not proof it was right |

## What we write ourselves
Everything that ships, including the speech model itself. Shruti uses no borrowed model weights. Other people's models are run only in experiments, as a bar to beat.

## Stages

| Stage | You end with |
|---|---|
| Hearing (weeks 3–5) | measurements of other models on your own speech, as the bar to beat |
| Writing your way (5–8) | the renderer and the Hindi numbers table |
| Your own model | a hearing model you trained and understand |
| App (after the model) | a Mac app that types into any window; LibreOffice dictation |
| Speaking (after the hearing model) | read-aloud in our own voice, with numbers that cannot be misheard |

## Two tiers (from Devansh's ruling of 2026-11-16)
Accuracy comes before size. Devansh's ruling: people who dictate care more about the right word than about memory.

| Tier | Where it runs | What matters most |
|---|---|---|
| **Accurate** | Vinti, courts, the Mac app | Getting it right. Its size is set by measurement |
| **Small** | LibreOffice, Collabora Office, a phone | Fitting and being fast. Some mistakes are acceptable |

Both tiers use one Rust runtime and one front end. For each model we plot how accuracy falls as it shrinks and pick the point just before it drops. The 20-million-weight size in decision arch-0014 is a starting point for the small tier, not a limit on the accurate one.

## The voice (updated 2026-11-17)
- **The accurate voice comes first.** Its size is whatever a listening test and a recogniser's error rate say it needs.
- **The small voice: about 5 million parameters**, with no separate sound-wave model. A published open model, tiny-voca, does two English voices at 4.5 million and runs about 70 times faster than real time on a processor. It mishears some words. We take it as proof that a model can be made that small, and as a shape to learn from. No code or weights are taken.
- **Trained on real open recordings**, not on audio made by another model. One Hindi set, Rasa, has 50.8 hours under an open licence. Audio made by an outside model would be borrowed weights by another road, which decision arch-0014 rules out.
- **Timing comes from our own hearing model**, so the hearing model is built first and the voice second.
- **A middle size:** 9 to 18 million parameters with our own sound-wave model, if the small one sounds buzzy or misreads words in a listening test.
- **Estimated cost of one training run for the small voice:** 6 to 8 hours on one rented graphics card. Not measured.
- **Where training can run:** rented by the second on Hugging Face Jobs (read 2026-11-17: an L4 card at $0.80 an hour, an A10G at $1.00, an L40S at $1.80, an A100 at $2.50). A job stops after 30 minutes unless a longer limit is set. It is a training tool that never ships, and only open recordings go there. No account or spend exists yet.
- **How we measure it:** time to first sound, speed, peak memory and a speech recogniser's error rate, on one processor thread, with every audio sample published. A public benchmark of 14 small voices (Eren Golge, 11 November 2026) does this and shows model cards often overstate speed. The bar from that test: first sound in about 80 to 120 ms.
- **No reading of emotion from a voice** inside courts. That would be profiling a person.
- **Inside courts** speech is a feature of Vinti, not shown under the name Shruti.

## Beside other small Hindi models (read 2026-11-17)

| Model | Size | Hindi word errors per 100 | Notes |
|---|---|---|---|
| Udgam Labs' "Shruti" | 29.5 MB | about 20; 35 on Hinglish | Same name as ours. Tuned from another lab's weights. Keeps 69% of English words in Latin letters. Runs a second or two behind |
| Adalat AI's Koyal | about 0.5 GB | about 11 to 12 | Made for court dictation. Writes digits and punctuation directly. Not trained for mixed speech (58 on Hinglish) |
| Sarvam Edge | about 294 MB | not published | Closed |

All figures are the makers' own or Udgam's tests. None is ours.

**What nobody has yet, at small size:** Hinglish in mixed script, digits and punctuation written directly, court words and names, and the same output on every machine. Those are our targets.

**Where we will trail:** at 30 MB a model built from nothing will be behind one tuned from another lab's weights, and general Hindi accuracy belongs to models 20 times larger.

**Recipe ideas we can use, with no outside model:**
- The open speech sets already mark which words are English, by hand. Those marks give per-word script targets.
- Train at low precision from the start, and test the file that ships.
- Train on written-form text, so digits and punctuation come out directly.
- Clips of silence in training, plus a loudness gate, so nothing is invented in silence.
- A word list beside the model. In one transliterator it added about 10 points for Hindi.
- Favoured phrases at decoding time. Your corrections and a court's word list go there.
- A decoder that cannot loop. Udgam's repeats itself on 1.2% of clips.

**More ideas noted on 2026-11-22, all usable with no outside model:**
- When a new sound or letter is added, start its numbers by hand from the nearest known ones in our own model, then train briefly. One Sanskrit voice was made this way by changing 0.2% of a model.
- Do not trust a home-made score alone. That same voice scored 1.00 on its maker's test while a listener still heard it wrong.
- Our own larger model, fed clean audio, can teach our own smaller model fed noisy audio with a second voice in the room.
- A tiny scorer for the fix step: one 1.9-million-parameter model fixes few typos but is right in 94% of the fixes it makes.
- Measure how much each part of a model suffers at fewer bits, then spend bits under a budget. This is constitution Art. 28 as a tool.
- Timing labels must come from our own model. The small voices we studied (tiny-voca, Alpa) take theirs from an outside aligner, and tiny-voca's audio is made by another model, so their route is closed to us.

**What Bolio is judged against (read 2026-11-22):** FluidVoice and Hex. FluidVoice's best model is tuned from NVIDIA's Parakeet, covers 25 European languages and has no Hindi. Hex is a Rust app that runs other people's models. They win on breadth. Bolio can win with one user: a person who speaks Hinglish, wants each word in their own script, and must not get a number wrong.

**Read on 2026-11-23** (report: `LOCAL_DOCS/claude-finalization-2026-11-01/evidence/`, the two studies dated 2026-11-23):
- **Voice Studio** is a free app with six voice jobs and no model of its own. Its voice uses borrowed weights under a non-commercial licence, and its dictation is Whisper Tiny. Two things to copy: say "Inserted" only when the text truly arrived, otherwise "Copied"; and put "hear it first" beside "Download".
- **Dessa** (Block, October 2026) is a speech-to-speech research preview: it listens and speaks at once. It is waitlist only, with no numbers, and it cannot type. Before Shruti's conversation stage is designed, decide whether it listens while it speaks.
- **Aksharas stay the output unit.** H-Net learns where to cut bytes into chunks. It wins only at about a billion weights and tens of billions of bytes, has no speech results, and on Hindi its cuts collapsed without help. Learned cutting is a later experiment on audio frames only, against a fixed-step control.
- **Our own runtime is lighter for certain, and faster only for a small model with code written for that one model.** We do not write a training framework, graphics-card code, or a general importer.
- **"8-bit" is not the same bits everywhere.** Two 8-bit engines agreed on only about 960 of 1,000 inputs in one study, because of rounding and one x86 instruction that saturates. So the rounding rules go into the model format, and the plain and fast paths are checked against each other on the user's machine (S3.9, S3.11, S3.12). No shipped speech or document product was found that promises the same bits across chip makers.

**Tricks moved from a box-finding model (LocateAnything, 2026-11-24).** It writes a whole box in one step and falls back to a slow path only when the fast one stumbles. The same shape fits Shruti: decode quickly, and search harder only on the stretch the check rejected (S6.17); speak a whole akshara as one block (S5.8); teach "nothing here" with sound that is not ours to write (S6.18); and train one body with a quick and a careful way of answering (S6.19). All four are experiments with nothing run.

**Turning numbers before rounding them (TurboQuant, through Atomic Chat, 2026-11-26).** Rounding to few bits hurts most when a few numbers are much larger than the rest. A sign-flip and a Hadamard turn, which need only additions, spread the large values evenly first. Experiment S3.13 tests whether one scale then does the work of a scale per block. Nothing run.

**Running the same layers more than once (Inkling, re-read 2026-11-23).** The verdict of 2026-11-22, "reading and hearing will not gain", was wrong. Report: `study-inkling-family-2026-11-23.md`.
- In small speech models of the same stored size, looping lowered word errors: 3.72 to 2.98 at 5 million weights (Google, 2023).
- At the same running cost, a plain model is still a little better. So looping buys a smaller download, not a faster or more accurate model. That suits the browser tier.
- Gains stop near three passes. Four was worse than three.
- A looped model broke completely at 4 bits with one scale per layer (84% to 0% in one study), and held with a scale per block.
- Three experiments follow: S6.14, S6.15 and S6.16.

**A data rule (Claude's call, 2026-11-17):** the first model trains only on sets where a person wrote the text and the pairing was not made by a model. Sets whose audio and text were matched by a model wait until our own hearing model can match them again.

**The name:** three products already use "Shruti" for speech: two government court tools and Udgam's model. Shruti stays the project's name. Its public product name is still open.

## Beside ElevenLabs and Sarvam
- **ElevenLabs** (Eleven v4, September 2026) and **Sarvam** (22 Indian languages) both run in their own cloud. On a Hindi test board their best hearing models score about 3.7% to 5.5% word error. Ours will be behind that at first.
- **What Shruti has that they lack:** it runs on your own machine, it writes each word in your script, it is built for cheap fixing, and its numbers are read back in two codes. A checker for gender and respect forms in Hindi is planned first, because their dubbing has no control for it.

## Languages
Changed 2026-11-23 (Devansh): the other Indian languages are worked on alongside Hindi, English and Hinglish, not after them.

How, without losing accuracy (Claude's calls):
- **Built for every script from the first day.** The akshara rules are generated from Unicode's files for nine scripts at once (L1.7). The model's design does not assume Hindi.
- **Hindi, English and Hinglish are still the first to ship,** because Devansh can judge them himself.
- **A language is called supported only when two things exist:** a test set, and a named person who reads that language and has checked the errors.
- **The order comes from a count** (S1.11): open hours where a person wrote the text, and who we know that can check it. Marathi and Nepali share Hindi's script, so they are the cheapest to try.
- **One experiment early** (S6.12): add a second language to the small model and measure what Hindi loses and what the new language gains.
- **Mixing with English is its own work in each language.** Tamil with English is not Hinglish.

**Where the data is** (counted on 2026-11-11; report `shruti-data-per-language.md` in the evidence folder):
- About 20,200 hours of open speech with text written by people, across the 22 scheduled languages. 20 of the 22 have 300 hours or more. Main sources: IndicVoices, SPRING-INX, Vaani, Kathbath, Common Voice.
- Suggested order after Hindi and English: Marathi, Bengali, Tamil, Telugu, then the rest by which reader turns up first.
- More, later: about 29,000 hours of Vaani audio with no text, which our own model may label. RESPIN's 10,400 hours (Bhojpuri, Magahi, Chhattisgarhi and more) wait on a licence behind a request form.
- Our own: people read given sentences into a page. This is the only route for a language with almost nothing, such as Braj.
- Users' speech is never taken. A user may choose to give a clip and its corrected text.

**How a language is checked:**
- A test set from outside the training sources (FLEURS, the Vaani benchmark, Kathbath's test part). A slice of the training source flatters the model.
- A named reader, using the checking page (S1.12). Places to ask: LibreOffice's Indian-language teams, Common Voice and Wikimedia language groups, students from other states.
- Checks that need no reader: every output is well-formed aksharas; for read speech, the sentence that was read is known.

## Feasible?
Yes. The honest cost of "everything our own" is that the first app waits for our own trained model, and that model will hear less accurately than the large ones at first. Shruti's value has to come from what happens after hearing. How we get that model is being debated in decision 0014.

## Status
Nothing built yet. The shared core it stands on has started in the `lipi` repository.
