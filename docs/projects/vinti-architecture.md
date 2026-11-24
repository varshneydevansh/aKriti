# Vinti: the design

**Updated 2026-11-17. Status: the design of record for Vinti. No product code yet.** Motto: account for every bit.
This page replaces the earlier versions and the witness plan in decision arch-0004. Where older pages differ, this one wins.
The engine sections were designed and cross-examined by agents on 2026-11-16; the full design is `engine-design.md` in the research folder. Nothing on this page has been measured in a real court.

## What Vinti is

> **Vinti pre-processes cases for courts, the way a compiler pre-processes a program. It never judges.**

- It fetches a court's cases, reads the papers once, works out how much work each case is and what it is waiting for, and arranges cases into lanes and proposed lists.
- The court decides. Every proposal can be edited, and every edit is recorded with its reason.
- Courts and government are the main user. Companies get a separate deployment of the same engine on their own network.

## The pipeline

| Step | What it does | What comes out |
|---|---|---|
| 1. Fetch | Read-only connectors to the court's own systems, keyed by the courts' case number (CNR) | Papers and case details |
| 2. Read | About 55% of what Vinti needs is already in the court's case system. For the rest, a person types the value and aKriti reads the same field from the page. aKriti can only say "these differ" | Checked values |
| 3. Case sheet | One small typed record per case: 26 common fields plus up to 9 per case class. Every field says where it came from and how it is known | The case sheet |
| 4. Passes | Four exact functions run over the case sheet (below) | Work left, ready or not, groups, defects |
| 5. Plan | Every case keeps a firm date. A diary books the judge's sitting minutes, and proposes the list five working days ahead | A proposal |
| 6. Court decides | The judge keeps or strikes off each matter and signs. Only a signed entry changes a date, a list, a group or a judge | A signed plan |
| 7. Events | Hearing outcomes are taken read-only from the court's system: 35 kinds of event across 9 stages. Staff do not enter anything twice. Only that case is recomputed | An updated case sheet |
| 8. Feedback | Actual time against the estimate adjusts one shared table by case type and stage. Never per judge | A better table |

After step 3 nobody has to read the file again to plan the case. That is the time Vinti saves.

## The four passes

Each pass is an integer function over the case sheet. Any node can replay it and get the same answer.

| Pass | Question | How |
|---|---|---|
| **Work left** | How many judge-minutes does this case still need? | One table of about 280 rows by case type and stage. Each row holds the minutes of the next listing, the share of listings that are useful, and the listings still expected. The official type, stage and complexity figure is printed beside it, but it rises as a case nears judgment while the work left falls |
| **Ready** | Would a hearing on this date be useful? | "Not ready" is raised only when one of four papers is missing: the return of service, a pleading, a report or record, or a stay order. Sixteen other reasons are recorded as labels only |
| **Groups** | Which cases belong together? | A group is a signed entry that a judge makes and can undo. Version 1 keeps the group, its lead case and its followers. It does not match cases by machine |
| **Defects** | Is the filing well formed? | The court's own checklist and the limitation dates. It only flags. A clerk decides what goes into a defect notice |

Factors read from the papers (witnesses listed, documents, value) are switched off in the work table until one court's own data shows they beat case type, court and stage alone.

## What the cross-examiners cut

| Cut | Why |
|---|---|
| Copies of aKriti debating each other | In published tests, independent readings with a vote scored 88.2 against 83.0 for debate. Debate also hides disagreement |
| A small model turning documents into filled fields | One open 384-million model, by its maker's own test, got every field right on 1 document in 50, and guessed a missing detail 15 times in 20 |
| aKriti filling fields by itself | Modelled at 8.2 wrong fields per 100 cases, against 4.2 when a person types and aKriti only checks |
| A pool of ready cases with no dates | Summons must name a date. In the model, 3,192 cases got stuck |
| "45% more hearing time" | It assumed courts run out of time. Fitted to observed court days, the gain is 1% to 8% |
| Matching cases by names | Too many false matches at district scale: about half of name matches were wrong at 5 lakh parties |
| Staff entering each event by key or by dictation | It adds 14% to 20% to a clerk's work beside the court's own system |
| Rules that punish a party for not being ready | That is deciding, not pre-processing |

## Compiler ideas used

| Compiler idea | In Vinti |
|---|---|
| Parse once into one internal form | The papers are read once into the case sheet |
| Passes over that form | Defects, work estimate, blockers, links |
| Recompile only what changed | A hearing event recomputes one case |
| Merge repeated work | A confirmed group shares one hearing slot and one estimate |
| Tune from measured runs | Actual time corrects the estimate tables |
| Warnings that the programmer may overrule | Flags and proposals that the court may overrule |
| A dry run | Plan before sign: the screen lists every case a change would move |

## The record under it

Every step above writes to a record that cannot be changed quietly.

- **One node per court.** One Rust program and one data folder on two disks. It writes only its own add-only log and works with no network.
- **Two kinds of stored thing.** The log, and write-once files named by their hash. Everything else (indexes, counts, previews, search) is recomputed and can be thrown away.
- **Countersigned upward.** The supervising court replays a lower court's entries and countersigns its root whenever the link is up. The root carries counts and pending work in judge-hours. High Courts can sign a national root together.
- **One tree function** runs from a chunk of a file, to the case, to the court, to the district, to the national root. A page proves itself in about 46 hashes, roughly 1.5 KB.
- **Messages are entries.** A message to another court is an ordinary entry with an address. The log is the outbox, so there is no separate mail system.
- **Works when cut off.** A link is connected, weak or dark. Each night a node fetches the files that tomorrow's signed cause list names, so they open from its own disk. On reconnect it sends what it owes.
- **Copies and keys are kept apart.** A court that holds a copy of another court's files never holds a key that opens them. The spare key sits at a court that holds none of the files, and opening it needs that court's co-signature.
- **Heavy reading** runs on a separate district machine with its own key. It is granted pages job by job, and each grant is logged. Sealed and in-camera matters never leave their court.
- **How it is known.** Every entry says whether its fact is sealed, recomputed, seen or told. No screen shows a fact as stronger than its weakest input.
- **Case identity** is the hash of the first entry. The CNR is a signed alias, because it changes on appeal and transfer.
- **Receipt.** A party gets a hash report: the plain SHA-256 of the exact file, plus a proof file. It is not a certificate under section 63 of the evidence law.
- **Calling a record.** A higher court opens a lower court's file only by a judge's signed entry that states the legal ground. The key is released against that entry, and the release is logged at both ends.
- **Need to know.** A case is shared only with those entitled to it. The court is the only writer of its own cases. A transfer needs no outside notary: the order that makes it lawful is already a signed entry under a countersigned root.

Size of the first build, by the judge's estimate: about 4,200 lines of product code and 900 of tests. Estimates on this project have run 1.5 to 2 times low.

Three things must be fixed before the first real file is stored, because names cannot change later: the rule for naming a file, the entry layout with the author's signature inside it, and one key per file.

Parts: **Bahi** is the log. **Daftar** is the file store, one folder per case. **Niyam** is the rules and their signed tables. **Panch** is the network.

## Where the reading runs

The heavy reading can run on any machine that is entitled to see the page. Acceptance always happens at the court that owns the case, through the small exact check and a person. So more compute gives more readers, and the rule stays the same.

| Place | What runs there | Notes |
|---|---|---|
| The court's own machine | The exact check, the passes, the log | Always local. Works with no network |
| A district machine with a graphics card | The heavy reading model, for the courts of that district | Its own key. It is granted pages job by job. A design figure, not measured: about 30,000 pages a day for a district |
| A State or national government data centre | Several independent readers at once; bulk reading of the scanned backlog | Optional. Only where a court grants the pages |
| A company's own server | The same, inside the company's network | Nothing leaves the company |

- **Vinti uses the accurate tier** of aKriti and of speech. Accuracy comes before size (Devansh, 2026-11-16). The small tier is for LibreOffice, Collabora Office, FilterTube and phones.
- **Several readers** do not see each other's answers. A value is accepted only when they agree and the ink supports it.
- **Thinking harder** is used only on what is disputed: a disputed field is re-read by a heavier reader, and if it is still disputed it goes to a person.
- **Sealed and in-camera matters** never leave their court.

## Who sees what

One program serves every screen. The screen depends on the keys a person holds.

| Who | Sees | Can do |
|---|---|---|
| Party or advocate | Their own cases: timeline, documents, next date, receipts | Pre-check and file; verify any receipt |
| Registry clerk | Their court's filing queue with flags | Scrutinise; issue one defect notice |
| Judge | Their own list, each case sheet, and the papers with evidence on hover | Edit the list; dictate and sign an order |
| Head of a court | Lanes, work in judge-hours, proposed lists and pools | Approve or change the plan, with a reason |
| Supervising court | Verified counts and work for every court below; any file it calls for | Call for a record; move judges or cases |
| Anyone | The public verify page and published counts | Check a receipt |

Counts and estimates are per court and case type. Vinti does not rank or score judges.

## Fit with what the government runs

| The government asks for | Vinti's answer |
|---|---|
| A permissioned network of known members | A signed member list. Only courts join the court network |
| Identity through its own digital signatures | People sign with their government-issued certificate or e-sign |
| Records that cannot be quietly changed | Add-only signed logs with countersigned daily roots |
| A way for a citizen to verify | A receipt and a public verify page |
| Open interfaces to its systems | Read-only connectors keyed by CNR; nothing is written into the courts' software |
| Hosting on government machines | One program and one folder, on a court's machine or in a government data centre |
| Open standards, with UPI as the named model | Published record formats and a public checker |
| Land records with a unique parcel number (ULPIN, on 40.58 crore parcels) | A later read-only connector that can only say "the deed and the record differ". Only with a court's official access. A match shows which parcel a paper names, never who owns it |
| The National Blockchain Framework as a shared base | Vinti can publish one small daily hash there as an outside witness, once a court sponsors it |

The national framework today is run by one body in three government data centres, and only government bodies may write to it. Vinti stays independent of it and connects to it.

## One engine, two products

| | Vinti for courts | Vinti for companies |
|---|---|---|
| Role | The main product | A separate product that earns money |
| Network | Courts only | The company's own network, hosted on its own machines |
| A matter is | A case between parties, before a court | A matter between two parties, with no court |
| Who countersigns | The supervising court | The other party, or a body both choose |
| Engine | Same node, same record format, same checker | Same |

## To measure first

Four measurements need no code and decide what gets built.

1. **Why matters are not heard.** Sit in three courtrooms for five days each and tick, for every matter called, whether it was heard and why not. In one published count of Bangalore courts, 1,470 matters were called and 177 were heard. Build the ready pass only if the reason was already on record five working days earlier for at least 15% of matters called.
2. **Whether events can be derived.** Replay 100 public case histories by hand. Pass if 70% of rows map to one of the 35 events.
3. **Whether reading saves time.** Fill the case sheet by hand for 30 files with a stopwatch. If the median is 90 seconds or less, no reader is built for the sheet.
4. **How many cases are about land.** Count them in the pilot court's own civil list. The well-known "66%" is a 2016 survey of litigants; counts from court records are nearer 17% to 29%.

Two more for the network:

- How big a real scanned court page and its preview are. Every first-page timing depends on it.
- What share of files a judge opens were named on the cause list the night before. Below 80%, fetching ahead is dropped.

## What is known and what may be new

A judge agent scored four rival network designs and ruled strictly: **no mechanism in this design is new.** Each part exists somewhere. What may be new is where the parts are placed.

- **Known:** complexity weights with random allocation already run in Croatia and Moldova. An Indian committee proposed the type, stage and complexity form in 2024. Hash trees, trees that carry sums, countersigned logs and fetching files ahead of need are established. US patent 12,393,564 describes a ledger hierarchy shaped like a court system.
- **Court speech already exists:** Adalat AI, an Indian non-profit with 19 people, released open Hindi dictation models for courts in September 2026 (Koyal, about 0.5 GB). Vinti's dictation must be measured against it.
- **Already running in courts:** Kerala's 24x7 ON Court in Kollam runs on DRISTI, an open-source case system. Its date finder offers the first days that are not holidays or leave and still have free minutes; it does not look at stage or readiness. Machine defect checks with an officer deciding run in the Karnataka and Gujarat High Courts. China's courts have machine reading of filings, simple and complex case splitting, and one national court chain. England made listing a judge's function by rule in October 2026.
- **Rare, by one agent's search on 2026-11-16:** a per-court log countersigned by the supervising court, with counts adding up the hierarchy and receipts that verify offline; and a pre-processor whose every proposal an outsider can replay. No system was found where an outsider can replay the decision.
- **Do not claim in public:** that nothing like this exists; any "first" for AI listing, triage, scrutiny or tamper-proof records; any time saving, until one is measured.
- **Possibly new, as placements:** roots countersigned after replay by the court that supervises in law, with counts adding up the tree and an appeal citing the lower court's root; a filing receipt that verifies with no network, in court e-filing; an estimate built from the filed papers with every factor linked to its page. Each rests on a small number of searches.

## Two ways a court can use Vinti

| Mode | For | What Vinti is there |
|---|---|---|
| **Beside** | A court that keeps the national case system | A layer that only reads from that system and adds the pre-processing and the record. Built first |
| **Whole** | A new court, an arbitration body, or a company with no case system | The case system itself: filing, scrutiny, notices, orders, lists and the record. Built second |

In whole mode Vinti also covers what DRISTI gives the Kollam court (Devansh's decision, 2026-11-16):

| Need | Vinti | Depends on |
|---|---|---|
| File from anywhere, with no paper | Yes: filing with a pre-check and a receipt | Nothing outside |
| Scrutiny at a desk, defects sent back field by field | Yes | Nothing outside |
| Orders from templates, signed in bulk | Yes, with dictation and read-back as Vinti features | The judge's digital signature |
| A hearing date | Yes: the diary of sitting minutes and the ready check | Nothing outside |
| A cause list the evening before, with live status | Yes: the signed list, proposed five working days ahead | The court's own video system for joining |
| Knowing what is happening | Yes: each log entry can send a message, and each party has a timeline | The court's SMS gateway |
| A public dashboard | Yes: counts that verify up the tree | Nothing outside |
| Summons without retyping, with delivery tracked | Generated from the order: yes. Each one gets an acknowledgement entry | Sending through the police and postal systems needs a sponsoring court |
| Fees paid online | The payment receipt becomes an entry | The State treasury's payment link needs a sponsoring court |
| Signing without visiting the advocate | Yes | A licensed e-sign provider |

Inside courts, speech is presented as a feature of Vinti, not under the name Shruti, because two government court products already use that name.

## What a live court shows

Vinti stays separate from DRISTI and takes ideas only (Devansh's decision, 2026-11-16). DRISTI's own public data from Kollam shows where the need is:

| Unmet need in Kollam | Evidence | Vinti's answer |
|---|---|---|
| Hearings are listed that cannot succeed | 37% of failed hearings were waiting for process to return; the date finder does not look at process status | The ready pass |
| Cases pile up at one stage | 56% of pending cases sit at Appearance | Work left by stage, and a count of what each case awaits |
| No plan for the judge's day | A public hackathon was held in September 2026 because this is missing | The minute diary and the proposed list |
| No trail an outsider can check | One hash per row, not chained, no outside check | The countersigned log and receipts |
| Courts that keep the national case system are not served | DRISTI replaces the case system in its court | Vinti sits beside the court's system and only reads |
| Heavy to host | 69 services for one court | One program and one folder |

## Rules taken from other systems

| Rule | Where it comes from |
|---|---|
| Every notice gets an acknowledgement entry, and the count still owed goes into the countersigned root | England: a system silently failed to send 3,011 notices |
| Publish what share of proposals were kept as first proposed | Moldova: staff could re-run a "random" allocation |
| Check every input to an estimate for drift | United States patent office: a time estimate turned into a quota |
| Mark each row of the work table as measured or estimated | DRISTI's hackathon data |
| Hold a date, warn, and never invent one | The best hackathon entry |
| Send each court a one-page sheet of its adjournments and reasons | Kenya: a randomised trial across 123 courts cut adjournments by about five points |
| Write the listing rule before the tool | England |
| Never use who the party is as an input | The Dutch benefits scandal |
| Never label a filing as written by AI | One open detector misses 98.8% of reworded AI text and flags up to 3% of human writing |

How Kerala's High Court came to say yes: it had its own IT team, a funded partner with nothing to sell, a judge on its computer committee, one new court for one case type, hosting in the State data centre, and a one-paragraph notice. It took about 18 months.

## To confirm with a lawyer

- That the Supreme Court's draft rules on AI, which allow docket prioritisation and resource allocation with written approval, cover each pass. They were still a draft on 8 November 2026.
- That a High Court's supervision (Articles 227 and 235) covers countersigning roots electronically.
- Each High Court's own rules on inspecting and calling for records.

## First pilot

Two laptops show the whole pipeline and the tree. A real pilot is one district with its High Court's computer committee, with Vinti beside the court's software and only reading from it.
