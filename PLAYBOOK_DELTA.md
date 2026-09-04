# PLAYBOOK_DELTA - EventFinds

*The running list of traps and lessons **this project** earned. It is a delta, not a copy: the
trunk is `F:\RapidForge\MASTER_PLAYBOOK.md` (read section 4 traps before building) and the index of
every lesson on this machine is `F:\RapidForge\docs\PLAYBOOK_INDEX.md` (Tier 1 in ten minutes).
Pointers, never copies - copies fork (proven twice on this machine).*

## 0. Lineage

The reference project's playbook -> LinkedUmp `PLAYBOOK_DELTA.md` -> VisibleGov
`PLAYBOOK_DELTA.md` -> RapidForge `MASTER_PLAYBOOK.md` (the trunk) -> **this file**.

The traps specific to this product's shape live in `F:\RapidForge\modules\event-finder.md` section 6
(twenty-one, every one cited from the reference project and its data path). They are not
repeated here. When one of them bites *here*, or a new one is found, it goes below **with the
failure narrative**, and at the deposit gate it goes back to the module.

## 1. Earned here

### Lesson 1 - verify_deploy crashed instead of reporting on a missing local marker (2026-08-29)

Failure: `pipeline/verify_deploy.py` read each marker file straight off disk with `read_bytes()`
before the corresponding site file existed yet in the build order. A missing local file raised
`FileNotFoundError` and stopped the whole run instead of reporting one row's verdict. Diagnosis:
the reference instrument (copied from the RapidForge `verify-deploy` code candidate) had a verdict
for every origin-side failure (404 -> MISSING, byte mismatch -> STALE) but none for a marker whose
local half does not exist. Rule: any file read used to build a report verdict must be wrapped so
"the input doesn't exist" is itself a verdict, not an exception - fixed here with a `local_bytes()`
helper that returns `None` for a non-file path and a `NO-LOCAL` verdict instead of a crash.

### Lesson 2 - `node --test <directory>` treats a bare directory as a glob on Node 24 (2026-08-29)

Failure: `package.json`'s `"test": "node --test tests/js"` failed with
`Cannot find module 'F:\EventFinds\tests\js'` under Node 24.11.1 - zero tests collected, non-zero
exit, the whole point of the command lost silently until someone read the output. Diagnosis: Node
24 no longer walks a bare directory argument to `--test` as a test-file root the way earlier Node
versions did; it resolves the argument as a module specifier and a directory with no `index.js`
fails to resolve. Rule: pass an explicit quoted glob (`node --test "tests/js/**/*.test.mjs"`), never
a bare directory, and keep the same pattern everywhere the command is repeated (package.json,
README).

### Lesson 3 - A memory index line contradicted the memory file beneath it (2026-08-29)

Failure: the index line in the reference project's notes said its crawler was "(repo, not deployed)";
the note underneath it said LIVE, and `gh run list` confirmed scheduled runs writing rows. Diagnosis: the
index is a convenient surface; the file is closer to the source; the run log is the source - three
layers, each further from the truth than the last, and the outermost one is what gets skimmed.
Rule: read one level deeper than the summary before repeating a status. (Tier-1 rule 5, sighted at
session start.)

### Lesson 4 - "Gates green" did not yet mean the origin serves what the CSV says (2026-08-30)

Failure: a whole-branch review found three gaps that each passed on their own while the end-to-end
claim they exist to prove was never actually checked: `verify_deploy.py`'s `MARKERS` list named 8
of 19 files under `site/`, so an unlisted file could drift at the origin forever undetected; gate G5
proved `site/data/events.json` was merely not gitignored, not that it was committed together with
the CSV it was exported from; no `.gitattributes` meant a fresh clone with `core.autocrlf=true`
would fail gate G3 on line endings alone. Diagnosis: each check verified a necessary but
insufficient condition, and nobody asked whether passing all of them together actually proved the
claim until an adversarial pass did. Rule: when a gate's name promises an end-to-end guarantee (the
origin matches git; the publication is committed with its source), trace the claim to its weakest
link - a hand-maintained list, a check that proves possibility rather than fact, an unwritten
environment assumption - before trusting the gate's green.

### Lesson 5 - A new instrument's first red is as likely to be the instrument (2026-09-03)

During the 2026-09-03 documentation audit, the first check run against PLAYBOOK_DELTA was
`grep -c '^## Lesson '` and it returned **0** for a file holding four lessons - they are `### Lesson N`
under `## 1. Earned here`. Reported as written, that would have been a fabricated defect in this
project's own trail. Two peers hit the same thing the same day from the other direction: RapidForge's
new lessons column flagged ten headings across three repos as malformed and all ten were false, its
fourth new check to do this on a first run; LinkedUmp's new `public_surface.py` reported five failures
of which four were its own ignore-prefix bug.

**Diagnosis.** A new check is written against the format its author imagines rather than the corpus
that exists, so its first disagreement with reality is evidence about the check. The false-positive
form (flagging good input) is the one everyone names; the false-negative form is more dangerous and is
what happened here - a count of zero looks like a clean, quiet fact rather than an accusation, so
nobody interrogates it.

**Rule.** A new instrument's first run is a calibration pass, never findings. Before believing any
result, prove it can produce the other answer: point it at input you know is bad and watch it go red,
and at input you know is good and watch it go green. A zero counts as a red for this purpose. This is
the same discipline as the deferred staleness counter in `TODO.md` - a guard whose passing state has
never been distinguished from a broken one is not yet a guard.

### Lesson 6 - A command that succeeds is not evidence the artifact is right (2026-09-03)

Writing lesson 5, the patch script that inserted it anchored on `### Lesson 4` and prepended, so the
file came out numbered 1, 2, 3, 5, 4. The script exited 0. Every assertion in it passed. The commit
succeeded, the gates stayed green, and the defect was visible only in the printed heading list - which
was in the same output, three lines down. RapidForge shipped the mirror image the same day: a
`| tail -2` on a checker, where the pipeline returned the last command's status and masked a red.

**Diagnosis.** An exit code reports whether a program ran, not whether it did the right thing. A patch
that lands in the wrong place is a complete success by every signal the shell has. The failure is
invisible in exactly the cases where the operation is a write, because writes have no natural output
to read - so nothing prompts the check.

**Rule.** After any scripted edit, print the property that would be wrong if the edit misfired and read
it - the heading order, the row count, the resulting line - and never let the exit code stand in for
it. In a pipeline, check the status of the command that matters rather than the last one. Both
instances happened to sessions that had just written a rule about verification, which is the
uncomfortable part: knowing the rule is not the same as running the check.

### Lesson 7 - A green from a check that could not have gone red is not evidence (2026-09-03)

A peer sent a general test: if a check reads "unless K bad rows, pass", ask what makes a row
ELIGIBLE to be bad, and whether the data contains any such rows at all. Run against the ten gates
here it found FOUR that could not fail - G1 validates rows and there were no rows, G7 checks exported
keys and there were no events, G8 ages published rows and there were none, and G10, built the previous
day against precisely this class of failure, returned a cheerful pass on an empty publication. The
summary line called all of that ALL GATES PASS.

**Worse, three of this repo's own TESTS had pinned the vacuous pass as the contract.** One asserted
that an empty events list passes; two asserted `ok is True` for G10 cases that could not have failed.
They had survived TDD, a per-task review, an eight-finding whole-branch review and a documentation
audit, because every one of those steps read an assertion as EVIDENCE rather than as a CLAIM. A test
assertion is a claim wearing the costume of a verification, which is how it passes four defences that
exist to verify claims.

**Diagnosis.** An untested defect is merely PRESENT; a defect a test asserts is PROTECTED - the next
person to fix it breaks the suite and is told they are wrong by their own tooling. And the failure is
quiet by construction: a red gets argued with, a green gets believed, so nobody audits a pass.

**Rules.** (1) A check whose eligible population is empty must report a third state - not-run - never a
pass, and the summary must not claim full coverage while any check reports it. (2) Reading
`assert x is True`, ask what input would make it False; treat "none" as a finding rather than as
coverage. (3) Expect this in the code written to express the rule: four authors in four repos shipped
this class within a day of naming it, this repo included. Naming a failure mode is not protection
against it, and may be the moment of greatest exposure to it.
