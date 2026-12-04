# Vinti

**One page. Updated 2026-12-01.** **Status: Parked** (behind DOKEY, aKriti, and Shruti; private/proprietary repo). The full design: [vinti-architecture.md](vinti-architecture.md). Where the master spec §6 differs, the design page wins. Characters: [brand and friends](../brand-and-friends.md).

## What it is
Vinti pre-processes cases for courts, the way a compiler pre-processes a program. It reads each case once, works out how much work is left and what the case is waiting for, and proposes lanes and lists. The court decides. Vinti never judges a case and never scores a person.

## Who it is for
- **Courts and government.** This is the main product. Only courts join the court network.
- **Companies.** The same engine, sold separately and hosted on the company's own machines. This is how the project earns money.

## How it works

| Step | What happens |
|---|---|
| 1. Fetch | Read-only connectors pull papers and case details from the court's own systems via an async, idempotent outbox keyed by CNR; raw signed responses are logged as immutable inputs for deterministic replay |
| 2. Read & Verify | Upstream, `aKriti-Courts` extracts layout, stamps, tables, and complexity factors with pixel masks; at the final notary-field step, a clerk's typed entry is checked against aKriti's read and aKriti can only flag `"these differ"` (never auto-overwrite a court record) |
| 3. Case sheet | One small typed record per case. Every field says where it came from and how it is known |
| 4. Four passes | Work left in judge-minutes; ready or not; groups; defects |
| 5. Plan | Every case keeps a firm date. A diary books the judge's sitting minutes and proposes the list five working days ahead |
| 6. Court decides | Only a signed entry changes a date, a list, a group or a judge |
| 7. Events | Hearing outcomes are taken read-only from the court's system. Only that case is recomputed |
| 8. Feedback | Actual time corrects one shared table by case type and stage. Never per judge |

## The record under it
- **One node per court:** one Rust program and one data folder on two disks. It works with no network.
- **An add-only signed log** (Bahi) and write-once files named by their hash (Daftar). Everything else is recomputed.
- **Countersigned upward.** The supervising court replays a lower court's entries and countersigns. Counts and pending work add up the hierarchy to a national root.
- **Need to know.** A case is shared only with those entitled to it. A court that holds a copy never holds the key.
- **A receipt** that a party can verify with no network.

## Two ways a court can use it

| Mode | For | Built |
|---|---|---|
| **Beside** | A court that keeps the national case system. Vinti only reads from it | First |
| **Whole** | A new court, an arbitration body or a company with no case system. Vinti is the case system | Second |

Vinti stays separate from DRISTI, the open-source system in Kerala's Kollam court. It takes ideas only, and no code. In whole mode Vinti also covers what DRISTI gives that court, and adds the ready check, the day plan and a trail an outsider can check.

## How it fits what government runs

| Government has | Vinti |
|---|---|
| The case number (CNR) | It is the key for every read-only eCourts sync (`GET /v1/vinti/ecourts/{cnr}/sync`), queued asynchronously with raw signed responses logged for replay |
| Digital signature certificates and e-sign | People sign orders and filings with them |
| The National Blockchain Framework (**Vishvasya**) | Vinti acts as the private, need-to-know Corda-like court-notary layer (keeping sealed divorce/family files inside courts) and anchors one daily Merkle root per court into Vishvasya via an idempotent async outbox (`POST /v1/vinti/nbf/anchor`) |
| The courts' own software | Vinti only reads. It writes nothing into legacy court databases |
| Government data centres | One program and one folder runs on a court's own machine or NIC data centres, exposing malleable APIs so courts can use their own UI |

Inside courts, dictation and read-back are features of Vinti (pure Lane 2A ASR only for evidentiary records; zero emotion reading or paralinguistic tagging). They are not shown under the name Shruti, because two government court products already use that name.

## What we write ourselves
Everything, in Rust (decision arch-0006): the engine, the log, the file store, the rules, the network and the screens. Cryptography comes from an audited library. The court's own web server is the door to the network.

## Its own time
Deadlines are integer arithmetic on dates, using a signed calendar of each court's holidays and vacations. The same sum gives the same answer in ten years.

## Stages

| Stage | You end with |
|---|---|
| Measure, with no code | three counts from real courtrooms and files that decide what gets built |
| Engine | the case sheet, the four passes and the plan on one laptop |
| Record | the log, the file store and receipts |
| Network | two courts and a supervising court on laptops, with countersigned roots |
| Screens | one program, six views |
| Pilot | one district with its High Court's computer committee, in Beside mode |
| Later | Whole mode; the company product |

Every commit is in the [roadmap](../roadmap.md), V0 to V9.

## What may be new
A strict review found no new mechanism. Each part exists somewhere. What may be new is where the parts are placed:
- the court that supervises in law replays and countersigns, with counts adding up the tree;
- a filing receipt that verifies with no network;
- an estimate of work built from the filed papers, with every factor linked to its page.

Do not claim in public that nothing like this exists, or any time saving, until one is measured.

## Feasible?
The engine on one laptop: yes. The network needs a court as a partner. Kerala's High Court took about 18 months to say yes to DRISTI, with a funded partner and a judge on its computer committee.

## Classical Math Delta (Updated 2026-12-01)
- **Smith's Rule + Deficit Round-Robin Docket Scheduling:** Combines Weighted Shortest Processing Time (using exact cross-multiplied integer comparisons `w1 * t2 > w2 * t1`—zero floats—to clear 5–8 min traffic/summary cases quickly) with Deficit Round-Robin (mathematically guaranteeing zero starvation for complex divorce/civil cases and boosting priority when "dates after dates" adjournment drag climbs). Fully deterministic, integer-only, and auditable.

## Status
Parked until DOKEY, aKriti, and Shruti exist. Three designs run as models in `LOCAL_DOCS/claude-finalization-2026-11-01/sim/`. Nothing measured in a real court. No product code yet. Private/proprietary repository.
