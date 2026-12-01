# DoKey

**One page. Written 2026-11-22.** Working name: "do key", two keys to one home. Every commit is in the [roadmap](../roadmap.md), D0 to D8.

## What it is
A flatmate app for India: find someone who lives the way you do, agree the deal in writing, and split the costs while you live together. Matching works like Hinge: a few people a day, and you reply to one of their answers. There is no swiping, no broker and no advert.

## Why it comes before Vinti
Devansh's decision, 2026-11-22: DoKey is Vinti in miniature, built first so that Vinti's hard parts are already working with real users.

| In Vinti | In DoKey |
|---|---|
| A case between parties | A deal between flatmates |
| The case sheet: typed fields, each with its source | The profile sheet: typed fields, each with how it was given |
| The ready pass: is a hearing useful? | Dealbreakers: could these two live together at all? |
| Only a signed entry changes a date or a list | Only an entry signed by everyone affected changes the deal or a split |
| Bahi, the add-only log | The same code, version 0 |
| A receipt that verifies with no network | The same receipt, for a deal or a payment |
| Many courts and a network (Panch) | One server. No network yet |

What DoKey does not rehearse: courts, the network between nodes, and reading papers.

## How it works

1. **Profile.** You answer questions about budget, area, sleep, cleaning, food, guests, smoking and pets. Some answers are dealbreakers.
2. **Match.** Dealbreakers remove people, both ways. The rest are scored with whole numbers and stated weights. You get a few matches a day.
3. **Talk.** You like or comment on one answer. If both do, a chat opens. A quiet chat fades after 14 days.
4. **Agree.** One person proposes the deal: rent share, deposit, notice, house rules. It is live only when the other signs the same words.
5. **Live.** Each expense names who paid and who shares it. Balances come from the record. A correction is a new version that the people affected approve.
6. **Leave.** Notice is an entry with its date. The record shows who agreed to what, and when.

## What is ours, and what is borrowed
- **Visibility:** Private / proprietary repository (`dokey`), sharing the public open-source `lipi` (`bahi`) receipt core.
- **Ours, in Rust:** the record (`bahi`), the matching, the splits, and the API server.
- **Borrowed, as agreed for all projects:** an audited cryptography library, reverse proxy / TLS terminator in front, and thin client shell (Kotlin/Swift + `UniFFI` or PWA + Rust-to-WASM for offline verification).
- **Two outside services in version 1:** sending the sign-in code, and push notifications. No Firebase kit and no rented file store.
- **Offline Aadhaar QR lifecycle:** UIDAI RSA-2048 QR parsing and rotating X.509 cert bundles live inside `dokey` (outside `lipi`'s 1,000-line integer verifier kernel), and each signed DOKEY record pins the UIDAI cert SHA-256 hash so historical verifications pass deterministic replay.

## Where Shruti and aKriti come in
DOKEY v1 ships **text/tap-first** (never blocked on Shruti or aKriti). Both plug in behind `ShrutiTranscript` and `aKritiDoc` in v1.1:

| | Version 1 (Ships First) | Version 1.1+ |
|---|---|---|
| Speaking your profile | Text/tap + OS keyboard voice typing | Shruti hears Hinglish and fills each field for you to confirm (D8.1) |
| Proving who you are & reading leases | SMS sign-in code + offline Aadhaar QR check (cert hash pinned in receipt) | aKriti reads rent agreements, bills, and apartment photos (D8.2) |

Filling about 15 fixed fields from speech needs no large language model. Patterns and our own number and time readers are enough.

## Rules it keeps
- **Facts, not ratings.** "Paid on time 11 of 12 months" comes from entries both sides signed. No stars.
- **Reports never show on a profile.** They go to a queue.
- **Phone numbers are never shown.**
- **Keep the answer, never the document.** "Card checked, phone matches" is kept. The gender is kept only for women-only matching. One keyed hash stops one person holding two accounts.
- **No face matching in version 1.** It would need a borrowed model, and the law treats a face as biometric data. The official face check through the Aadhaar app comes later (D8.8).
- **It is a "flatmate agreement".** It does not replace the lease with the landlord.
- **A lost key does not lose the person.** A new key is enrolled after signing in again; a flatmate vouches before it can change a live deal (D2.8, D2.9).
- **Delete means hidden at once,** then erased after the period the law requires.

## Honest limits
- About 60 commits before a pilot (recounted 2026-11-24, after the trust rows were split). With an explain-back on each, that is six to ten weeks, not four.
- A matching app is empty until both sides in one area have joined. Launch in one area.
- Someone must answer reports. At first that is Devansh.
- Rivals exist: Bunkd, FlatX and Flatmate.in. None was found with a signed record of the deal.
- To check with a lawyer: reviews of people, the data-protection rules, and Aadhaar's terms: whether scanning the printed QR needs registration with UIDAI, and whether the keyed hash may outlive a deleted account.
- The phone check is weaker when a family shares one registered number, and the newer QR carries only four digits of it.
- On iPhone, storage and notifications work properly only once the app is on the Home Screen.
- SMS codes need the sender registered on the telecom registry first: about ₹5,900 and a week. A sole owner can register with a PAN; it does not need the company.
- The company must be registered, and the privacy notice, terms and grievance officer in place, before the pilot (D7.4).

## Classical Math Delta (Updated 2026-12-01)
- **Sinkhorn–Knopp Optimal Transport for Two-Sided Matching:** Apply capacity-constrained matrix scaling (~20 lines of Rust) over the daily compatibility matrix so popular rooms do not get flooded with 200 unread enquiries while compatible seekers sit unseen. Runs *outside* `lipi`'s hashed determinism zone; only the resulting discrete integer match IDs enter the signed log.

## Status
Updated 2026-12-01. Nothing built yet. The first rows it needs are L2.1 to L2.9 and L3.3 in `lipi`. Private/proprietary repository.
