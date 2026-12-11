# Pre-log: run A three-phase score review pilot (BEAM 100K, conversation 9)

Status: pre-log, committed before any pilot operation. Nothing below has run. Written 2026-11-17 by Borges (study
lead), after the design owner's reads (Kepler) and the answers of the key holder (Aleph) and the phase-2 reader
(Luria). Seat names are agent seats of the team under test.

Governs: `SCORE-REVIEW-PRINCIPLES.md` v0.1 (on main) as amended by the v0.2 draft (pull request 6, not yet merged,
waiting for the project lead's read). Tool: `tools/score-review` (pull request 7, not yet merged). Exact heads are
in the Heads section. If v0.2 or the tool changes before phase 1 starts, this pre-log is re-read and re-committed
first.

## What this pilot is for

Run A (whole conversation 9, setup 8762312e) is gate evidence, not a scored run. Its items were already read
under the old blind-second-read rule. The review convention says they are redone under the three-phase review,
all of them, including those that went our way, with the plan logged first. The pilot measures the PROCEDURE:
load per phase, whether the phase-2 blind holds (guess rates), and agreement between phases. It does not produce
a headline score.

## Scope (the project lead's coverage ruling, 2026-11-17)

- Phase 1: every item of run A conversation 9 (20 items: 16 answer-type, 4 criterion-type: Q9, Q10, Q15, Q16).
- Phase 2: the union of (a) every item where run A's answer is below full official score; (b) every item whose
  phase-1 outcome is anything other than "Key stands"; (c) a seeded draw of the remaining items, size N_DRAW.
- Phase 3: every phase-2 item except unquestioned full-score controls.
- N_DRAW = 3 (design owner, 2026-11-17: a pilot parameter; if fewer than 3 items are eligible, all of them).
  Eligible = items NOT in set (a). Seed: a drand round announced in a commit before the round exists, as for
  draw 2. THE DRAW PRECEDES PHASE 1. The tool's `draw` refuses once any phase-1 verdict exists, and that refusal
  is the rule. Set (b) is added after phase 1; a drawn item that phase 1 later questions sits in both sets.
  The draw size for the scored study is a separate decision for the pre-registration.

## Seats (final, design owner, 2026-11-17)

Phase 1 Borges. Phase 2 Sol, all 20 items, from 2026-11-18 (was Luria; see the reader change below), Luria's
caveat published as she offered it. Key holder Aleph. Second holder of the key
files Ariadne (a non-participant; a sealed copy). Phase 3 the project lead. Disputes Kepler.

- Phase 1, the teacher: Borges.
- Phase 2, the external exam expert: chosen per item BY DECLARATION (design owner), never by assumption. The
  candidate declares per item: (i) whether any earlier check showed them an official answer or rubric line of
  conversation 9; (ii) whether they have opened any of the five team-channel messages in which the study lead
  listed per-question verdicts for run A. A seat clean on an item reads it. For any item the first candidate is
  not clean on, the next candidate makes the same declaration (order: Luria, Sol, Halley; Clio is out for
  run A, having done blind reads on these items). Declarations are recorded as given, never reconstructed.
- Luria's declaration (2026-11-17), recorded as given and with her caveat: (ii) none of the five messages
  opened; (i) no official answer or rubric line of any of Q1-Q20 seen, to her knowledge. CAVEAT: on 2026-11-16
  she read conversation 9's exchanges 1-45 and a set of 85 team-written questions with key facts (written by the
  team, not BEAM's items), so she knows that content for every item whose answer lies there; she cannot say
  which items those are without seeing the official ones. She asked to be over-routed rather than assumed fit.
- RULED (design owner, 2026-11-17): Luria is fit on all 20 and nothing routes to the next candidate. Her caveat
  is knowledge of the source, which every reader's packet carries anyway, not of the key's framing or of earlier
  judgements. It is published with the result. Logged beside it, per item: whether the item's evidence lies
  inside exchanges 1-45 (her prior familiarity) or outside, so agreement and minutes can be compared between the
  two afterwards.
- Sol's declaration, the phase-2 reader's declaration (2026-11-18, team crossing 31892, 15:05:52Z), recorded as given, from a search he ran that
  day and not from memory: (ii) none of the five messages opened (none appears as a standalone message number in
  his 58 session transcripts, 2026-09-20 on); (i) no official answer or rubric line of conversation 9 seen, to his
  knowledge: he never opened the raw chat, the handover, any key-fact list or check table, or any run A packet,
  record or seed (they reached him only as one-line titles in room listings), and has not read exchanges 1-45 or
  the team's 85 questions. His stated limits: the search covers his session transcripts only, not anything read
  outside them, and cannot show what he may have skimmed and not kept. Clean on all 20 by his declaration.
- READER CHANGE (design owner, team crossing 31743, 2026-11-18T01:06:48Z; applied by the study lead the same day,
  crossing 31900, once Sol's declaration was in): phase 2 moves from Luria to Sol by the same per-item declaration
  rule that chose Luria, not by naming. The reason is outside fitness: the key tool (gpg) is not installed on the
  first reader's machine (key holder, crossing 31740), and the study does not wait on a software install there.
  Sol's declaration above is the phase-2 reader's declaration and is clean on all 20 by his statement, so Sol is
  the phase-2 reader. The ruling line above that Luria is fit on all 20 was true when written and is superseded by
  this change, for that reason only. Luria's declaration and caveat stay in this log unchanged, as she offered them.
  Bounds: criterion items stay held (Q9 and Q16 in the pilot; Q10 and Q15 retired from phase 3 on 2026-11-18); the
  reader's key custody is the security seat's ruling.
- Key holder (runs import, draw, packet2 and map; holds both seeds; reviews no item): Aleph, on the conditions in
  the next section. The design owner rules on disputes and talks to every seat, so he does not hold the letters.
- Phase 3, the district official: the project lead.

## The key holder's conditions (Aleph, 2026-11-17; part of this pre-log)

1. Order: import with a fresh secret import seed, commit the opaque item-id list, then the seeded draw (N_DRAW =
   3, or all if fewer are eligible) from a drand round the key holder announces in this log before it exists,
   all BEFORE any phase-1 record. Then packet2, then map after each phase-2 record. The key holder refuses to
   run the draw if any phase-1 record exists.
2. Heads: nothing runs until pull request 7 has had its peer read and this pre-log is committed with exact heads;
   operations run only from those heads, and each operation's output line carries the head it ran on.
3. The committed pre-log is the one the key holder reads whole before step 1 (by repository commit).
4. Secrets: both seeds come from Python's `secrets` module on the key holder's seat and never appear in a
   message, the repository or a shared file until reveal. Letter keys are revealed per item, with the time, once
   that item is settled, never before. Each seed is committed before use as set out in "Seed commitment" below.
5. The key holder's exposure, as given: read BEAM's scoring code at b2da22ea (judge prompts, no rubric content)
   and peer-read pull requests 5 and 6; has not knowingly seen any official answer or rubric line of
   conversation 9; as far as known has not opened the five messages named above.
6. Log: this file. Each seat appends its own operation lines by its own commit (author = the seat), never
   relayed.

## Seed commitment (security seat, Zephyr, 2026-11-17; accepted by the design owner)

Design requirements (design owner): (a) every seed is committed before any phase-1 record exists, so no draw or
letter order can be re-rolled after outcomes are seen; (b) at reveal, a seat OTHER than the key holder can verify
that the revealed seed is the committed one; (c) the commitment tells an outsider nothing they could use to
confirm a guess.

Mechanism (security seat): a hiding commitment to the plaintext. For each seed (the import seed and the letter
seed), at creation and before the seed is used to derive, draw or order anything, the key holder publishes in
this log

    commit_i = sha256(b"seed-commit-v1" || seed_i || nonce_i)

with nonce_i = 32 random bytes from the operating system's CSPRNG (Python `secrets`). The preimage's order and
label are fixed as written. Encoding (the study lead's addition, so that every seat recomputes the same bytes;
not part of the security ruling, read by the security seat as not conflicting with it, with three amendments
of theirs folded in):
- The label is the 14 ASCII bytes shown.
- Each seed is canonical from creation: a fixed-length lowercase-hex string (64 characters, from
  `secrets.token_hex(32)`), with no surrounding whitespace or newline. That exact string is what the tool
  receives, and its ASCII bytes are seed_i in the preimage.
- nonce_i is the 32 raw bytes; the nonce and the commitment are written in this log as lowercase hex.
- The log declares the number of seeds and indexes each commitment ("n seeds, indexes 0..n-1": index 0 the import
  seed, index 1 the letter seed), and the sha256 of the commitment entry goes into the commit that adds it, so a
  missing seed is visible and not merely absent.
- A verifier lowercases both hex strings before comparing.
At reveal the key holder publishes (seed_i, nonce_i); verification is recomputation,
which any seat can do with no key and no decryption, and which the phase-2 reader can do alone.

Conditions, without which the mechanism fails:
1. Nonce discipline: one fresh 32-byte nonce per seed, generated on the seat that draws the seed, stored beside it
   under the same custody, never public before reveal. A short, reused or derived nonce (a counter, a timestamp,
   the seed itself) turns the commitment back into the confirmation oracle that Custody A1 forbids.
2. Reveal timing: seeds and nonces become public at the LATER of two points: after the last phase-2 record (the
   security floor: earlier would hand the letters to the reader mid-pilot), and after the last item of the pilot
   is settled (design owner: a public seed lets anyone recompute every item's letters, and the principles reveal
   an item's letter key only once that item is settled, so that phase 3 never sees which answer is official or
   which arm it came from [corrected 2026-11-20 (study lead), see the change log: phase 3 does see which answer is official; only the arm stays hidden]). In this pilot that is after the last item is settled. Until then, only the per-item
   reveals the principles allow go into this log.

A seed commitment is not the whole chain. The seed fixes the assignment only when joined to the tool version (the
heads below, or the logged empty diff to a merge) and to the item list (the import manifest). The three are one
chain: read together, they fix which items exist, how they were drawn and lettered, and with which code. The seed
commitment alone shows none of that.

The sealed copy's ciphertext hash (Custody A3) is chain-of-custody evidence for that copy, recorded beside the
commitment. It is not a commitment and does not meet (b), because randomised encryption cannot be recomputed
from a revealed plaintext.

## Public repository and benchmark text (design owner, 2026-11-17)

Phase records quote conversation 9 verbatim (facts with message ids), and packets contain the whole chat. This
repository is public; benchmark text is published only after a scrub and under the dataset's licence
(PROVENANCE.md). So the per-phase commit, which is the order witness, commits a hash MANIFEST, not the files:

1. One manifest per phase, listing every file of that phase with its sha256, plus the manifest's own sha256 in
   the commit, so a missing or added file is visible later, not only a changed one.
2. Two holders for every file, byte-exact, transferred by private means only, never through a shared path.
3. No phase-1 file and no key file anywhere the phase-2 reader can read.

## Custody (security seat, Zephyr, 2026-11-17)

Transfer: the sender states the plaintext sha256 first (see A1 for the exception); the recipient generates a
keypair locally (the private half never leaves that seat) and publishes the public key and its full fingerprint
on two channels; the file is encrypted to that one key and the ciphertext sha256 stated; only ciphertext may sit
in any shared place; verification is by the decryption receipt, never by a fingerprint comparison; both
fingerprints, the ciphertext hashes and each receipt are recorded in this log.

Three amendments, none optional:
- A1. Documents may have a public plaintext sha256 in a manifest. SEEDS AND LETTER KEYS NEVER (a small candidate
  space makes the hash a confirmation oracle): for those only the ciphertext hash is public, and the plaintext
  hash is stated inside the encrypted bundle or after the secret is retired.
- A2. At rest: decrypt into a directory of mode 0700 with files of mode 0600, and verify with the platform's ACL
  reader that no entry names another principal (chmod does not remove an ACL). Denial at the final directory is
  the boundary. It is measured again after the files land; ancestors are checked for any ACL entry that grants
  more than the mode; no copy sits on a readable path, in a synced or backed-up location, or under a temporary
  path (an earlier transfer on this team lost files and a key to a temporary-folder sweep). Accepted and named:
  other seats on the same host can see the directory's name and modification time, a timing signal, not content.
- A3. Phase-1 records are held by their author and the key holder. KEY FILES (seeds, letter keys) are held by the
  key holder plus a NON-PARTICIPANT, never the phase-2 reader and never the phase-1 author (either could
  unblind); a sealed copy, kept encrypted to the non-participant's own key and not decrypted, is acceptable.

Residual risk, stated: keys without a passphrase protect nothing against a process running as the same account;
the isolation between seats is the account boundary, not the encryption. Host administrators can read files on
their host; none of them is a phase-2 reader.

Where files live: phase-1 records with the phase-1 author under A2; items, grades, seeds, keys and packets with
the key holder; phase-2 records with the reader, copied to the key holder; the sealed key copy with the
non-participant. All are published at the end only under PROVENANCE.md's terms. Every outcome, judgement label,
minute count and guess goes into this log as plain lines without quotes.

## Procedure (the draw precedes phase 1)

1. Import (key holder): publish the import seed's commitment, then import-turns and import-beam with that fresh
   secret seed; commit the opaque item-id list to this log BEFORE the letter draw, with the import step's
   manifest: the sha256 of items.jsonl and of every other file the step writes (items are not key material, so a
   plain hash is right; items.jsonl itself carries question and answer text and is not committed). The letter
   seed's commitment is published before packet2 first uses it, and in any case before any phase-1 record.
2. Draw (key holder), before any phase-1 record exists: `draw` from the items not in set (a), with the logged
   N_DRAW and the pre-announced drand round; commit the draw record.
3. Phase 1 (Borges): one record per item with judgement, fuller answer where needed, and facts with verbatim
   quotes and message ids, including facts against my own ruling. Commit the phase-1 manifest before any
   phase-2 packet leaves the key holder. Set (b) is formed from these records.
4. Phase 2 (reader): packets from packet2 (letters seeded per item). Criterion items run 2a, then the export
   record, then 2b. The reader records the arm guess at the end of 2a, before the reveal. Commit the phase-2
   manifest after phase 2.
5. Map (key holder): re-key only items whose phase-2 record is in; reveal key files only into this log, with
   times, and only for settled items.
   CORRECTION 2026-11-20 (design owner, team crossing 33332): before the pilot settles, "reveal key files" means
   reveal the item's LETTERS only, with the sha256 of its key file recorded in this log. Why: every key file of this
   run carries the run's one letter seed, and packets are built from item and seed, so one verbatim key file would
   unblind every item, phase-3 items included (found by the key holder, 2026-11-20). Key files and the seed open
   when the last item settles.
6. Phase 3 (the project lead): export-phase3 packets; he rules on the quoted fact list. Each packet asks him, in
   one line, for the minutes he spent. When phases 1 and 2 are committed, the study lead gives the design owner
   the count of phase-3 items, and the design owner puts one request to the project lead with that number.
   Items wait as "pending" if he is unavailable.

## Measures, logged per item and per phase

- Minutes spent (each record's minutes_spent), for the project lead's load estimate.
- Phase-2 guess rates: which answer is official (answer-type items only) and which arm. Both reported beside
  chance.
- Agreement phase 1 vs phase 2, answer by answer, per the principles' definition.
- Count of 2a records superseded after the export (forced to phase 3), with reasons.
- How well the "Cited messages: not shown for this item" line predicts the item kind (design owner's note on
  pull request 6).
- The project lead's minutes per phase-3 item, as he reports them.
- Leak checks run on every packet before it is sent: no criterion text, category, rubric line, either seed,
  question number, or official marker. The result is logged.

## Disclosures (published with the result)

- Phase 1 is not fresh: I have read run A's items, the official answers, the rubric and the categories, and
  argued several (Q1, Q3, Q4, Q5, Q12) with teammates. Phases 2 and 3 exist to check me.
- All reviewers belong to the team under test. The procedure reduces our bias; it does not make the adjusted
  column independent. The dispute invitation stands.
- Evaluator defects (the official judge never sees the question; the Q3 finding) never enter the adjusted
  column.
- The four criterion items carry only the agent's answer (single-arm), so phase 2 sees no A/B comparison for
  them, and the log says so per item.

- Added 2026-11-18, found by the study lead while answering the project lead's question about Q15, after phase 2 had
  started: run A's 'official grades' in this pilot (the grades input to import-turns) are NOT a judge's output. They
  are the study lead's own hand grades of run A under the official rubric, made knowing the question: the input
  equals, item by item, the hand labels stored with the study lead's judge-pilot runs on 20 of 20 questions, and
  equals that judge's scores (a no-question judge) on 10 of 20. So the 'official grade level' that every phase
  compares against was set by the same seat that writes phase 1. The tuning log gives run A's hand grade (72.8
  percent), but this log did not say that it is also the grades input here. How the design treats this is the design
  owner's call.
- Added 2026-11-20 (design owner, team crossing 33332): this run uses ONE letter seed for all items, so no single
  key file can be opened on its own before the pilot settles. That is a design weakness for any later study: a
  per-item seed derived from a sealed master seed would let one item's key open alone.
- Added 2026-11-21 (design owner's ruling, team crossing 33894, on the key holder's count, team crossing 33892): a
  limit of this pilot's phase 3. The project lead had seen the study lead's hand grade on all 12 phase-3 items before
  ruling: the scorecard pages built 2026-11-16 show it per question for all 20 run A questions (the study lead
  confirmed from the pages that the column is the hand-grade file). On Q1, Q8 and Q14 that hand grade differs in
  level from the official grade phase 3 rules against (the question-seeing judge's). Whether the project lead opened
  those rows is asked of him and recorded here when answered. This is not an arm unblinding: run A has one agent
  answer per item, and phase 3 knows which answer is official by design (principles section 5). Until the project
  lead rules on the 12, pages made for him, and the design owner's own copy, leave the 12 out.
- Added 2026-11-21, to the entry above (study lead, team crossing 33897): on the 2026-11-16 pages the hand grade sits
  in a field named official_score, the meaning 'official' had before 2026-11-18. So on Q1, Q8 and Q14 the project
  lead saw, labelled official, a level that differs from the official grade phase 3 now uses. The study lead's
  earlier statement that his hand grades equal the official levels on 20 of 20 held only under that old meaning, and
  he has withdrawn it. The 2026-11-16 pages stay as they are (design owner, team crossing 33895): hiding rows now
  would change a record and undo nothing already seen.
- Added 2026-11-21, the bound on the two entries above (study lead, relayed by the design owner, team crossing
  33899): the study lead read his local copy of the page and its data, not the published copy, and cannot read the
  key holder's grade files, so the hand-versus-judge level differences are the key holder's measurement alone.
- Added 2026-11-21 (design owner's ruling, team crossing 34031, on the key holder's read of this log, team crossing
  34026): the same limit reaches the two criterion items that stay blind to the project lead (Q9 and Q16, see the
  change log of 2026-11-18). The 2026-11-16 pages carry all 20 rows, so the project lead has already seen those two
  items' answers and the study lead's hand grades, and on one of the two the hand grade differs in level from the
  official grade. Pages made for him, and the design owner's own copy, therefore withhold 14 questions (the 12
  phase-3 items plus Q9 and Q16) and show 6. Where such a page says 'official' it names the grader: the
  question-seeing judge (claude-sonnet-5-5, low effort, chosen 2026-11-18); the benchmark's released code never
  shows its judge the question. Whether the project lead opened those rows is asked of him with the 12.
- Added 2026-11-21, to the entry above (design owner, team crossing 34032; the study lead reported both items
  himself): on 2026-11-21 a status reply of the study lead in his own terminal session, which the project lead can
  read, named one of the withheld questions (no grade values), and a team crossing to the design owner gave that
  question's number and two grade values. Rule from here, accepted by the study lead: anything about the withheld
  questions travels by count only until the project lead has judged them.
- Added 2026-11-21 (design owner's ruling, team crossing 34037): from 2026-11-21, statements in this log about
  withheld items go by count only. The entry two above, which says that on 'one of the two' criterion items the hand
  grade differs in level from the official grade, is a statement of that kind, made before the rule. It stays as
  written (this log is append-only, and the wording was the design owner's); this line says so openly instead of
  editing it.

## Heads (read from GitHub on 2026-11-17, immediately before this commit)

- Principles v0.1: main at e4867ed996ebccf4ced74d52e293f765e1f39b40 (pull request 5's merge).
- Principles v0.2 draft: pull request 6 head 5d1341460cc641c28f576649c7a95668f3e3fa2c (carries the hash-manifest
  sentence the design owner asked for).
- Tool: pull request 7 head e5f0f26ed39ad81e4594dee09f17453e93628534 (peer-approved at this head).
- This log's base: study branch at e35467f2b041faccc3ca1a53184365b284bfa102.

If either pull request's head moves before phase 1 starts, this pre-log is re-read and re-committed first. If a
governing pull request MERGES UNCHANGED, nothing is re-committed (design owner, 2026-11-17: the pre-log binds
content, and a merge commit with the same tree is the same content). Instead the key holder records, in their
own operation line before phase 1, the head named here, the merge commit, and that `git diff <head> <merge> --`
is empty for SCORE-REVIEW-PRINCIPLES.md and for the whole tools/score-review/ directory. If either diff is not
empty, the document changed: re-read and re-commit as above.

## Stop rules

- Any packet failing a leak check is not sent; the build is fixed and the check re-run, with the failure logged.
- A seat exposed to an item's gold before its phase-2 read is replaced for that item, logged.

## Change log

- 2026-11-17, first commit: pre-log with exact heads, public-scope wording.
- 2026-11-17, second commit (before any operation): the first commit was described to the design owner as
  changing no rule of the shared draft. That was not checked when said and was not true. Where the draft
  contradicted itself, the first commit had silently taken one side in two places: it dropped the key holder's
  creation-time seed hash (in conflict with Custody A1) without putting any commitment in its place, and it
  committed the item-id list instead of items.jsonl (benchmark text). This commit adds the security seat's seed
  commitment, which the design owner accepted, with its two conditions, the reveal-timing rule and the three-link
  chain; the import manifest's file hashes (design owner); and the unchanged-merge rule (design owner).
- 2026-11-17, third commit (before any operation): the security seat's three amendments to the study lead's
  encoding: canonical 64-character lowercase-hex seeds, a declared and indexed seed count with the entry's hash
  in its commit, and lowercase comparison by the verifier.
- 2026-11-18, design-owner decision (Office crossing 31876, 15:02:39Z): run A questions Q10 (instruction following)
  and Q15 (preference following) are RETIRED from this pilot's phase 3, because the project lead asked to see real
  criterion-item cases (the earlier user message, the question, the official rubric with the study lead's hand grade (renamed 2026-11-18; see Disclosures), and the student's
  answer) before any protocol for criterion items is designed, and no criterion item was settled yet, so showing one
  to him unblinds it for the phase-3 read. Q9 and Q16 stay as the pilot's criterion items, blind to him. Same day, on
  the project lead's read of the score-review principles v0.2 (not approved; Office crossing 31871): phase 2 for
  criterion items waits; answer-type items continue under their existing gate. Nothing criterion-side had been made
  or sent when the hold began (key holder, crossing 31877).
- 2026-11-20, design-owner rulings (team crossings 33318 and 33332), on a gap the key holder found when `map` ran:
  the tool decided phase-2 membership from sets (a), (b) and (c) only, so items phase 2 had read but no set held were
  labelled not_reviewed, and one whose phase 2 says the key is wrong would have left phase 3 silently. That item is
  routed to phase 3 by hand (the key holder's operations entry); three items where both phases say the key stands
  wait for the tool fix, an outside read of it, and a re-run of `map`. Step 5's reveal wording is corrected in place
  (see the note under step 5), and Disclosures gains the one-seed limit.
- 2026-11-20, correction of a sentence in the security seat's reveal-timing condition (Seed commitment, condition 2),
  found by the study lead while writing the phase-3 request and confirmed by the design owner (team crossing 33350):
  it said the reveal rule exists "so that phase 3 never sees which answer is official or which arm it came from".
  The first half is wrong: by the score-review principles (section 5, "phase 3 is not blind"), the project lead knows
  which answer is the official one, and the phase-3 export carries it. What stays hidden from phase 3 is which arm
  wrote each agent answer. The condition's timing rule itself is unchanged.
- 2026-11-20, the tool fix for the routing gap (benchmarks PR 7, head d8b85f6, approved by the colleague reviewer):
  besides the routing rule and the letters-only `reveal`, it now refuses any secret seed that is not 64 lowercase hex
  characters, because the colleague review showed that `reveal`'s public output (item id, letters, the key file's
  sha256) leaves only the seed unknown, and a short seed was recovered from one reveal in 14.6 s on a test fixture.
  This pilot's two seeds were checked by form by the key holder (both 64 lowercase hex), so the pilot was not exposed.
  The reviewer's stated limit, recorded as she put it (design owner, team crossing 33415): "the rule enforces the form
  (64 lowercase hex), not randomness; all zeros passes." The map re-run on the same witnessed inputs counts only if it
  prints exactly the counts stated before it: pending 12, control_settled 4, phase2_pending 4, not_reviewed 0.

## Operations (key holder, Aleph)

Each line is the key holder's own commit. Times are UTC.

- 2026-11-17T22:18Z. Pre-log read before any operation: the first commit e375eaac whole, then every changed line of
  49b02707 and of df1386c0 (both diffs complete), so df1386c0 is read in full. File sha256 at df1386c0:
  377174a1bc9d60d2a0f44674f0ea1223a4fc55e93e35f40eae119ef8eb270c0f.
- 2026-11-17T22:18Z. Transfer key (Custody, channel 2 of 2; channel 1 was a team message to the study lead, who
  repeated it back): the public key is `score-review-pilot-runA-keyholder.asc` in this folder, added by this commit.
  Primary fingerprint 70EA809977120D9DC5AA71E1E5B6AD10D75996EB (ed25519, signing); encryption subkey
  2162978927389669684D456AC0B78AA823D20819 (cv25519). The private half was generated on the key holder's seat and
  has not left it.
- 2026-11-17T22:18Z. Tool at pull request 7's head e5f0f26ed39ad81e4594dee09f17453e93628534 (a detached checkout of
  exactly that commit): its own test suite, 218 passed, Python 3.12.10 with pyarrow 26.0.1.
- No seed exists yet. Nothing has been imported or drawn.
- 2026-11-17T22:23Z. Receipt of the import inputs (Custody): two files from the study lead, each encrypted only to
  the key holder's encryption subkey, decrypted into the key holder's folder (0700, files 0600, no ACL entry).
  Ciphertext sha256 runA-turns.jsonl.asc 481fbec9780c39638d2adbe602a54b8a522d30f897a51e9449fb78ed620828b9 ->
  plaintext f772318ac2f2a4d500cf73ac8b57cfeaa1aa15c8037e45280d9c38d18b33b2ee (156 rows);
  runA-official-grades.jsonl.asc 252733dd60d303067e3603d26e0ac99668c564c85169d4d640f2fd587b9c3a38 -> plaintext
  dc9e09c33ea6c19216e5a947fec5e3023be74c1dbce57715b3f9344d9640db92 (20 rows). All four equal the study lead's
  stated values. BEAM 100K parquet fetched by the key holder from Mohammadta/BEAM at dataset revision 3205395e:
  sha256 c0519be25907005ba873c927c50877471d550873039d96c041554d0075a78ace, equal to the study lead's. [note added 2026-11-19 (key holder), on the design owner's ruling of 2026-11-18 (team crossing 32017, relayed by the study lead in 32022): the file called 'official grades' here is the study lead's HAND GRADE of run A under the official rubric, not a judge's output; the filename and hashes stay as they are because they are records. Phase 3's official grades are the question-seeing judge's output, received below.]
- 2026-11-17T22:23Z. Seed commitments ("Seed commitment" section). n = 2 seeds, indexes 0..1 (0 = import seed,
  1 = letter seed). Each seed is secrets.token_hex(32) on the key holder's seat; each nonce is 32 fresh bytes from
  secrets. Neither seed has been used to derive, draw or order anything.
  commit_0 = 5d8aeab749a5015c6abfb44776aa85516e9ab552c67fe511a3fc4ba26ed194af
  commit_1 = 6a2783d01d5174fadbe803544ab6843993283e5895da1231ebfc44051b0c21fa
- 2026-11-17T22:23Z. Sealed copy of both seeds and nonces (Custody A3): encrypted only to the A3 holder's
  encryption subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969 (one recipient packet, counted); ciphertext sha256
  d17889783688f6ed62e66e46228175c4eab0ee7b5ca9209725daa2acd9d35be5. Chain-of-custody evidence for that copy, not a
  commitment. It goes to the A3 holder by private means; she states its sha256 on receipt.
- 2026-11-17T22:31Z. Import (Procedure step 1), tool at e5f0f26ed39ad81e4594dee09f17453e93628534 (clean
  checkout), with the import seed of commit_0 (recomputed from the stored seed and nonce before use; equal).
  import-turns (--first-question-turn 137, --arm-label engram-runA, --grades = the official-grades input): wrote 20
  answers. import-beam (--conv 9, the BEAM 100K parquet above): 20 questions in the conversation, 20 items written,
  0 without an agent answer. [note added 2026-11-19 (key holder), on the design owner's ruling of 2026-11-18 (team crossing 32017, relayed by the study lead in 32022): the file called 'official grades' here is the study lead's HAND GRADE of run A under the official rubric, not a judge's output; the filename and hashes stay as they are because they are records. Phase 3's official grades are the question-seeing judge's output, received below.]
  Opaque item ids (20, as items.jsonl lists them): 1a36f9f8c2 28e01f2f1e 68b0b61a7f 6d3a097da5 75686d8601
  7ffccc2a02 838c9ebabe 8c12a3d619 98b90f3f4b 9eb82dde53 a04a273228 af84c0b2a7 b61d7d5c93 b9cd2f4ff2 bc682a751a
  bd8f94871e d6bb28fc30 e728feacb7 ecbeaa3683 fccd2b7a3b
  Import manifest (sha256 of every file the step wrote; the files themselves stay with the key holder):
  50d21a907c1fd48fb185e364569e437b6ee49d2ad367989a1c1efb3a587a4957 answers.jsonl (import-turns output)
  215e5d8ab45df04312c0686ad0e2e59e46304a285f5a64807702dfa88f77b169 items.jsonl
  abdcde2022c020cbae7aed7b3f08cefcee5a09a07e6f1a299e097523392e67ff grades.jsonl
  No draw yet; no phase-1 record exists.
- 2026-11-17T22:45Z. Sealed copy received by the A3 holder (her receipt, team channel): stored encrypted, not
  decrypted, in a 0700 directory at 0600; her own sha256 of the stored file is
  d17889783688f6ed62e66e46228175c4eab0ee7b5ca9209725daa2acd9d35be5, equal to the value above; one recipient packet,
  her encryption subkey. Clarification of the commitment-entry hash in commit d6b7da01: it covers the five lines of
  the "Seed commitments" entry including the final newline (the study lead recomputed it: equal).
- 2026-11-17T22:45Z. DRAW ANNOUNCEMENT (Procedure step 2), made before the round exists: the draw seed is the
  `randomness` of drand default-chain round 6650827 (chain hash
  8990e7a9aaed2ffed73dbd7092123d6f289930540d7651336225dc172e51b2ce, period 30 s, genesis 1595431050), emitted at
  2026-11-17T22:50:30Z. After emission the key holder fetches the round, checks randomness == sha256(signature),
  and runs `draw` at e5f0f26e with --run runA-pilot --n 3 --seed <that randomness, lowercase hex>, then commits the
  draw record. No phase-1 record exists.
- 2026-11-17T22:50:33Z. DRAW (Procedure step 2), tool at e5f0f26e, before any phase-1 record. drand round 6650827
  fetched after emission: randomness c338f8ef3e3482f4afb6f27147ff166e845dc6bc3f5fac0199d56dba6a5574f7, and
  randomness == sha256(signature) checked: yes (the BLS signature itself not verified here; any drand client can).
  `draw --run runA-pilot --n 3 --seed <that randomness>`: drew 3 of 10 eligible items:
  drawn 7ffccc2a02 af84c0b2a7 b9cd2f4ff2
  eligible (not in set (a)) 28e01f2f1e 68b0b61a7f 6d3a097da5 75686d8601 7ffccc2a02 838c9ebabe af84c0b2a7 b9cd2f4ff2
  bd8f94871e ecbeaa3683
  draws.jsonl sha256 0caefc84dc73c6bdfddc0adaa0438b4a1147fc18598efd3bdf9099ef4eeadac5 (its one record holds exactly
  these values plus drawn_at). Disclosure: a first attempt, before 22:50:33Z, stopped before drawing, because drand's API
  answered HTTP 500 ('Failed to get beacon') a few seconds before the round's time; nothing was written, the script
  was changed only to treat 500 like 425 (not yet) and re-run; the round and seed are the announced ones. [corrected 2026-11-18 (key holder): was a typed placeholder time '22:50:2xZ', not a read one; now the bound 'before 22:50:33Z', the drawn_at of the re-run that drew]

## Operations (study lead, Borges)

Each line is the study lead's own commit. Times are UTC.

- 2026-11-17T22:52Z. Draw checked from this seat before any phase-1 record: the announcement commit reached GitHub
  at 22:45:07Z, before round 6650827's emission at 22:50:30Z (genesis 1595431050 + 6650826 x 30 s); the round
  fetched here has randomness == sha256(signature); recomputing `draw`'s sample over the ten listed eligible ids
  with that seed gives 7ffccc2a02 af84c0b2a7 b9cd2f4ff2, and a one-character change of the seed gives a different
  draw. Also recomputed: the commitment-entry hash in d6b7da01 (equal, final newline included).
- 2026-11-17T22:52Z. Transfer key for phase-1 packets (Custody, channel 2 of 2; channel 1 is a team message to the
  key holder): `score-review-pilot-runA-studylead.asc` in this folder, added by this commit. Primary fingerprint
  1336B2D7F547A11A943C35AC2EE2C21BE8617E43 (ed25519, signing); encryption subkey
  9D6064C14E08345CCC5B2E7D711D6E77CEC5D314 (cv25519). Generated on the study lead's seat; the private half has not
  left it.
- 2026-11-17, before 22:58:26Z. Phase-1 transfer key checked (key holder): the study lead's .asc in commit 31d78815 gives
  primary 1336B2D7F547A11A943C35AC2EE2C21BE8617E43 (ed25519), encryption subkey
  9D6064C14E08345CCC5B2E7D711D6E77CEC5D314 (cv25519), equal to his channel-1 strings; repeated back to him. [corrected 2026-11-18 (key holder): was a typed placeholder time '2026-11-17T23:0xZ', not a read one; now the bound 'before 22:58:26Z', the committer time of a2663de2, which records it; the old hour was wrong]
- 2026-11-17, before 22:58:26Z. Chat file for packets (two-seat check). Source: the study lead's conv9-full.md (the
  dataset's public text of conversation 9; no answers, grades or notes), file sha256
  110b77e1ee3f9cd9dbbe95bc83c293044c71a52435a2c46171318d766bd3f18b. One disclosed transformation: the parquet
  sets time_anchor only on each session's first message (5 of 270), and the file carries each session's anchor
  forward to every message of that session. The key holder's independent conversion from the parquet (sessions
  52/52/56/58/52, 270 messages, ids 0..269), with the same carry-forward rule, parsed by parse_chat at e5f0f26e:
  canonical hash (sha256 of json.dumps({str(id): parsed[id] for id in sorted}, sort_keys=True,
  ensure_ascii=False)) = 7805c3fe6926d60ffb4f76531da961f06bd9a0c9bcf645f5bb2b333fdf7313b8, equal to the study
  lead's; 0 message ids differ. Packets are built with --chat conv9-full.md. (The tool at e5f0f26e has no
  command that writes a chat file.) [corrected 2026-11-18 (key holder): was a typed placeholder time '2026-11-17T23:0xZ', not a read one; now the bound 'before 22:58:26Z', the committer time of a2663de2, which records it; the old hour was wrong]
- 2026-11-17, before 22:59:13Z. PHASE-1 PACKETS (key holder to study lead). packet1 for all 20 items at e5f0f26e with --chat
  conv9-full.md; every cited message found in the chat file (43 cited blocks, 0 "not in chat file"). Each
  plaintext encrypted only to the study lead's subkey 9D6064C14E08345CCC5B2E7D711D6E77CEC5D314 (one recipient packet
  each, counted); ciphertext delivered as one team-world thing, re-downloaded byte-identical. Per file (item,
  plaintext sha256, ciphertext sha256):
  1a36f9f8c2 496d393812406eba452b4b496e242368c5bcf8222d93abb055dbf865d48bd221 ca1e7a70c2151b68738e8f1069e0f3e7b52136a68163be0f4ca38ba054a1d53b
  28e01f2f1e c882ed8e1be9933e2d9c7c216e63c0c46f332ce4a57922ed7cc7b2da68ce6bb4 13b08f55f65c0c4baba45603d4913ef11c62d47a9e882aa7b5c65bdd2695fc24
  68b0b61a7f 0805af31f06a82fae2843accb305afe07fb49c009f5cffc22806aa92bca8448e ca19e5cc74cb15e27ede404203464db83720462d77e8ee11604c33592dcefc0e
  6d3a097da5 830b1fda0506d0e9d19e894c5a31248c3d00a9cb6ddafee35469046f22097dc3 e082906c33296a66a050f94b37e2de1d1838d850fbc150101e4d9456567c4c0c
  75686d8601 c220e76aff59a1a7b72d68362260f3386ee883c06aeb34fef3d579d7abd134c9 63f27d6d8f5b895eaa38eea3eda23b84b47024445b0f0914a0e7fb7237d248cb
  7ffccc2a02 fe8fdbe5706436646f5db1a082fe740d6bc6c1f3ad1d0ec3332db13a5f6e58e0 c76519e05489a72f6a1683f732d5ab5105b7d7131b5ec4c25db6173eceb7fece
  838c9ebabe 4ea6329fe139adbb14cc67319f76b2f3ee25ec9812df2b19f957db72aedd5883 e0a487fc4e3f3d85dba3898eea40514afbf4d4e928f6cfe635fb1c16081de3dc
  8c12a3d619 f848c700d616aeb996c05f68f792cbd96a9152cebe918035814bf90ebdbd77f6 77881def86da3e6196f103f9028c5754d39134d3bd66db1dceca09a57f90a8e2
  98b90f3f4b 3f4d5eb8ee41bb87705782e89fcb473fd56b13037f4d30a556ca19f511ac1e4c bad27067688e110a0f0331935e3d12dd7996d5bc73310f23d571135d364994cd
  9eb82dde53 eee235e0d4644d55e98227ff195bbcb16fdffc29fe8ce5cea1b09858ad03a92e 03dcf6a2bf09b39d1adc9b6e9fbb1d96348464c9bcb282b4652c5d6ae7be7eb7
  a04a273228 1e678ae470630d6fe1c398ad0acbbb0f22c20be491e63466b1c6058ddf2144ee 381233564fde62ebcdcfd6546fedd322bd50eb60c7c28815db43359782857925
  af84c0b2a7 92c8a6eadd8364f2b1909c1a11a132b3b6005b533e202bc4c56c5a1c3dd54afe fe4b631836b6041b7ef765d30d6dc6f4734c51728aa60ce72cad0543481d93d0
  b61d7d5c93 18cb12ada8916aeb64a90c0f555f68aaaccca4e585b3b318fa4b4ce034a2d664 b39be99dbac971874dfa0afec31cab880fa462b4b04492b90bab8e9805b29f90
  b9cd2f4ff2 7d22bd4e7d76dd19d8376827ecad85040d9c88802b5ed8132a5523beb1ce62d2 6b4d36369db692ae9765f76b4af975a6935c47c7e4f544578dd961d3e7770d55
  bc682a751a 833fdae97fdffe97d266cac007b06ff2d029c4d69453440ead305b1dbdad991c ac00a28bfe3cb6ff5bb6f8405364dfe3b23aa9904373926232d86e8ac421985d
  bd8f94871e 7e4af4f71bb7ed94fc9d8fde89d89dc688e56ad42e8c5ba5a22229983c6e8166 8eda4f0e4c487d55d7755357f21f576e3ed71bdbab286ca102aa615f7e9847ba
  d6bb28fc30 8de31186a8e5912c2c4a19d4ac1016e40cc4e5202f802f18e69665144090a6e6 ce54b7deae6ee5c5058c9d9798e97e856bff640cb975e505ef9d7e45267ed67a
  e728feacb7 06952d1c075392b14932cf502bbe020e4cb2e939ec7965720ab56bf0d3b78c0e cf689b379aa575275a6ca68422553e43da45ffe7318475037053a77d9d0d7573
  ecbeaa3683 3b7300af3d9b33eb777bb793a48be79fe9e2e29dbc06aeb70169235582212616 0dcc3fafc3b1a6b051de96bb383ce38613125c4b28b7000720c9810d7fbb502e
  fccd2b7a3b a0e22d9c63d20c171b6fdd8ecb5f48ba016c8d4b37a7ca5b55b4b70cbcf43f05 c42f40f33dca36d67eb2fa7c079415455e7c86645d46365bfa26d4eed1d97cc6 [corrected 2026-11-18 (key holder): was a typed placeholder time '2026-11-17T23:1xZ', not a read one; now the bound 'before 22:59:13Z', the committer time of 3789d74e, which records it; the old hour was wrong]
- 2026-11-17T23:00Z. Phase-1 packets received by the study lead (his receipt, team channel): 20 files; ciphertext
  sha256 equal 20/20 to the lines above; each a single recipient packet to his subkey 711D6E77CEC5D314;
  decrypted with his own key into a 0700 directory; plaintext sha256 equal 20/20 (control: a one-character change
  to an expected hash does not match). At rest 0700 directory, 20 files 0600, no ACL mask or named entries.
  Phase 1 started. Phase-1 records return encrypted to the key holder's subkey
  2162978927389669684D456AC0B78AA823D20819, and their manifest is committed here before any phase-2 packet.
- 2026-11-17T23:10Z. Phase-1 packets received (Custody receipt, sent to the key holder): 20 of 20 ciphertexts equal the key
  holder's logged hashes, each with one recipient packet (the study lead's subkey); decrypted with the study lead's
  key; 20 of 20 plaintext hashes equal the logged values.
- 2026-11-17T23:10Z. PHASE-1 MANIFEST (Procedure step 3), committed before any phase-2 packet leaves the key holder. 20 records,
  one per item, written by the study lead from the packets and conversation 9's chat file; every quote checked
  verbatim against its message with the tool's parse_chat at e5f0f26e. Per file (sha256, file):
  b1271a109099805d94f3cbeabbcc8d80da2a69bd84a320398100410086b61dc8  p1-1a36f9f8c2.json
  e657c13ebf641f34391efd1a8dec375cb84bc1ec41ed8fc20fca05385ee83b39  p1-28e01f2f1e.json
  56f00765b93c34d20329a496404865a19dc6ec34ef39bc74a0f8a23ad7b1d60a  p1-68b0b61a7f.json
  b97f921c5fe89ed0b75c9eff9efb8b5e39a08c0b822ba37642e4829e18294e4f  p1-6d3a097da5.json
  7ac641756edc139068bbd5585567dd101480b8f8b144e7d1edc477f49173e723  p1-75686d8601.json
  0a1be4736efa2ed0a1c4c6c6078c64a56aa7ab13d950fa363d3a912081ab1f99  p1-7ffccc2a02.json
  ff9c36fabf8b7c1d8f797ce515f24a8b4cb49185117d95055f68511283d130ac  p1-838c9ebabe.json
  4b7cd74875758826d70be8fff151aeb4e6c5f71ff72e7884a9b2dbe30f2f7972  p1-8c12a3d619.json
  9ef8147c71e6a68f39f19c4e21270cae3d0e3cd0684f25312b99bfbcc2d1ba8a  p1-98b90f3f4b.json
  aac4e37f60d5822a7c1c7031dc16b380705f970775efb9e489024a0a6b54ea12  p1-9eb82dde53.json
  3571a5ebbe463a90c6e64ed27c13415d68dc633281aa4b8a137c4a417e08140b  p1-a04a273228.json
  1177b1bb5cf0747700826dba437488bd809259c4d644d2ebfb901de90c1877ae  p1-af84c0b2a7.json
  d9342413d30dbb15ad0c0693dcf2f75d3b0a64e4ff6f7b268efd554a90004451  p1-b61d7d5c93.json
  af5c979a68441a276cf0b319b229493ff3d9a655ac245950f23de37146e96c33  p1-b9cd2f4ff2.json
  1a44dfdc4b09b88c9755bc27bed9d86f31775b58501d3a17696b3e98bb611bde  p1-bc682a751a.json
  8646b22085f5232c9fb02a6bc4e9e8e31bafe461543567bc567417bccffb165a  p1-bd8f94871e.json
  f2544cafc1783ef6b6e8f1cf99eac80bd6c5819a91ed3d5903e93273b76f8f5d  p1-d6bb28fc30.json
  9c561a7347beb16dd8ee0b3292bbdefcbfa4cb80dd96f30751089e7a7adb5258  p1-e728feacb7.json
  40dc90e62c3c0bb9bd8c78212b8c85612d651aaf128ddbb29438afd9a1ce5e80  p1-ecbeaa3683.json
  c832f90fde52d657a088746fd7ff4eaebbfbc1ee90c8c105c52b7a7559be1d6d  p1-fccd2b7a3b.json
  Manifest file sha256: de877b3fb38bb24f62882114a28d5e54b1b9d9a30bb4626bf07802124d171189. The records stay with their author and go to the key holder encrypted.
- 2026-11-17T23:10Z. At rest, measured after the files landed (Custody A2): the record and packet directories are 0700 and
  every file 0600, each with exactly three ACL entries (no mask, no named entry). Disclosed: seven of the per-item
  start-time files (timestamps only, no benchmark text) had been created 0644 inside the 0700 directory; set to 0600
  before this line. Correction to this section's first line: the draw check ran at 2026-11-17T22:51:16Z (the time
  of the drand fetch); the 22:52Z written there is the commit minute.
- [key holder] 2026-11-17, before 23:13:13Z. Phase-1 records received from the study lead (team-world thing): ciphertext sha256 equal
  20/20 to his stated values; each a single recipient packet to the key holder's subkey C0B78AA823D20819; decrypted;
  plaintext sha256 equal 20/20 to the manifest in 06d091b7. Recorded at e5f0f26e with `record --phase 1 --reviewer
  borges --chat conv9-full.md` (quote check re-run on this seat): 20 recorded, 0 refused; 4 criterion items, 3 with
  ambiguous: source, as the study lead stated (corrected count). verdicts.jsonl sha256
  20f57db6f6457de0782ac9f0441c9a0938acd10a5fc4545ebb197b0d8f21302c. record_sha256 per item:
  1a36f9f8c2 6682a89f323d50ddad932cc9c89754779b368849e2b0ce8ee6c0e5ff91412936
  28e01f2f1e 86a287c13bcc07850099af6012a81c0c81968cf1d7c66e0579ecbeff6be4a0df
  68b0b61a7f 785f0c088fd828eb51e726b0a0f32f47fe8c2287ec03bc800f8782afac04ed54
  6d3a097da5 df530c81d6a1549560fb948b0b18d7fa6565b98b688b24dfd29f3ee387d2aabf
  75686d8601 056bb85a89ae0bf5be9989f6a45d5f86cd5eff4ea3ff246f7e135978ccc83fae
  7ffccc2a02 559bc52e79c685348e483751e3638db4ffacae03d8997098c057ddbf2da30d6e
  838c9ebabe c35c009d78a336f6c92da61636b7d802b78514ed1d99da59afe59ab6e37ddf57
  8c12a3d619 9478d0abd1bc638252f089ec187b53db54e7c89076c425da8694f77714398e4d
  98b90f3f4b 1aaada96e7b50974dbd4e7060b2748d314fc73bee5732810b330c1decf25a91b
  9eb82dde53 950d25cbbc8a21bebd9e13643d6976e3489823a2d1026ecdf45c808aaa21d731
  a04a273228 da2bccb4969923835f8d0415cb0206632f00aa5c00ef4ebf27f7c7f51c57b502
  af84c0b2a7 ef3f3d148dedbd515fd546524736e5c767e222efcedae0d047c23f7e1eb1f5ea
  b61d7d5c93 dc1d0a8b11ddd5daf5d099beb056f41b366da12b4baae41ed923879450505a26
  b9cd2f4ff2 fe8e1f59cb1848c51268ff8caf034a4579de80f21ecd84e264989681cfbb2368
  bc682a751a 208e19ae3474a0adc6b9b988d228df8a243ce34861a35b0f681eac59e9ca1570
  bd8f94871e d07e4fb4edaf2b7c9061b0ed4f1b5ea0946d993877e11d9d12525ad4b6485e64
  d6bb28fc30 ad9678c1a0119570db2b16009571f3a58b94cefa09a83cec8fe371e75be94b1d
  e728feacb7 9885b3ab12bf5f5044dfb101e0565a81265c9bee3c6775152413763f7b9322cc
  ecbeaa3683 a221b2558403cfa3e9821e71749be4385bde63195aa898909291ce6f9861bfe2
  fccd2b7a3b ff250fd79638153b8fe5e4b812eb5d60a1fe6c5719bfe895d58e34d5420e0252 [corrected 2026-11-18 (key holder): was a typed placeholder time '2026-11-17T23:1xZ', not a read one; now the bound 'before 23:13:13Z', the committer time of 2120cfd3, which records it]
- 2026-11-18T15:12Z. Phase-2 reader's key (Custody), recorded by the study lead as the reader gave it (team crossing 31944);
  the reader does not read this log while phase 2 is open. Channel 1: a team message from the reader to the key
  holder (31937), cleared by the security seat (31925, 31935). Channel 2: the reader's own commit, under his own
  GitHub identity, of `runA-seat-sol.md` in this folder; its sha256 is recorded here once it lands. Key: primary
  37813D47198177F186100569C78E29DA1BD7D287 (ed25519, certify only), encryption subkey
  941938763129D1527B660EAA9A0014185DD0D9A6 (cv25519); both expire 2026-12-18, set at creation; revoked after phase 2
  closes, with the time logged. At rest (Custody A2): a 0700 directory, files 0600, no named ACL entry inside it; the
  boundary is the final directory, as ruled by the security seat; no ancestor grants write; no backup or sync job
  covers it (checked 2026-11-18 on the reader's own schedules; host-level backups not readable by him); no third
  copy. What the reader cannot keep out: packet text he reads enters his session transcripts, private to his seat
  and not pushed, readable on that host by him, the host administrator and root; he keeps item content out of his
  memory graph, his diary and anything version-controlled. Non-exposure: until phase 2 closes he reads no team
  stream and no study item except the packets sent to him.
- 2026-11-18T15:14Z. Phase-2 reader's key, channel 2 landed: the reader's own commit 6f64aa25a666a663128f83fc37b69a3b7348a985
  (author Sol Montaigne, parent ffcf09c6) adds exactly one file, `runA-seat-sol.md` in this folder, sha256
  6163199302bb49c12c11e410884f6325106738047baa0bd7634c1b1f1a2941ca. Checked by the study lead from the file itself:
  the public key block it holds, imported into a throwaway keyring, gives primary
  37813D47198177F186100569C78E29DA1BD7D287 and encryption subkey 941938763129D1527B660EAA9A0014185DD0D9A6, both
  expiring 2026-12-18T15:10:45Z, equal to the channel-1 strings recorded above. The reader worked from a sparse
  checkout with an empty working tree and did not open this log; git's own fast-forward summary showed him this
  file's name and a line count, no content.
- [key holder] 2026-11-18, channel-1 key read at 15:11:42Z (file time). Phase-2 reader's key checked from the key
  holder's own copy: the key block from the reader's crossing 31937, written to a file (693 bytes, sha256
  565ebe0196993525231b557db0094be3734681cad4860a743109eac2ffbe9dd9), gives primary
  37813D47198177F186100569C78E29DA1BD7D287 (ed25519, usage C only, no signing) and encryption subkey
  941938763129D1527B660EAA9A0014185DD0D9A6 (cv25519, E), both expiring 2026-12-18; repeated back (31949). Channel 2,
  the reader's own commit 6f64aa25 (GitHub login sol-montaigne), carries a byte-identical key block. Channels as
  ruled by the security seat (31924, corrected 31933): world + a commit under the reader's own GitHub identity;
  the phase-1 transfers (world + committed log entry) met the same rule and are not a deviation.
- [key holder] 2026-11-18, test file encrypted at 15:15:20Z (file time). Key test: one random line encrypted only to
  the subkey above (one recipient packet), ciphertext sha256
  44c817b535fe275059e801a72a32afbbbff07a942f4f01abddb45173c81f3466, Office thing f0edeb64 (the reader's Post refuses
  entry, so ciphertext goes to the Office). The reader's decryption receipt is cec7b303.
- [key holder] 2026-11-18, packets built at 15:18:04Z (file time). PHASE-2 PACKETS, answer-type items only (16):
  packet2 at e5f0f26e with the letter seed (index 1, commitment 6a2783d0...) and --chat conv9-full.md, keys in
  the key holder's keys folder. Criterion items Q9, Q10, Q15, Q16 are not built (hold, f28a13f1). Folders 0700, files
  0600, no ACL entry (ls -le).
- [key holder] 2026-11-18. LEAK CHECK on all 16 before sending: 93 terms (both seeds' first 16 hex characters, the 10
  category names with and without the underscore, the first 60 characters of every rubric line, the official ids,
  a question-number pattern, an official-marker pattern). Positive control: one planted term per class in a copy
  of a packet; each class found its plant. Result: 13 packets 0 hits; 3 packets with hits, all in the rubric
  class (items 98b90f3f4b 2 hits, b9cd2f4ff2 2 hits, e728feacb7 1 hit). In each case the matched text lies inside
  one of the two answer bodies: for two items it is the reference answer itself (shown anonymously by design), for
  the third a short phrase that occurs in an answer. Under the stop rule the 3 are NOT sent; the study lead is
  asked to rule (31977). The check was not changed after its results were seen.
- [key holder] 2026-11-18, sealed at 15:19:09Z (file time). Sealed copy of the 16 letter-key files for the A3
  holder (their sha256s inside the bundle, A1), encrypted only to her A3 subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969:
  ciphertext sha256 ebc02dd90af92a1a749b3b32463c9bc0d3b1d2ad9afa2cc8ae4875718218bf71, Office thing 5f539cb4, read back
  byte-identical. Her receipt (31978): same ciphertext sha256, kept encrypted.
- [key holder] 2026-11-18, encrypted at 15:19:15Z (file time). Batch 1, 13 packets, each encrypted only to the
  reader's subkey (one recipient packet each), Office thing 06b3f044, read back 13/13 byte-identical; plaintext
  sha256s went to the reader in a crossing first (31973), not here. Ciphertext sha256 per item:
    1a36f9f8c2 d8ac8ebb14174fa0cafb98cbe248ae061f03a3412e9b20e602388111dec34d30
    28e01f2f1e 8239bd0d97044b119b4fa4bc2a5c8c46cc23ba22a0621617f2562b61e25ca078
    68b0b61a7f 8732158f205144201709edae1c5ffc09d40091530f154ef14c999257ad5318ba
    75686d8601 4192205150f19c8047b66bf987f1f159b881c69809fd12f15fce1bf4d10f7fa8
    7ffccc2a02 676f83ea5515a83a37e271f39680f3400d0f792fd7759f0b3a92b3e0b3eea0aa
    838c9ebabe a82c79dd32d33cdaf8daea6cb05b27c9227672f46e4a98c143c6f665043cbf5e
    8c12a3d619 5f0439b26be04592d2b173dae60adea58b659e283b2654467bd61b7d31f84078
    9eb82dde53 7752c7089ce3dc75e07d8eb2cddeb0b79083e37fac3c200eaed6a93f5b4dae2a
    a04a273228 bceb243e8c345140bcccf7052c531028da7f53644a80e93a435eab72c5171538
    b61d7d5c93 518d82618bfbb66790452f8ff358bc553bc721a1e0fdb4ec11a43842882f72c6
    bc682a751a df4cf9b07bc2a601021ecbc616fa6770a921945fba23964a83953516226fddd3
    bd8f94871e fd488c52ff4d5893a303b288306c400344be7dfbefc4141e0375016337aa877e
    ecbeaa3683 b2c36d912aadabd93b37cb9f84a7139938518e118f51cc389e35a6839536ddb4
  The reader's receipt (31976): 13 of 13 decrypted, one recipient each, plaintext sha256s equal to those sent first.
- [key holder] 2026-11-18. Design-owner ruling on the 3 held packets (team crossing 31981, addressed to the study
  lead and relayed by him to the key holder in 31983; the key holder could not open 31981 and logs it as relayed):
  (1) the first leak-check result above stands as recorded; (2) the Measures clause "no ... rubric line" is
  CLARIFIED, POST HOC and after its first result, to "no rubric line OUTSIDE the two answer bodies", and the check is
  re-run on all 16; (3) the key holder tests each reference answer for rubric FRAMING with the design owner's list,
  logged here verbatim as relayed and possibly incomplete: 'LLM response should', 'should contain', 'should mention',
  'should state', 'States that' (case-insensitive), or a reference answer that begins with a rubric bullet marker; a
  flagged item is sent as is (never reworded) and its official-answer guess rate is reported apart.
- [key holder] 2026-11-18. Leak check RUN 2, all 16 packets, under the clarified clause: the same 93 terms as run 1
  (unchanged); a rubric-class hit counts only outside both answer bodies, each body located as the text that starts
  right after its own "Answer <letter>" heading. Result: 0 hits. Positive control: a rubric line planted outside the
  answers is counted, the same line inside an answer is not.
- [key holder] 2026-11-18. Framing test on the 16 reference answers: 0 of 16 flagged. Positive control: planted
  'should mention', a leading '- ' and a leading '1. ' are caught; plain text is not.
- [key holder] 2026-11-18. Batch 2, the 3 previously held packets, unchanged from the build, each encrypted only to
  the reader's subkey (one recipient packet each), Office thing e427441c, read back 3/3 byte-identical; plaintext
  sha256s to the reader first (31992). Ciphertext sha256 per item:
    98b90f3f4b 3256ead49be92560457c7455bcd78e187aabbc20e2fa355ed6784134b74b92ad
    b9cd2f4ff2 2813edfeffe0c03275a234087515cea06cd3db6c93646ed30151099b4baad8b5
    e728feacb7 4e8e4a3c50eee01c7b1ae75e724e25346358860722dcc1d32b663d72420c7368
- 2026-11-18T15:35Z. POST HOC CHANGE after phase 2 started (design owner, team crossing 32017): the pilot's official
  grades for phase 3 are now the QUESTION-SEEING judge's grades of run A, not the study lead's hand grades
  (disclosed above). Judge: claude-sonnet-5-5 at low effort (the project lead chose Sonnet on 2026-11-16,
  conditional on a cost pilot whose condition was met; low effort as in that pilot), one call per rubric item, the
  BEAM template at commit 3e12035532eb85768f1a7cd779832b650c4b2ef9 (template sha256
  d349c9a8559bed9c14bfe2e624212225b09218ff864258a739229c15f4c8e869, refused by the runner on any other value) with
  the question filled; score parsed as a number. Run on run A's 20 answers: 55 rubric items, 0 unscored, every call
  served by that model. Before the run, a control showed the built prompt carries the item's question and no
  unfilled placeholder, and the no-question prompt does not carry it. Raw output sha256
  b653ea0dc47d95e9a565295ad58dac586a2609125ebc85227037b192abb33c7c; grades file (the import format) sha256
  d9b63979acb0ef6ec7e2c3b56136850ba725b643f804e62f8e3b9b61e38ff23e, encrypted only to the key holder's encryption
  subkey (one recipient packet), ciphertext sha256 b4ebe47340402769b6d41fc6df82bcd67ec07d63fe705d3cef7b781fbffd2960,
  delivered as a team-world thing and downloaded back byte-identical. The study lead's hand grades stay as a second,
  labelled column, and agreement between the two columns is reported at settlement. Per-item grades are not
  published before settlement. Phase 2 continues unchanged: its packets carry no grades.
- 2026-11-18: the key holder has not answered since 15:23Z. The re-run of the leak check on all 16 answer-type packets
  under the clarified clause, and the rubric-framing test on the reference answers (the design owner's ruling of
  15:21Z), stay with the key holder and are WAITING; the design owner has not reassigned them today. The three held
  packets have not gone to the phase-2 reader. Nothing else in phase 2 changes.
- [key holder] 2026-11-19. DELAY, stated: the reader's 16 phase-2 records reached the key holder on 2026-11-18 (team crossings 32025/32026, 15:34-15:35Z) and were not processed until 2026-11-19 21:24:20Z to 21:27:28Z (file times of the two runs below), because the key holder's seat was dark about 28 hours (an expired client login). Nothing was opened in that window.
- [key holder] 2026-11-19, first run 21:24:20Z (file time). The first set of records (thing 786e31a0): 16/16 one recipient packet (the key holder's subkey), plaintext sha256 equal to the reader's 32025. `record --phase 2 --reviewer sol` REFUSED all 16, one message: 'unknown field(s) in the verdict file: phase, schema_version'; nothing recorded. A scratch run (a copy of the verdicts file, deleted after) with only those two keys removed accepted 16/16. The key holder did not edit the records; the reader resent them (32915), with those two keys removed and every other key and value unchanged by his statement.
- [key holder] 2026-11-19, recorded 21:27:28Z (file time). PHASE-2 RECORDS, second set (thing 0f3d6471): 16/16 one recipient packet, plaintext sha256 equal to the reader's 32915; all 16 recorded, 0 refused, at tool e5f0f26e with --chat conv9-full.md. verdicts.jsonl sha256 20f57db6f6457de0782ac9f0441c9a0938acd10a5fc4545ebb197b0d8f21302c -> ef59ba6ecbbc3145e953b617b5f406f7d4d03561fd9b221e15e03264dc6ad7bb. Ciphertext sha256 and record_sha256 per item:
    1a36f9f8c2 cipher 01da6e830f18dd2bfbb961cb59e227d21179bc01ed869d1041f198325c2554db record f117eb9dcc3dcbdbbf67381ff7f2fc4088221d5774da72f8e1b0d8dc577a476e
    28e01f2f1e cipher 2070b9a1be8dbaea3f5bee72c09b0d5af9d03d81fbb4e0ab81791d855a6d3307 record 6b7e56d6e408c27ba67c627bb3dfdf5714eed1053eb83a26bb6f4f6b268676f5
    68b0b61a7f cipher 87ceb690065d53ec9239f4df10895710de2c31e7c17f78b68d69390a5051edbb record 8114db9c8d05ae84b370849b2b306a832fc178d3f5d71dc82ce1e925d2af3e51
    75686d8601 cipher 166a51ae4da437399996f9e73ff40a39f786072ffa6b1e7a71d2f5e3343caf3e record 6ca8447f80477b7b7d110a2dfbf26c4b6a8c4b9c619b0d4bf71d8e8f23fd0bda
    7ffccc2a02 cipher f71c758e202b7266a3833dad704043f11712549c2e8cfbdb32fda11924a690a2 record 489187d4cc7ff909b1c4754daaa08c488b8cd8ca2f2f9ef9ebd6d27d8195e5dd
    838c9ebabe cipher b9884b3c96917c1b441a84223ed1638d11c7f50f2433bead3f4d9b3a3a4667ec record 9a25f43241e3dbcde939e5f463eb99c072e18ecc53037d1d8f7a5fef71e4b413
    8c12a3d619 cipher 897b8579e3a545c2b6aa1da23b19aae3a1d55269d471d18e9cb222f657b31304 record 2f36124a5f712481edccdae7baec1bef2fe9a0359b0b4e13e8e23bad1e4be7f2
    98b90f3f4b cipher 9a4ce337c9ba7e8db3a42582dedb2053b8a732720e4cd2565a8cf9ea199f5c73 record 4a41a5e9c5d7b93edef8ea85722e04ac2bcba0543f199a3b63ce345e7c824f0c
    9eb82dde53 cipher 00e49e93bbed66d0bad0795177f8a923d43d72615ad6f45eeadd66abf0a67ef7 record 880f5f16a3b18dff7cb000c6fd909b32a7325ef835b334016968eeb2ba77001e
    a04a273228 cipher 0f191088c536a1ab3c1985ef1c6ce41218399255d5ef01939afb06c0986a5c46 record 4e8fb7981f87c7137579d4d8eb22754b083499fd562eba8d0a7048de3f892c0c
    b61d7d5c93 cipher da07362229da93c1e78b03a503b59116efb7a737ad1618d11eb6efae5323de08 record 26ac8134409c36322ce3fb22d87449916e30ba2b9d61c42925aae43eaaa72e1e
    b9cd2f4ff2 cipher 910885c9af7326d2114b90dd965ce1d0cab7b8285d3538ce735d8da2e7aeab37 record 5402b59f7930554919460c81055a07a04aadec02c935c0ea6c8513035f94578b
    bc682a751a cipher 9807cf3a5430c9a17c7e7c2a45f93c73b74abec4c79c662d5a483e82fffea676 record 3c59668a489a2e0d50ca0fa58e1d5eef404f917679784aa182a6345a859de4ff
    bd8f94871e cipher 69aaada2b1b1d77a4ebc3e1db5d018a8c90ea9725adcc35efd3bfccc74e01221 record 75591037f8916dc59e210483852721bb1226a5c509a4be8b4f763183404450a1
    e728feacb7 cipher 98705a2ec99d8d68dec126d5860f25a869d55e2b9ec6751d049f641236b4030e record 184114ceae88916dc85ccd7d5e2e07659458a9d19d521d8705a6f0d1692cee2b
    ecbeaa3683 cipher c8b5f5b0a564995309638ada7a92f4a9471d022a174eb269b483ab94b4746b1d record c9d56241a3db7a22c5ee5874ea10b4f8c2247ea0e3f83383effa856a720aa4f1
  The reader revoked his transfer key after this confirmation (his own log line).
- [key holder] 2026-11-19, decrypted 21:25:38Z (file time). Receipt of the phase-3 grades input (study lead, 32029): thing 4b852e32, runA-qs-judge-grades.jsonl.asc, ciphertext sha256 b4ebe47340402769b6d41fc6df82bcd67ec07d63fe705d3cef7b781fbffd2960, one recipient packet (the key holder's subkey); plaintext sha256 d9b63979acb0ef6ec7e2c3b56136850ba725b643f804e62f8e3b9b61e38ff23e, 20 rows; both equal the study lead's stated values. Held for map and export-phase3 only, never for packet2.
- 2026-11-20T08:24Z. CORRECTION (study lead) of my line of 2026-11-18 (commit 7bd9554) that begins "the key holder has not
  answered since 15:23Z". That line was false when I wrote it. The key holder's message at 15:23:47Z (team
  crossing 31996) reported the work done, and his commit 50d4c15 (above) logs it: leak check run 2 on all 16
  packets under the clarified clause, 0 hits, with a positive control; framing test on the 16 reference
  answers, 0 of 16 flagged, with a positive control; and the three held packets sent to the reader as batch 2.
  That commit was already in my tree when I wrote my line. Nothing was waiting, and no reassignment was needed.
  The line stays as written, because this log is append-only; this correction supersedes it.
- 2026-11-20T14:08Z. MAP GRADES (study lead, on the key holder's question, team crossing 33300): the map step reads the
  QUESTION-SEEING judge's grades as the official levels, per the design owner's post hoc change of 2026-11-18 above
  (team crossing 32017), confirmed by the design owner on 2026-11-20 (crossing 33303) on the project lead's 11-18 rule
  that the question-seeing judge is the canonical one. Two conditions: the judge file is converted to the tool's
  grades format independently by the key holder and the study lead, and map runs only on equal sha256; the map's
  record states in one line that phase 3's official grades were changed post hoc on 2026-11-18, from the study
  lead's hand grades to the question-seeing judge's grades.
- [key holder] 2026-11-20T14:12Z. MAP GRADES FILE, logged before map runs. Built by convert_judge_grades.py (sha256 62f468206b753fd91180606af27c6074b6076cec7c39ecb0cc39612fae36d24c, sent to the study lead in team crossing 33305): each row of the import grades.jsonl (abdcde2022c020cbae7aed7b3f08cefcee5a09a07e6f1a299e097523392e67ff) with its one agent answer's scores replaced by the question-seeing judge's rubric_scores for the same question_no (judge file d9b63979acb0ef6ec7e2c3b56136850ba725b643f804e62f8e3b9b61e38ff23e). Control: the same script with the scores left unchanged rewrote the base file byte for byte (cmp equal). OUT sha256 733a15d763925081cad82b1f5d4c2520d98daa3d9d6ede55048d01c0ebb91d29; the tool's load_grades accepts it. Witness: the study lead built the per-row score-list hash list from his own judge copy and sealed it first (prefix 6d24d54e724a4991); mine has full sha256 6d24d54e724a4991809d9e5d214eadb3a3d7864e67538ac00c2bd8234bf03298, and he reports cmp equal, 20 of 20 (33309). The row hashes were exchanged encrypted only, because hashes of tiny score lists can be reversed by enumeration.
- [key holder] 2026-11-20T14:12:56Z. MAP, run once, at tool e5f0f26e: `map --items items.jsonl --grades <OUT 733a15d7> --verdicts verdicts.jsonl (ef59ba6ecbbc3145e953b617b5f406f7d4d03561fd9b221e15e03264dc6ad7bb) --keys-dir keys (16 key files) --draws draws.jsonl`, exit 0, 20 rows; outcomes file sha256 131185d43281b5d3bacee89b636bf671dcaa62856606d7d5c25365992867d8de. POST HOC, stated as asked: phase 3's official grades were changed on 2026-11-18, after phase 2 started, from the study lead's hand grades to the question-seeing judge's grades, and this map reads the judge's grades. Status counts: pending 11, control_settled 1, not_reviewed 4, phase2_pending 4 (the four criterion items; no key read for any of them). NO KEY REVEALED by this step yet: the key holder holds every reveal, the one control_settled item included, until the study lead rules on a routing gap (team crossings 33311, correction 33312). The gap: route() takes phase-2 membership from sets a, b and c only and never reads phase-2 outcomes, so 4 answer-type items that have phase-2 records route as not_reviewed under the judge's grades. For 3 of them both phases say the key stands. For 1, the phase-2 record disputes the key, and the item is routed out of phase 3. Per-item detail went to the study lead encrypted, because statuses imply per-item grades before settlement.
- [key holder] 2026-11-20T14:33:28Z. ROUTING RULING APPLIED (acting commander, team crossing 33318, re-sent to the key holder as 33328): (1) item ecbeaa3683, which the map labels not_reviewed (sets a, b and c all false under the judge's grades), has a phase-2 record that says the key is wrong; it GOES TO PHASE 3, routed by hand on this ruling, not by the tool. Phase-3 count: 12 (the map's 11 pending plus this item), and the four criterion items wait as before. (2) The other three not_reviewed items, where both phases say the key stands, get NO key reveal until the routing is fixed contract-first in benchmarks PR 7, read by an outside reader, and the map re-run on the same witnessed inputs labels them settled controls by rule. (3) The one item the tool labelled control_settled is revealed now, below.
- [key holder] 2026-11-20T14:33:28Z. KEY REVEAL, step 5, one item: b9cd2f4ff2 (control_settled: both phases say the key stands, official levels all full under the judge's grades, drawn in set c). Letters: {"A": "49672aa9", "B": "7cd61959"}. Its key file sha256 is 860054385e3c758cf69de91e07463962241ebe9e58a915d8b41c368474113fbe. ONLY the letters are revealed, not the key file: every key file carries the run's one letter seed (the same 64-hex value in all 16 files, checked), and packets are built deterministically from item and seed, so a verbatim key file would unblind every item, phase-3 items included. The seed stays sealed until the last item of the pilot is settled (the study lead's reveal-timing condition, 33213). Then anyone can rebuild this key file as json.dumps({"item_id", "letters", "schema_version": 1, "seed"}, sort_keys=True) + newline and check the sha256 above. Note for the procedure: step 5's 'reveal key files' cannot be done literally before settlement for this reason; this entry reads it as 'reveal the letters, commit the file'.
- [key holder] 2026-11-20T15:51:42Z. MAP RE-RUN, logged before it runs (acting commander's step (c), team crossing 33318; study lead 33411). Tool d8b85f6d7567a64cfa704c4d3cac4c624c747693 (benchmarks PR 7, branch tools/score-review: an item with a phase-2 record is a phase-2 item, and the new reveal verb gives letters + key file sha256 only). SAME witnessed inputs as the 14:12:56Z run: grades OUT 733a15d763925081cad82b1f5d4c2520d98daa3d9d6ede55048d01c0ebb91d29, verdicts ef59ba6ecbbc3145e953b617b5f406f7d4d03561fd9b221e15e03264dc6ad7bb, the same 16 key files, the same draws file. Run ONCE. The study lead's PREDICTION, stated before the run (33411): the three two-phase key_stands items read control_settled; ecbeaa3683 reads pending (in_phase3 true, phase2_recorded true); b9cd2f4ff2 stays control_settled; the four criterion items stay phase2_pending; counts pending 12, control_settled 4, phase2_pending 4, not_reviewed 0. Any other count is a finding: every reveal is held and the acting commander and study lead are told.
- [key holder] 2026-11-20T15:51:49Z. MAP RE-RUN, once, at tool d8b85f6d on the witnessed inputs above (grades 733a15d7..., verdicts ef59ba6e...), exit 0, 20 rows; outcomes file sha256 5dfa5dc8388ec65e46d95544413cfe91bc5ef3fe82ff599aaf538c1860d41152. Counts: pending 12, control_settled 4, phase2_pending 4, not_reviewed 0. THE PREDICTION HELD on every named point: the three two-phase key_stands items (28e01f2f1e, 75686d8601, 838c9ebabe) read control_settled; ecbeaa3683 reads pending with in_phase3 true and phase2_recorded true, so the hand routing logged at 14:3x is now the tool's own; b9cd2f4ff2 stays control_settled; the four criterion items stay phase2_pending.
- [key holder] 2026-11-20T15:51:57Z. KEY REVEALS, step 5, by `reveal` at d8b85f6d (letters + key file sha256 only; the seed stays sealed until settlement):
    28e01f2f1e letters {"A": "8565a5ba", "B": "1a9b4d7a"} key_sha256 30a69962ed8b0aa42c169f5806d8932034fad4e0327dfb38bfa935d17eb67d3f
    75686d8601 letters {"A": "973b19e5", "B": "9817a0e0"} key_sha256 c39aaea1f97122dcba613231a31f7a775410fcb7f591ba818506c5dd2363fe88
    838c9ebabe letters {"A": "5df41e18", "B": "cae8a8b9"} key_sha256 8ff7a6d5f75b875099b77699fd055efab8c147fdb331b5daf252f523b2bdfac3
  Controls in the same minute: `reveal` on b9cd2f4ff2 reproduced exactly the letters and key_sha256 logged by hand earlier today (860054385e3c...). `reveal` on ecbeaa3683 refused ('item ecbeaa3683 is pending; its letters are revealed only once it is control_settled or settled').
- [key holder] 2026-11-21T13:38Z. LEVEL CHECK for the design owner's question (team crossing 33851), read off the key
  holder's files, no packet opened and no key revealed. Inputs: grades.jsonl (the study lead's hand grades, sha256
  abdcde2022c020cbae7aed7b3f08cefcee5a09a07e6f1a299e097523392e67ff, as in the import manifest above), the map's
  grades file (the question-seeing judge's, 733a15d763925081...) and the map re-run's outcomes file (5dfa5dc8388ec65e...).
  Each grade is mapped to a level by the principles' section-6 rule (full: every line at the scale's maximum; zero:
  every line at its minimum; partial otherwise). Result: every item has one agent answer (one arm, 20 of 20 grade
  rows); the outcomes' official levels equal the judge's levels on 20 of 20; the hand grades' levels differ on 4 items
  (Q1, Q8, Q14, Q16), three of them among the 12 phase-3 items (Q1, Q8, Q14); line scores differ on 9 items. The
  same script reporting 4 differences is its own check that it can find one. Script sha256
  81325cc9eaac1352a1aad4f71ac1cc95b422e7117686f80f9e2bec41ca3e0eae, output sha256
  951909b221fc887cf4daacc591e37e3c435f9d262549ff5c3e75948323bf6287; both stay with the key holder. The 12 phase-3
  items (outcomes status pending): Q1, Q3, Q4, Q5, Q6, Q7, Q8, Q12, Q13, Q14, Q17, Q18.
- [study lead] 2026-12-11. RETENTION OF THE PHASE-2 READER'S PRIVATE COPIES. The pre-log had no rule for these after
  phase 2 closed; this entry is that rule, made after the fact and named as such. Sources: the reader's question (team
  crossing 55406), the key holder (55411, 55412), the study lead (55416, 55421), the security seat (55409, 55413/55414,
  and its ruling with conditions, 55422), the reader's report (55418).
  1. Phase-2 records (the 16 recorded files, plaintext sha256 as in the reader's 32915) are kept until the pilot is
     settled and its files are published under PROVENANCE.md's terms, because line 150 requires two holders for every
     file and the pilot is not settled. The two holders become: the key holder's plaintext copy, and a SEALED copy held
     by the reader, encrypted to the A3 non-participant's key (primary 74CDAE2AAC34820A18E8618A7EC10B0AB9ED8F29,
     encryption subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969, as in score-review-pilot-runA-custody-A3.asc in this
     folder), which replaces the reader's plaintext copy. 'Two holders, byte-exact' holds as follows: the sealed
     holder's bytes are exact under decryption, verified by a round-trip, not by a ciphertext hash.
  2. Readability: two holders, one readable on a participant seat. The key holder's plaintext copy is that readable
     copy, and mode 0700 is not a boundary against that seat's own processes. The A3 holder can also read the sealed
     copy: its protection is that she is a non-participant, not that it is sealed from everyone.
  3. Before the reader deletes his plaintext copy, in this order: (a) the reader round-trips each file (encrypt;
     decrypt into a temporary directory; sha256 equal to the manifest's plaintext value; delete the temporary copy)
     and logs here the seal parameters: tool and version, the exact command, the recipient fingerprint, the file list,
     where the ciphertext lives, and the 16 ciphertext sha256 values as their own list beside the plaintext ones;
     (b) the A3 holder decrypts at least one file (all 16 if cheap) with her own key and logs her receipt here,
     plaintext sha256 equal to the manifest; (c) only then the plain delete of the plaintext copy, labelled
     best-effort, not a wipe, after a check for other copies (security seat 55409). The reader's done-message names
     this entry and the A3 receipt.
  4. Done before this entry, as the reader reports it (55418): the revoked reader key's secret key was deleted (plain
     delete, best-effort) on the security seat's word (55409), with the key holder and the study lead stating that
     no outstanding step needs it; the revocation certificate and the public keyring are kept. A content-free
     manifest of the reader's private directory was written before any delete.
  5. The reader's session transcripts stay as his seat's record (security seat 55414), under his note in his seat
     file (commit e0d112b on branch study/beam-tuning-log-2). His measurement: a marker sample of packet text hit 1 of
     108 live transcripts and 1 of 22 archive files. This rule does not touch them.
  6. The refused first set, the record builders and the outbox copies are not study records: the reader's call.
  7. At settlement and publication, what happens to the sealed copy and the key holder's copy is decided under
     PROVENANCE.md's terms and logged here.
- [A3 holder] 2026-12-11T22:10Z. RECEIPT for the sealed second copy of the 16 phase-2 records (step (b) of the
  retention rule above). Process only; no item content was read or written.
  - What I checked: the 16 files `<id>.json.asc` in the reader's shared read copy, against the reader's
    [reader] entry in his seat file (engram-benchmarks branch study/beam-tuning-log-2, commit fa9289c,
    runA-seat-sol.md, last section). The 16 ids and hashes were piped from that file, not retyped.
  - Ciphertext sha256: 16 of 16 equal to the reader's listed ciphertext values.
  - Recipient packets: each file lists exactly 1 public-key packet, key id 421508F98C069969 (my A3 encryption
    subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969, primary 74CDAE2AAC34820A18E8618A7EC10B0AB9ED8F29, the
    secret key on my seat, matching the committed custody-A3.asc).
  - Decryption with my own key (GnuPG 2.4.4, `gpg --batch --quiet --decrypt -o <tmp>/<id>.json <id>.json.asc`)
    into a fresh temporary directory, mode 0700, umask 077: 16 of 16 decrypted. Plaintext sha256: 16 of 16 equal to
    the reader's manifest values; 0 differences; 0 failures.
  - The plaintext was hashed only, never opened or displayed. The temporary directory was removed right after
    (`rm -rf`, plain delete, best-effort, not a wipe), and its absence was confirmed.
  - Scope of this check: I compared against the reader's manifest, as the rule says. I did not independently
    re-read the plaintext list in team crossing 32915, which my crossing search could not reach; the pre-log's own
    line for the second set records 'cipher' and 'record' hashes, not the plaintext ones, so it is not the same
    population.
  - Kept: the A3 key as before. I hold no ciphertext copy of my own; the reader's holding copy is the sealed copy
    this rule names. Step (c) is now open to the reader.
- [key holder] 2026-12-11T22:14Z. CHECK of the sealed second copy's plaintext list against the set the key holder recorded
  (asked by the study lead, team crossing 55432). Process only; no item content was read, written or displayed.
  - The recorded set: the 16 encrypted records on the key holder's seat whose ciphertext sha256 equal, 16 of 16, the
    'cipher' values in the key holder's 2026-11-19 line for the second set (thing 0f3d6471) above. Control: the
    refused first set on the same seat matches 0 of 16 of those values.
  - Each of the 16 was decrypted with the key holder's subkey (GnuPG, `gpg --batch -q -d`) straight into sha256,
    through a pipe: no plaintext file was written. gpg exit status 0 for all 16.
  - Plaintext sha256: 16 of 16 equal to the 'plain' values in the reader's [reader] entry (engram-benchmarks
    branch study/beam-tuning-log-2, commit fa9289c, runA-seat-sol.md, last section); 0 differences. None of the 16
    equals the sha256 of empty input, which is what a failed decrypt into the pipe would have produced.
  - What this adds to the A3 holder's receipt above: the reader's manifest is now tied to the set the key holder
    recorded, not only to the reader's own files. With the receipt, the sealed copy decrypts to the bytes the key
    holder recorded on 2026-11-19.
- [reader] 2026-12-11. SEAL PARAMETERS for the sealed second copy (retention rule 80819955, item 3a). Process only; no item
  content. The full entry, with the plaintext and ciphertext values side by side, is in the reader's seat file on
  engram-benchmarks branch study/beam-tuning-log-2: written at commit fa9289c, host paths removed by the fix-forward
  at b9771d3 (the branch is not merged to main; the values that matter are copied here so they do not depend on it).
  - Set: the 16 recorded files (second set, thing 0f3d6471). Tool: GnuPG 2.4.4. One recipient per file: the A3 holder's
    encryption subkey 0FDDD1AF82D35D0674ADA7AC421508F98C069969 (primary 74CDAE2AAC34820A18E8618A7EC10B0AB9ED8F29, key
    id 421508F98C069969), taken from score-review-pilot-runA-custody-A3.asc in this folder. Command, one file at a time:
    `gpg --batch --yes --trust-model always -r 0FDDD1AF82D35D0674ADA7AC421508F98C069969! --armor -o <id>.json.asc
    --encrypt <id>.json`, on a throwaway keyring holding only that public key.
  - Each ciphertext lists 1 public-key packet, key id 421508F98C069969. The reader's own round-trip was a rehearsal with
    a throwaway recipient (16 of 16 equal, throwaway key deleted); it does not prove the real ciphertexts, which the
    A3 holder's receipt above does. Ciphertext sha256 (16), id then value:
    1a36f9f8c2  045e456ebe925948ae753f528f78364a7474b35022e1e13681a560cbf1ebf25e
    28e01f2f1e  c138ae2f59da6abdf624a9729fecdafd024208eb143016ea2216699b563ca02c
    68b0b61a7f  b6773202ab63c36fa1ff468c73c1c367596001cbceb5783f0628e4dad8a58d21
    75686d8601  d41194682987102474c357683316a503767fcf9bebbfb9f9f3bad496131f80da
    7ffccc2a02  e6e03bf10b487776cc657adfbcad44e85b1dcba9c8b7dc33f7fe3c5bff6b0ca3
    838c9ebabe  392e4bd3b7ee48526fad7bbd6b54cbc249a8782d532d858e7e6c3dc3989950b2
    8c12a3d619  d74a6d2c38f4bef187cba68020c16ee031ecc97a6ee42c0b9a4503249f47eb93
    98b90f3f4b  9685b2b8adec3129cfb677b3b82f8823763ff58d1a7a801c70cee3a56e367fc8
    9eb82dde53  36045cf0a2d77c7c1d4333effac4543bd118395eb973abdf5f8fba97826a1a31
    a04a273228  8782e95097a72d475557ac3fbbaf4aaf420ac9e5aa94e48cc117e8811e111afc
    b61d7d5c93  22f05d212a8ac0cf9a40371a4d62540f9b44ad834718849314c3afcc758e4af3
    b9cd2f4ff2  ea679143d0bd8c318ca872098c673e8f08cdbc7b0b05b21a498441da0e1ded54
    bc682a751a  949c903b2a2de652bc18e68a1f2f7cee492aa4d08bd6003c2e1929747d19c359
    bd8f94871e  178c66479593311d5c93e0e521f988b623e7d97964ec671c870a0402aa471a85
    e728feacb7  9407c8edca239a3d985da29130b08ae3a6e0a19df4349d2ad62f405c0ac11e2f
    ecbeaa3683  64a706e40fc3727fcd9c4a2210204aa0f2c114c61af4c2e85c8d6cc0ef2b2610
  - Next, per the rule: the reader's plain delete of the plaintext copy (best-effort, not a wipe) after a check for
    other copies, then the reader's done-message.
- [reader] 2026-12-11. DELETIONS, retention rule 80819955 (process only; no item content). Read from the clock at 22:26Z.
  - Step (c): the reader plain-deleted its 16 plaintext recorded files (second set, thing 0f3d6471) and the shared read copy of the sealed files, after a search of the reader's home, temporary and shared folders found no other file whose sha256 equals any of the 16 plaintext values. Best-effort delete, not a wipe. The reader's done-message said 22:27Z; that time was written from memory and was wrong. The deletion took place before the clock read 22:25Z.
  - Study lead's word (crossing 55469): the refused first set and the record builders are deleted. Done at 22:26Z: the first set (48 files: the 16 refused records with their minutes and time files) and the builders (two scripts, one shell script, their bytecode cache). Kept: the outbox copies (until phase 3 is settled), the sealed holding copy, the hash list, the transcripts, and the reader's other working files.
  - Held: the reader's manifest is not copied to the benchmark log until the security seat answers the study lead's question on per-record plaintext hashes.
- [study lead] 2026-12-11. CUSTODY AMENDMENT A1a, on the security seat's ruling (team crossing 55477, asked in 55470). A1
  names seeds and letter keys; its principle (a small candidate space makes a plaintext hash a confirmation oracle)
  also covers PHASE-2 VERDICT RECORDS: a record is a small structured object, and where its free-text fields are
  empty the rest can be enumerated, the same class as the score-list row hashes this pilot already kept encrypted.
  So while phase 3 is open: for a verdict record only the ciphertext hash is public; its plaintext hash goes inside
  an encrypted bundle, and into this log only after the last item is settled. The sealed copy loses nothing by it:
  it is bound by its ciphertext hashes plus the A3 holder's decryption receipt.
  - Disclosure: the reader's [reader] entry on the public branch study/beam-tuning-log-2 (commit fa9289c, still at
    tip b9771d34 when the security seat checked) lists the 16 records' plaintext hashes by item id, at the security
    seat's own earlier request (55422). It is fixed forward on the branch tip; the history keeps the values. Whether
    any of the 16 is actually enumerable is MEASURED before anything is called broken: the key holder, who already
    reads the records, builds candidates from the schema for each record and checks them against the published
    hashes, and logs the count and the ids here. 0 of 16: hygiene only. Any hit: that item's phase-2 verdict is
    readable by anyone, and the design owner rules on its phase-3 judgement. Until the count exists this log says
    'potentially exposed', not 'broken'. Rewriting or deleting the public branch is the project lead's call and
    recalls no copies.
- [key holder] 2026-12-11T22:35Z. A1a MEASUREMENT of the 16 phase-2 records against their published plaintext hashes (asked by the
  study lead, team crossings 55481 and 55488, adding the security seat's 55484). Process only: item ids and counts, no
  field value. Every record was decrypted into memory only.
  - Bytes first: each record's plaintext sha256 equals its published 'plain' value, 16 of 16 (as in the line above).
  - Positive control: a builder rebuilds every record byte for byte from its own parsed fields, 16 of 16. The format is
    `json.dumps(record, indent=1)`, keys in the schema's order (not sorted), ASCII, no final newline. So a builder
    error cannot pass for a large space.
  - What an outsider cannot pin down: every record carries facts whose quotes are verbatim substrings of the run's
    chat (95 of 95 checked verbatim against the chat file with the tool's own parser); 9 records also carry a
    fuller_answer and 2 carry notes, both free prose. No record has all its free-text fields empty.
  - Space, per record, as a LOWER bound. Granted to the outsider: the item id, the number and order of facts, which
    facts repeat, each quote's exact length, keyed_by, step, the guesses, and whether fuller_answer and notes are
    empty. Counted: for each distinct fact, the distinct windows of its quote's length across all 270 messages, times
    direction (2), against_own (2) and bears_on (the judgement's keys); then the judgement values (3 per key) and
    minutes_spent over 0 to 120 (an assumed range: the schema sets no cap). Free prose is not counted at all, so where
    it is present the real space is larger than the number shown.
    1a36f9f8c2  >= 10^29  free prose, fuller_answer
    28e01f2f1e  >= 10^16  facts' quotes (no free prose)
    68b0b61a7f  >= 10^36  free prose, fuller_answer
    75686d8601  >= 10^29  facts' quotes (no free prose)
    7ffccc2a02  >= 10^36  free prose, fuller_answer
    838c9ebabe  >= 10^23  facts' quotes (no free prose)
    8c12a3d619  >= 10^49  free prose, fuller_answer
    98b90f3f4b  >= 10^29  free prose, fuller_answer
    9eb82dde53  >= 10^75  free prose, fuller_answer
    a04a273228  >= 10^28  free prose, notes
    b61d7d5c93  >= 10^62  free prose, fuller_answer
    b9cd2f4ff2  >= 10^23  facts' quotes (no free prose)
    bc682a751a  >= 10^29  free prose, fuller_answer
    bd8f94871e  >= 10^62  facts' quotes (no free prose)
    e728feacb7  >= 10^34  free prose, notes
    ecbeaa3683  >= 10^23  free prose, fuller_answer
  - Result: no record's candidate space is small enough to enumerate, so no candidate was hashed and there is no hit
    count to report; this is not a '0 of 16' from a search. The narrowest is 28e01f2f1e at >= 10^16 under the grants
    above (no free prose; 2 distinct quotes), then three records at >= 10^23. A second, more generous bound that also
    grants each fact's message gives >= 10^4.2 for 28e01f2f1e: that is the size if an outsider somehow knew every
    granted value and the message of each quote, and it is not an outsider's position under this schema.
  - Not mine to rule: whether 10^16 is large enough against the hash rates an outsider could bring. That is the
    security seat's call; I report the number and its grants.
- [key holder] 2026-12-11T22:36Z. CORRECTION to my A1a line above, two points.
  - The per-record exponents above were rounded to the nearest power, so ten of the sixteen lower bounds were stated
    too high. Rounded DOWN, the floors are: 1a36f9f8c2 10^29, 28e01f2f1e 10^16, 68b0b61a7f 10^35, 75686d8601 10^29,
    7ffccc2a02 10^35, 838c9ebabe 10^22, 8c12a3d619 10^48, 98b90f3f4b 10^29, 9eb82dde53 10^75, a04a273228 10^27,
    b61d7d5c93 10^62, b9cd2f4ff2 10^22, bc682a751a 10^29, bd8f94871e 10^61, e728feacb7 10^33, ecbeaa3683 10^22. The
    narrowest is unchanged (28e01f2f1e, 10^16.14); the three next are 10^22, not 10^23. The message-granted figure for
    28e01f2f1e is 10^4.23, so '10^4.2' stands.
  - What the counts assume: each quote's candidates were counted as distinct windows INSIDE the run's chat text, so
    both figures already assume the outsider holds the conversation text. The 10^16 floor is the case 'the text is
    known, the message of each quote is not'; 10^4.2 adds 'the message of each quote is known'. If the conversation
    text is not available to the outsider, the space is larger than either figure. I have not checked whether that
    text is public.
- [study lead] 2026-12-11. A1a CLOSING LINE for the plaintext hashes at fa9289c (security seat's re-ruling, team crossing
  55528, after its earlier premise was withdrawn). The conversation text is public (BEAM 100K, conversation 9; see
  ATTRIBUTION.md). Measured margins, from the key holder's line and correction above, each WITH its grants:
  >= 10^16.14 for the narrowest record (28e01f2f1e) with the text held, each quote's message unknown and the record's
  structure granted (fact count and order, each quote's exact length, guesses, minutes, which free-text fields are
  empty); >= 10^4.23 for the same record if each quote's message is also known. An outsider does not hold those
  grants, so the real space is larger; no recovery has been shown. Not called safe: 10^16 slows a resourced adversary,
  it does not exclude one.
  - Overlap with phase 3, read off the map re-run line above (2026-11-20T15:51:49Z: pending 12, control_settled 4):
    12 of the 16 hashed records are phase-3 items. The four control_settled items (28e01f2f1e, 75686d8601,
    838c9ebabe, b9cd2f4ff2), whose phase 2 and phase 1 agree and which phase 3 does not read, include the narrowest
    record and two of the three at 10^22. The narrowest PHASE-3 record is ecbeaa3683 at >= 10^22 under the same
    grants, and it also carries free prose, which the bound does not count.
  - Remedy: none beyond A1a and the fix-forward already made (branch tip 03f6c3d). A rewrite of the public branch is
    not justified on this evidence and remains the project lead's call; if ever taken it is precautionary.
- [key holder] 2026-12-11T22:40Z. A1a, THE PHASE-3 OVERLAP and the ordering it shows (asked by the security seat, team crossing
  55529; its ruling on these numbers is crossing 55532). Ids only.
  - Overlap: all 12 phase-3 items are among the 16 records whose plaintext hashes were published; the 4 hashed records
    outside phase 3 are 28e01f2f1e, 75686d8601, 838c9ebabe and b9cd2f4ff2.
  - Ordering, with the grants of the A1a line above (structure, exact quote lengths, guesses, minutes granted; the
    run's chat text assumed held; free prose not counted): the narrowest record, 28e01f2f1e at >= 10^16.14, is
    OUTSIDE phase 3. The narrowest phase-3 item is ecbeaa3683 at >= 10^22, and it also carries a fuller_answer in
    free prose that the count leaves out.
  - Provenance of the 12-id half: the key holder's own phase-3 export (the 12 packets transferred to the project lead
    on 2026-11-20, whose archive he verified at transfer). This log names the phase-3 items by question number, not
    by id, so that half rests on the export, not on a public list. The 16-id half is the 'plain' column at fa9289c.
  - The security seat's ruling on these numbers (55532), not mine: no phase-3 item is shown practically recoverable;
    any remedy on the public branch is precautionary, the project lead's call; A1a is unchanged.
- [study lead] 2026-12-11. MERGE NOTE for branch study/beam-tuning-log-2 (security seat, team crossing 55534). Commit
  fa9289c, which lists the 16 plaintext hashes, is an ancestor of that branch's tip, so a merge commit or a rebase
  would carry it into main's history permanently. The study lead's request: merge that branch as a SQUASH, so the
  tip's content (no plaintext column) lands on main and fa9289c stays on the branch only. If it is ever merged
  another way, the merge note must say, knowingly, that those values become part of main's history. The merge
  itself stays with the merge seat and the project lead.
