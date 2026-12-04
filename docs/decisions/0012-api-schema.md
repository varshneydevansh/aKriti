# 0012: The interfaces between everything

**Date:** 2026-11-11. **Status:** proposed, awaiting Devansh. **Debate:** LOCAL_DOCS/claude-finalization-2026-11-01/debate/api-schema/

## The question
How should the engines, services, screens and Vinti talk to each other? Which single place says what every format is?

## The options
Terms used below:
- **Record**: one message in 0008's fixed binary layout. **View**: a record printed as JSON for people to read; never hashed, never read back.
- **Loopback**: the address 127.0.0.1, one program talking to another on the same machine.
- **Carrier**: whatever moves bytes between two programs: a function call, a pipe, HTTP, a file.
- **Vectors**: fixed inputs with their known right bytes, kept in `testdata/vectors/`.

| Option | Merits | Demerits | Cost for one person |
|---|---|---|---|
| **A. Loopback HTTP, JSON both ways, JSON Schema as truth** (the plan; advocate 1) | every caller speaks it; `curl` shows any message; 0009 owes the server anyway | two truths, the schema and 0008's layout; our JSON reader sits in front of signed corrections and steps; its type generator lost its user when 0009 dropped TypeScript | 2,800 lines, 5–6 weeks (cross-examiner; the brief said 1,600) |
| **B. Our own schema language, generated codecs, binary frames** (advocate 2) | one truth; one valid byte form; a saved stream is the replay file | a language only this project speaks; it generates Rust only; no link carries frames once screens are browser tabs (0009) and Panch keeps C2SP (0004), which is his own stated test | 1,500 lines, 4 weeks (cross-examiner; the brief said 760) |
| **C. Library first: five C functions, records as arguments** (advocate 3) | the call bytes are the hashed bytes; no port; no JSON reader | its child process cannot start on Android 10 (confirmed); `unsafe` grows with every host (Art. 12); browser tabs put every laptop screen call on HTTP, which is his own stated test | 2,000 lines, 4–5 weeks (cross-examiner; the brief said 1,150) |
| **D. A command-line program and files** (cross-examination) | no port, no `unsafe`; a process wall; TejOCR already works this way | fails on phones; a browser tab cannot start a program; 0009's port exists anyway | never costed |
| **E. Records are the contract, the one server carries them, JSON is only printed** (chosen) | one truth; no JSON reader, schema language or generator; reuses what 0008 and 0009 already owe | the port stays; no contract file for outside tools; decoders outside Rust are written by hand | about 500 new lines, 2 weeks, beyond 0008 and 0009 (my estimate) |

## Decision
**E.** Every format is a record declared once in Rust (shared ones in `lipi-core`) and pinned by vectors; code in one process calls Rust directly, and everything else goes through the product's one HTTP/1.1 server, which reads raw bytes, form fields or records and writes HTML, records or a view.

- **Where the line falls.** Same process: a Rust call (0009's screens). Another program or machine: HTTP. Later in time: a file holding exactly the record's bytes, so `sha256sum` gives the hash on the section 63(4) certificate. Paper: the same bytes in a QR code, each printable record with a named byte limit (the slip is 294). Vinti and the engines exchange records and nothing else. Panch keeps C2SP's own formats. The C interface (roadmap L4.1) is a carrier for the same requests on the verify page, inside LibreOffice core, and on phones if loopback fails; it is not the contract.
- **We print JSON; we never read it.** A writer is 150 lines (advocate 2); a strict reader is 800–1,000 (cross-examiner). Text comes in as form fields, which 0009's screens need anyway: no nesting, decimal integers only, duplicates refused. Our canonical JSON failed five red-team cases (`evidence/redteam-2026-11-05.md` §3.2).
- **The Rust declaration is the schema.** 0006 and 0009 leave one language that decodes records. JSON Schema describes only the view, and 0009 says "no type generator is needed". Advocate 2's own test: under 20 message types at week 15, hand-written codecs win.
- **Streams.** Audio goes up as POSTs of 3,200 raw bytes (100 ms). Words and progress come down as server-sent events (one long response of text lines, 40 lines to write). No WebSocket, because its handshake needs SHA-1 (RFC 6455 §4.2.2).

## What we give up
- **A contract file that outside tools read.** An outside developer gets a printed layout table, the vectors and `curl`. Tools that send JSON bodies, such as clients of the common transcription endpoint, do not work unchanged.
- **A desk with no listening port.** Host, Origin and token are checked on every request, for good (0009's 40 lines). Any website could once reach Zoom's localhost server (CVE-2019-13450).
- **A machine check on decoders outside Rust.** LibreOffice's C++ reads the view or decodes by hand; only the vectors catch a mistake. An engine crash takes that product's screens with it, though not LibreOffice.

## What would change this decision
- **0009 changes.** If screens leave the browser tab, HTTP is no longer owed on desks: option D carries LibreOffice and HTTP becomes a server-only add-on. If the Android web view refuses loopback, phones take the C interface and nothing else moves.
- **Carrier overhead** (round trip minus engine time) is over 20 ms at the 95th percentile, or over 40 ms on the first dictated word, on a reference machine. That path becomes a direct call.
- **Record kinds pass 20, or one encode and decode mismatch reaches `main`.** Then a generator reads a Rust table and writes the codecs (limit 450 lines). **A partner requires JSON request bodies in writing.** Then a strict reader (limit 1,000 lines) serves unsigned operations only.

## First step
One experiment, three days, on the M4, card committed before the run. Build a stub `check_line` (record in, record out, view on request) and a 100 ms audio stream on three carriers: loopback HTTP (E), a child process on standard input (D), a direct C call (C). Call each from TejOCR's Python, a Firefox 113 page and a Kotlin app in an API 26 emulator. Record own lines per carrier and per host, `unsafe` lines, 95th-percentile overhead, and whether a printed 294-byte slip scans back byte for byte. Line counts and pass-or-fail facts decide; milliseconds are measured again on the reference machines.

## Touches
- **0006 Languages:** depends on it. I disagree with one line: C2SP owes Panch an HTTP parser only; the server is owed by 0009, not by Panch.
- **0007 Niyam:** a step reaches the kernel as a record built from form fields; table rows are records; the Wasm build is the direct-call carrier.
- **0008 Identity:** depends on it. If canonical JSON returns, A gets cheaper and this record reopens. The device key stays in the service: outside callers get a token file that reaches engine operations only; signing and Niyam steps are reachable only from screens.
- **0009 Screens:** depends on it for the server and the form reader. Its line "the JSON API stays for outside callers" becomes "records and a view".
- **0004 Panch, 0005 Daftar:** C2SP notes and tiles are not re-framed. USB and phone handover moves record files.
- **Audited Rust cryptography (open):** this record adds none. Loopback has no TLS, and no verdict trusts a carrier, since records are checked by hash and signature. The remote hop uses 0006's one transport crate; phones use the operating system's https client. 0008's table must still name SHA-256 and Ed25519 that build to 32-bit Wasm with no C.
- **Roadmap and build plan:** `schemas/` and `receipt.v1.json` go; L2.7 is `receipt.rs` plus vectors; S4.11 is POST plus server-sent events; S4.10–S4.12 and A5.4–A5.7 carry records. Vinti shares `lipi-core` and the vectors.
- **Constitution:** Art. 19 gains two budgets: view writer 150 lines, `lipi-ffi` 300.
