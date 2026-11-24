# 0008: Identity, signatures, hashes and encodings

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/identity-crypto/

## The question
Which hash, signature scheme, key custody and byte encoding should records use, so that they stand under Indian law and stay checkable for decades? The answer must give the same verdict on every CPU and be small enough for one person.

## The options
Judged again on all three briefs. Terms used below:
- **Ed25519**, **P-256**: two standard signature schemes with 64-byte signatures. **ML-DSA-44** (2,420 B) and **SLH-DSA**: standard schemes built to survive quantum computers.
- **DSC**: the signing token licensed by India's Controller of Certifying Authorities (CCA). **eSign**: Aadhaar-based online signing.
- **Checkpoint**: the signed size and root hash of Bahi. **Receipt**: a record plus the proof that a checkpoint covers it. **`verify`**: the check in Niyam's kernel that every node runs.
- **Canonical JSON**, **CBOR**: a text and a binary encoding that each need rules to give one byte form. **C2SP**: the published standards for add-only logs and co-signatures.
- **Audited** (proposed meaning; Devansh rules): the pinned version has a public third-party report, a machine-checked proof or a FIPS certificate; it builds without C for the browser, a 32-bit phone and Windows; and all three give the same answers on the public test vectors.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Ed25519, own keys, canonical JSON** (advocate 1) | signing uses no randomness; a record reads as text; 64 B signature | our JSON codec disagreed with its standard in 5 red-team cases; text rules put Unicode tables on the verdict path; 497 B a record against 250 | 7–9 weeks (cross-examiner; the brief said 6–8) |
| **B. DSC and eSign for people, hardware P-256 node keys** (advocate 2) | the only schemes CCA licenses; phone hardware guards P-256; fixed binary bytes | no CCA certificate sits on a phone or node key, so no legal gain; hardware signing is random, so a retry makes new bytes; eSign needs a registered company, a yearly audit and a network | 10–14 weeks plus a registered organisation (cross-examiner) |
| **C. Ed25519 on statements, ML-DSA-44 added on every checkpoint, on CBOR** (advocate 3) | an offline receipt survives quantum computers; the bytes land on checkpoints, not records; C2SP recommends it | CBOR is a third encoding; no Rust ML-DSA claims an audit; nodes checking two signatures and phones one gives two verdicts | 5–7 weeks plus an audit (cross-examiner; the brief said 2) |
| **D. Hash-based checkpoint signatures, SLH-DSA** (cross-examination) | quantum-safe on SHA-256 alone; one primitive to trust | 7,856 B each; outside C2SP; not in libcrux, the one proved Rust library found | never costed |
| **E. Protocol v0, amended** (chosen) | one fixed layout, nothing to canonicalise; no certificate code of ours; the quantum-safe line is settled before any receipt exists | node signatures have no legal status alone; software keys on cheap devices; a record needs our decoder | 1 week now; about 4 at Bahi (my estimate) |

## Decision
**E.** Records are SHA-256 hashes over one fixed binary layout, signed with Ed25519 by keys each device makes and Bahi binds; legal signatures stay on PDFs that existing software signs and checks; checkpoints carry one ML-DSA-44 line from Bahi's first release if a library passes the test below.

- **Hash and encoding.** A fixed layout has one byte form by construction. Our canonical JSON disagreed with RFC 8785 in five red-team cases (`evidence/redteam-2026-11-05.md` §3.2), and advocate 1's "Go 1.27 ships an encoder" was wrong (cross-examination). Advocate 3 gives up CBOR if the fixed layout passes the same vectors in half the lines; the layout needs no general codec at all. Integers are little-endian, as the glossary says; protocol v0's "big-endian" line is corrected.
- **Signature and keys.** Ed25519 gives the same 64 bytes when a device retries after a crash; hardware P-256 gives new bytes, so one statement gets two leaf hashes. P-256 earns nothing in law without a CCA certificate on the key, and none sits on a phone or node key (cross-examination). Checking follows RFC 8032 strictly and refuses weak keys. Each device makes its own key and never exports it; the authority's offline root key binds it by a Bahi entry; a key is valid by log position, never by date.
- **Law.** Section 63(4) of the Bharatiya Sakshya Adhiniyam 2023 asks for a hash certificate, with an expert's signature, for every electronic record, whatever signed it. So people sign documents, not entries. An order, a filing, and one daily page stating the checkpoint and that day's key bindings are PDFs, signed with the DSC the officer already holds and checked in Adobe Reader or LibreOffice. We write no certificate code and no token driver. Bahi logs each PDF's hash; `verify` never opens one.
- **Decades.** Every signature covers a 32-byte hash, and an `alg` byte names the scheme, so a scheme is added without changing a record. Advocate 3 is right that re-sealing later protects the log and not a receipt already in a litigant's hands. No signed receipt exists before Bahi (after week 34), so the line falls there: statements stay Ed25519 at 64 B; checkpoints gain the ML-DSA-44 line at Bahi's first release if its checker passes. All three briefs took audited code from Go, which 0006 drops, and no Rust package claims an audit. The test tries libcrux first: SHA-2, Ed25519 and ML-DSA in Rust, built around machine-checked proofs, every version below 0.1 (its README, read today).

## What we give up
- **A legal presumption for node signatures.** Courts presume only CCA-licensed signatures genuine (section 86 of the same Act). A Vinti record stands in court on the section 63(4) certificate and the daily signed page. No lawyer has yet confirmed that a daily page is enough.
- **Hardware key storage on cheap devices.** Android's strongest key store and DSC tokens hold P-256 and RSA, not Ed25519. Device keys are software keys. Theft is caught by revocation and numbered statements; it is not prevented.
- **Readable text, and a paper slip that lasts alone.** Reading a record needs our decoder. The 294-byte slip cannot hold a 2,420-byte signature, so once Ed25519 falls a slip is trusted only through a fresh proof from a copy of the log. If no ML-DSA checker passes, the same is true of every receipt issued until one does.

## What would change this decision
- **The library test fails.** No package that meets "audited" builds on all three targets, or two targets disagree on one vector. Then constraint 1 or 0006 bends, and Devansh rules which. The smaller bend: accept agreement on vectors for code that holds no secret (hashing and checking), and keep the full meaning for signing.
- **The law asks for more.** A practising lawyer or a pilot registry says in writing that a daily signed page is not enough, or neither reader shows the page as valid against CCA's root. Then people sign a page per legal step, or we write the certificate check (limit 800 lines). A partner holding a CCA organisational signing certificate moves that authority's node keys to P-256 as `alg` 3.
- **The quantum-safe line costs too much.** Checking a 12 KB receipt takes over 400 ms on the reference phone, or a pilot shows parties never keep receipts offline. Then the line goes on the daily checkpoint only.

## First step
One experiment, five days, on the M4, with its card committed before the run (constitution §5). Build libcrux, ed25519-dalek with RustCrypto `sha2`, and aws-lc-rs for the browser, a 32-bit Android phone and Windows. For each, record: builds, needs C, and which report, proof or certificate covers the pinned version. Run NIST's SHA-256 vectors, Wycheproof, the 12 hostile Ed25519 signatures and 10^7 mutated signatures on every target, and compare answers bit for bit. Time checking a 5 KB and a 12 KB receipt on a cheap phone. Last, sign one page with a DSC token and open it in Adobe Reader and LibreOffice. The result is the table that roadmap L2.3 cites.

## Touches
- **Constitution Art. 20, 21 and glossary** (a record in `lipi`, Art. 1): the meaning of "audited" is written down. SHA-256 stays; a new hash is a new format version, never a field. RFC 8785 leaves the borrowed list.
- **0006 Languages (depends on it):** one checker on every node, phone and browser is why Ed25519's edge cases cannot split a verdict. Disagreement: the `unsafe` token crate 0006 expects is not needed. Transport: every fetched byte is checked against a signed checkpoint, so v1 ships no TLS library; phones use the operating system's https. A node-to-node TLS package is chosen by the same test when Panch stage two needs it.
- **0007 Niyam (depends on it):** `verify` accepts `alg` 1 only, opens no certificate and reads no local clock. Disagreement: the kernel must not check the public random number's own signature (BLS, a third scheme). The round value and its signature are logged bytes; comparing them with the public beacon raises a flag. Tables and calendars use the fixed layout.
- **0004 Panch (depends on it):** v1 has no witness, so the daily signed page is the only outside check. Checkpoints stay C2SP text notes, the one text format on the hashed path, read by one strict parser counted in the kernel's 1,000 lines. A co-signature's `time` is a signed integer compared as data: the stated exception to "no clock".
- **Bahi:** key binding, revocation and the daily page's hash are entries. An entry is over 200 B by protocol v0 §1.5; "128 bytes" in vinti-architecture §7 is wrong. The 294-byte slip is unchanged.
- **Daftar:** keeps signed PDFs whole, in a place that belongs to no case, and never public: a DSC carries the unsalted SHA-256 of its holder's PAN (CCA guidelines v4.1).
- **Roadmap and pages:** L2.1–L2.2 become the fixed layout (limit 200 lines, 20 vectors, one record worked by hand). L2.3 and V4.3 pin what the test picks. The L2.7 receipt is fixed-layout bytes; JSON is a view and is never hashed. `vinti.md` changes "DSCs sign entries" to "sign documents".
