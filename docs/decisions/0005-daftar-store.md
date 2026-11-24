# 0005: How case files are stored and moved (the Daftar store)

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/daftar-store/

## The question
How are page images, extraction blocks and proofs stored on one node and synchronised between nodes, quickly and so that any change shows? The answer must be our own Rust code (0006), hash the same on every CPU, and be small enough for one person.

## The options
Terms used below:
- **Object**: one stored file, such as a filed PDF, a page image or a block sheet (the lines, boxes and scores of one page).
- **Entry**: one fixed-size record in a case's add-only list. **Checkpoint**: the signed count of entries and their root hash (one hash covering them all).
- **Tile**: a file of 256 hashes, a disk layout for serving proofs from very large logs. **Pack**: many objects appended into one file and found through an index.
- **Expunge**: remove content on a court's order while the record that it existed stays.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Case pack laid out like the proof tree** (the plan; advocate 1) | one (size, root) comparison syncs a case; finding a record is arithmetic; shares Bahi's tile code | a 12-record case is all partial tiles, the path Tessera patched in v1.0.3; expunge zeroes committed bytes, so recovery is two procedures; no place for objects that belong to no case | 5–6 weeks (cross-examiner; the brief said 2–3) |
| **B. One SQLite file per case** (advocate 2) | crash safety is borrowed: 0 faults in its WAL mode against 9 for Git (ALICE study, 2014); one flush per filing | 155,800 lines of C that are not ours: breaks constraints 1 and 4 and 0006; grey scans are 150–600 KB, above its 100 KB limit, so most bytes sit outside it under our own two-file commit | about 5 weeks (cross-examiner); an `unsafe` binding and a C compiler |
| **C. Objects named by hash, in packs; Bahi the only log** (advocate 3) | one check everywhere: hash it, compare with its name; nodes may hold different parts of a case; holds tables and seals too | a set cannot say what should be present; a USB handover needs one Bahi proof per filing; every read goes through an index of ours | 4–5 weeks (cross-examiner; the brief said 3) |
| **D. A flat entry list per case; objects as plain files named by hash** (cross-examination; chosen) | no tiles, no pack, no index of ours; one commit point; no container is hashed, so the disk layout can change later | up to 1.5 million small files per court; antivirus slows file writes about 10×; FAT sticks waste a cluster per small file | writer about 500 lines (cross-examiner); whole store about 1,000 lines, 3–4 weeks (my estimate) |

## Decision
**D.** Each case is one directory holding an add-only file of 128-byte entries, one signed checkpoint, and one write-once file per object, named by the SHA-256 of its stored (encrypted) bytes.

- **Where the line falls.** Kept from A: the ordered per-case list and its (size, root), which say what must be present and sync with one comparison. Kept from C: objects fetched by name from any holder and checked by hashing them. Dropped: per-case tiles, packs, every index of ours, SQLite. Only Bahi has tiles.
- **Tiles buy nothing at case size.** Re-hashing the largest planned case (5,000 pages, 15,000 entries, 1.9 MB) takes about 30 ms on an old laptop (my estimate), inside the 100 ms budget. So a proof layout on disk is a part to delete (Art. 26), and with it the partial-tile path.
- **One commit, one recovery.** Write and flush the objects, append the entries, then replace the checkpoint by atomic rename: that rename is the commit. Recovery cuts entries past the checkpoint. Expunge deletes a file and appends an entry, so committed bytes never change, which A could not claim.
- **B is refused even if SQLite were allowed.** Scans and whole PDFs sit above its 100 KB crossover (`evidence/frontier-scan-and-deepseek-moves.md` §3.2), so it would hold only the entries, and that is one flat file.

## What we give up
- **Arithmetic finding and adjacent reads.** Showing a page opens two or three files, not one 105 KB read. The file system is the index, and we do not control it.
- **Fast bulk writes.** One flush per object, not one per filing: a 30-page filing (90 objects) takes 1–3 s on a hard disk (my estimate) and must show progress (constraint 5).
- **Copies at other courts in v1.** The key split is Shamir's scheme, cryptography we would be writing ourselves; the one Rust package has an open advisory (RUSTSEC-2024-0398). The split, the three to five copies and random challenges wait for Panch stage two.

## What would change this decision
- **The first step fails:** the flat writer loses one committed filing, or passes 500 lines. Then Devansh rules on whether SQLite joins the borrowed list, and B is judged again.
- **Plain files are too slow on the court laptop:** storing with true flushes runs under 20 pages a second, cold page-show p95 passes 100 ms, or exporting 100 cases to an exFAT stick is over 5× slower than one zip. Then a filing's objects go into one write-once pack; entries, hashes and sync messages stay as they are.
- **Cases outgrow re-hashing:** opening a real case re-hashes for over 100 ms, or over 1 case in 100 passes 50,000 entries. Then that case's hashes are kept in tiles, as in A.

## First step
One experiment, five days, on the M4, card committed first (Art. 25). Write a 150-line simulated disk that drops or reorders unflushed writes at every crash point, and the flat writer (limit 500 lines). Run 1,000 filings sized from 200 real court PDFs, with expunges. Record committed filings lost (must be 0), lines, files per case, and Devansh's explain time. `kill -9` is not the test: it keeps the operating system's cache and cannot show a missing flush.

## Touches
- **0006 Languages:** depends on it (Rust, no SQLite, no C). If Go returns, this choice stands and only line counts move.
- **0008 Identity:** depends on its fixed layout and node signatures. One disagreement: its 128-byte entry cannot describe a page of three objects. Here an entry names one object and holds two digests: the salted hash of its plain bytes (stays after expunge, opens to prove a line) and the SHA-256 of its stored bytes (the file name, checkable without the key).
- **Audited Rust cryptography (open):** Daftar adds one row to 0008's table, the cipher for stored objects. `chacha20poly1305` and `aes-gcm` each claim one NCC Group audit (2020, their READMEs); `sha2` claims none, which 0008 must settle. The cipher's random number is drawn once and stored before the entry is signed, so a retry resends the same bytes. Sync needs no TLS for integrity: objects are checked against their names, entries against a signed root.
- **0007 Niyam:** tables and calendars are objects in one shared directory, named from Bahi and never expunged. DSC seal files (0008) live there too.
- **0004 Panch:** stage one moves cases by USB and phone. Stage-two witnesses check fetched pieces by hashing stored bytes; they hold no key.
- **Bahi:** a filing step carries the case's (size, root) as one reference, so a handed-over case needs one Bahi proof, not one per filing.
- **India:** the filed PDF is kept byte for byte as one object; the section 63(4) hash is computed from it at export by a key holder. The Act's wording is still unread (evidence, open item 18).
- **Roadmap and specs:** V7b.1 becomes this layout in `crates/daftar`; V7b.6 becomes the first step and runs before it; V7b.4 and V7.4 move behind V8.3. Master spec §6.4 and architecture §7 drop "a pack laid out like the proof tree". Art. 19 gains a budget: `daftar` 1,000 lines.
