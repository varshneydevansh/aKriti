# Decisions: index

**Kind:** reference. **Status:** active. **Checked:** 2026-11-17.

Eleven records, 0004 to 0014. **Devansh accepted 0006 (Rust) on 2026-11-16. The others are still proposed.** Confidence is this index's view, not the record's.
**Two series share numbers.** `lipi` holds 0001 to 0004 (repository shape, naming, licence, borrowed weights). Inside these records "0004" already means both Panch and the weights rule (0010, 0011, 0014). Keep the file names; always write `lipi-0004` or `arch-0004`, never a bare number. Changes to the constitution stay `lipi` records (Art. 1).
**Pages brought up to date on 2026-11-17:** `START-HERE.md`, the three project pages, `roadmap.md`, `build-plan.md`. The master spec keeps its history and carries notes at §6 and §7.2 and a new §14.

## Decided by Devansh

These are rulings, with their dates. They outrank the proposed records below where the two differ.

| Date | Ruling |
|---|---|
| 2026-11-11 | Everything we ship is our own implementation (constitution Art. 20) |
| 2026-11-16 | **Rust for all our code** (arch-0006 accepted) |
| 2026-11-16 | **The agreed exceptions to "our own":** open weights for aKriti's reader only; an audited cryptography library; the court's own web server as the network door; the Rust compiler, the operating system and the browser; public data such as Unicode tables and speech recordings; Python training tools that never ship; calling into LibreOffice. Shruti takes no outside weights |
| 2026-11-16 | **Vinti is a pre-processor for courts and never judges.** Courts and government are the main user. Companies get the same engine as a separate product. The design of record is [vinti-architecture.md](../projects/vinti-architecture.md) |
| 2026-11-16 | Vinti must be able to connect to what government runs (the case number, digital signatures and e-sign, the National Blockchain Framework) without depending on it |
| 2026-11-16 | **Vinti stays separate from DRISTI:** ideas only, no code, no dependency. In whole mode Vinti also covers what DRISTI gives the Kollam court |
| 2026-11-16 | Inside courts, dictation and read-back are features of Vinti, not shown under the name Shruti |
| 2026-11-16 | Motto for all three projects: **Account for every bit** |
| 2026-11-16 | **Accuracy before size.** Small models such as tiny-voca are proof that bit-level engineering is possible; they are not the target. Smaller, less accurate tiers are acceptable in LibreOffice, Collabora Office and FilterTube |
| 2026-11-22 | **Bolio is the product built on Shruti.** Shruti is the engine and the model family |
| 2026-11-22 | Agents should have their own expertise, taste and identity, like a roster of legends (an idea, see the roster rules in [brand-and-friends.md](../brand-and-friends.md) §3b) |
| 2026-11-22 | **DoKey is built before Vinti,** as Vinti in miniature: a flatmate app where every agreement and cost split is on a signed record. It is built and shipped, not tested by hand first. FilterTube is finished and is not touched |
| 2026-11-22 | The aim of the work is learning by building: Devansh must understand each system well enough to work at an AI lab. Coding may be done by any agent, one roadmap row at a time |
| 2026-11-23 | **Other Indian languages are worked on alongside Hindi, English and Hinglish,** not left for later |
| 2026-11-23 | **Every data set and every outside idea is cited, carefully.** The list is [credits.md](../credits.md) |

**What follows from these (Claude's reading, to be confirmed by measurement):**

- Each model has two tiers from one Rust runtime: accurate for Vinti and courts, small for light uses.
- arch-0014's 20-million-weight size is a starting point for Shruti's small tier, not a limit on the accurate tier.
- arch-0004's witness plan is replaced by the supervising court replaying and countersigning. The live judge draw waits for a partner and only audits.
- The second conflict below is narrowed: an audited cryptography library is accepted. Which library is still open.
- A ledger lists every shipped file with its size, memory use, speed and reason. The build fails if one grows past its budget. This is now Art. 29 of the constitution in `lipi` (`lipi-0005`, commit `e9eafdb`), with accuracy before size as Art. 27. The ledger and its check are not built yet.
- Training data for Shruti's first model: only sets where a person wrote the text and no model made the pairing. Sets matched by a model wait until our own model can match them again. Learning from another model's outputs is already barred by arch-0014.
- Dates and sums are done by a small fixed set of whole-number operations in Rust. A model never writes code that runs.
- The roster keeps its seven and seven. Characters show on Bolio, aKriti and LibreOffice. Inside courts there are no faces and no voices, only named checks.
- Vinti never labels a filing as written by AI.
- The screens stay as pages in the browser (arch-0009), after a native Rust app was studied.
- A learned score may advise aKriti. It never accepts or rejects.
- DoKey's record is Vinti's log, version 0, in `lipi` as the crate `bahi`. DoKey follows the same rule as the others: our own code in Rust.
- Two lanes: a build lane (L2, then DoKey) and a model lane (Shruti's training lessons and a small model, alongside). Shruti's first real use is speaking a DoKey profile; aKriti's is reading a rent agreement there. Vinti is parked until both exist (Devansh, 2026-11-22).
- aKriti's page record follows the shape studied in Mirage on 2026-11-23: regions with ids, and every value points to a region. Mirage's weights are not a candidate. The small tier's drafter may be our own line reader, if it measures well (A2.10).
- Aksharas stay Shruti's output unit; learned cutting (H-Net) is a later experiment on audio frames only. The runtime's rounding rules are part of the model format, and a self-test ships with it (S3.11, S3.12).
- Looping (Inkling) is tested, not ignored: the 2026-11-22 verdict was wrong for small hearing and reading models. It buys a smaller download at the same accuracy, not speed (S6.14, A2.11).
- From LiteParse and OCRia-nano-1 (read 2026-11-24): a PDF's text layer is checked against the pixels, never trusted; a layout model only names lines that already exist. Their weights and outputs are not used (A3.3, A3.10 to A3.13).
- DoKey, after the review of 2026-11-24: no face matching in version 1; the holder of an Aadhaar card is tied to it by the phone digits inside the signed QR (D6.8); a lost key is replaced with a flatmate's vouching (D2.8, D2.9); sign-in codes go by SMS. Lawyer items are listed on the DoKey page.
- aKriti does not write its own PDF reader: inside LibreOffice it uses LibreOffice's, and outside it version 1 takes page images.
- 2026-11-26 (Devansh): a finished rival's weights are never used in our tiers, even under an open licence. We trace where it came from and build our own. Patram 1.5 is a fine-tune of the Allen Institute's Molmo2 with Google's SigLIP 2.
- Every example we publish is marked as a real run or as an illustration (credits rule 7).
- Rented training compute, such as Hugging Face Jobs, falls under "Python training tools that never ship". Only open data goes there.

## The proposed records

| No. | Decision | Chosen | Changed from earlier plan? | Confidence |
|---|---|---|---|---|
| [0004](0004-panch-network.md) | Panch, the network | Each authority alone writes its own Bahi. v1 has no outside witness: a daily legal seal, receipts, and phones comparing checkpoints. Witnesses that re-run the rules (4 nodes, 3 must sign) come with a partner | **Yes.** Witnesses, the live draw, cross-court keys and the government-chain anchor leave v1; the draw only audits | Medium. Time to detect a fork is unmeasured |
| [0005](0005-daftar-store.md) | Daftar, the file store | One folder per case: an add-only entry list, one signed checkpoint, one write-once encrypted file per object, named by its hash | **Yes.** No pack laid out like the proof tree, no SQLite; copies at other courts wait | Medium. Key custody in v1 is unstated |
| [0006](0006-languages.md) | Languages | Rust for all our code, listening on the same machine only; the host's web server faces the network. C++ only in LibreOffice; Swift, Kotlin, JavaScript as thin shells | **Yes.** Go dropped; a node is no longer one file | Rust: high. Borrowed web server: low |
| [0007](0007-niyam-rules.md) | Niyam, the rules | A frozen Rust kernel refuses on form only. Signed per-court tables only flag. Deadlines never refuse. A WebAssembly copy of each release is the hashed archive | **Yes.** No WebAssembly run from Go; deadlines leave the refuse path | Split: high. Line budgets and archive: low |
| [0008](0008-identity-crypto.md) | Hash, signature, keys, bytes | SHA-256 over one binary layout; Ed25519 device keys bound in Bahi; DSCs sign PDFs (orders, filings, a daily page), not entries; a quantum-safe line on checkpoints if a library passes | **Partly.** Canonical JSON gone; little-endian; DSCs no longer sign entries | Layout: high. Library and law: low |
| [0009](0009-ui-stack.md) | Screens | Rust functions return HTML; at most 600 lines of our own script; the installed browser on laptops, a web-view shell on phones, WebAssembly on the verify page | **Yes.** Tauri and TypeScript withdrawn | Medium. Untested on Firefox 113 |
| [0010](0010-akriti-pipeline-workbench.md) | aKriti pipeline and workbench | Integer code cuts lines, and only that is hashed. Cheapest drafter first: text layer, font map, model later. v0 has no model. Cards show verdict and reason, no percentages | **Yes.** No model in v0; our own PDF, JPEG and fax readers added | Medium-low |
| [0011](0011-shruti-app-shell.md) | Shruti app shell | Unsettled words stay in Shruti's own strip; only committed text crosses, once, by a fixed route per system. Mac first | **Yes.** "System input method" dropped, except as a pipe on Android and Linux | Medium |
| [0012](0012-api-schema.md) | Interfaces | Binary records declared once in Rust are the contract; one HTTP/1.1 server per product; JSON is printed, never read | **Yes.** JSON Schema and JSON request bodies go | Medium. Stands on 0008 and 0009 |
| [0013](0013-deploy-ops.md) | Install, update, backup | One Rust file and a data folder; an officer swaps updates by hand against a DSC-signed note; no receipt before the entry is on two disks | **New.** The two-disk rule and the manual update were in no plan | Medium |
| [0014](0014-shruti-own-model.md) | Shruti's own hearing model | A 20-million-weight streaming model trained from nothing on about 2,250 labelled hours plus Devansh's speech; our own runtime, floats first, integers later | **Yes.** No borrowed model; first own use moves from weeks to month 3 at best | Low. Its kill check is a coin toss |

## Conflicts to resolve

- **The live draw has no checker for the public random number (0007, 0008, 0006, 0009).** 0007's kernel checks that number's signature; 0008 says it may only flag. The protocol model needs the check: without it a registry alone picks the number, and so the judge. 0008 yields. The only audited code for that signature is C, which 0006 and 0009 bar, so 0004 must say the live draw waits on this as well as on a partner.
- **A record is redefining "audited" (constraint 1; 0006, 0008, 0009).** No record names a Rust package with a public audit of its pinned version that hashes, checks Ed25519 and builds for the browser without C. 0008 widens the word to proofs, then to agreement on test vectors. That ruling is Devansh's, before the test. If the word stays strict, 0006 and 0009 yield: audited C enters through the one `unsafe` crate. libsodium is the row missing from 0008's table.
- **Three records plan for a laptop the fourth says courts do not have (0006, 0008, 0013 against 0009).** 0009 finds Ubuntu MATE 18.04 with Firefox 113. 0006 and 0013 plan for Windows 10; 0008 for Adobe Reader, which Linux lacks. Ubuntu 18.04 and 20.04 are past standard support and install no web server, so 0006's "stock server its maker patches" is absent. 0006 also borrows only the server end: a Linux desk has no system https client (its own test shells out to `curl`), so desk-to-node traffic is in clear, which 0013 leaves open. 0006's door half yields and moves to Panch stage two; v1 states its LAN rule in one line.
- **What is hashed, and the exceptions to "no clock, no randomness", are scattered (0005, 0007, 0008, 0014).** 0005 and 0008 each say the other holds a 128-byte entry. Bahi's leaf (over 200 bytes) and Daftar's case entry are two layouts, and the second is written nowhere: 0005 yields, 0008 owns every layout. 0008 puts the checkpoint text reader inside the kernel; 0007 says the kernel reads no text: 0008 yields, the reader sits in Bahi. Random salts and cipher numbers feed stored hashes (0005), and witness clocks feed the draw (0004): 0008 lists both as stated exceptions. 0014 trains for 8 bits; the shared arithmetic rule (master spec §5.5) needs 7-bit activations: 0014 yields.
- **A backup nobody can open (0005, 0013).** 0013 copies Bahi and Daftar to a second disk and never copies "the key". 0005 puts off the key split. Neither says who holds the key that opens case files in v1. 0005 yields: name the holder, and add key wrapping to 0008's table.
- **Constraints 4 and 7 have no record.** The budgets here add up to over 30,000 lines of our own before the engines' own logic, and the eleven first steps to about ten weeks; nobody summed them against one person. Vinti is private, yet anyone must be able to re-check a receipt: only the kernel (0007) is placed in public `lipi`; the layouts, the proof check and the verify page are not. These Vinti records also sit, uncommitted, in the public aKriti tree. Devansh rules on both.

## Measure first

- **Name and buy the two reference machines (Art. 23).** Every first step runs on the M4 or a virtual machine. On the real laptop list what is installed (browser, LibreOffice, web server, `curl`), then run 0009's test page there. Settles 0009 and the laptop conflict.
- **Cryptography table (0008's test, hashing and Ed25519 checking first).** Rows: libcrux, ed25519-dalek with `sha2`, libsodium. Columns: audit of the pinned version; builds for browser, 32-bit phone and Windows; needs C; same answers bit for bit. Add rows for the object cipher, key wrapping and the random number's signature. Settles 0008, 0006's fallback and the live draw.
- **Shruti: two numbers before three months of training (0014).** The week-1 three-run test as written. And in one day, time a 20-million-weight model with random weights through plain integer Rust on the phone: slower than real time means the size is wrong whatever it hears. A model that waits half a second cannot show the first word in 400 ms (architecture §9); restate that limit.
- **aKriti: 30 real pages (0010).** Share of e-filed PDFs with a usable text layer (under 5 of 10: v0 needs a model). Share of lines the 200-line cutter gets right (under 90%: the model finds lines). Lines of a PDF reader that opens all ten, against the 2,500 estimate.
- **One sealed page on the court laptop (0008, 0013).** Sign with a DSC token; open it in that laptop's LibreOffice with no network; does it show valid up to CCA's root? Get one lawyer's written view that a daily page is enough.
- **One disk experiment for 0005 and 0013 together.** The simulated disk, plus a real cheap USB stick with the plug pulled. Acknowledged filings lost must be 0; the writer stays under 500 lines with the two-disk rule; time the restore, with the key from the backup conflict.

Later, as written: 0004's simulator, 0007's 40 judgments (before week 9), 0011's 20 programs, 0012's three carriers.
