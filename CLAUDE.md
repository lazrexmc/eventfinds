# EventFinds - rule file

A public, curated, filterable map-and-list directory of events, published as committed static
JSON from one CSV. Python 3 stdlib pipeline; vanilla JS ES-module page; vendored Leaflet; no
database, no server, no framework, no build step, no LLM. $0/month. RapidForge **Build 002**,
built 2026-08-29/30 CDT.

**Standard:** this repo follows `F:\RapidForge\docs\PROJECT_STANDARD.md`.

## Read order

1. `README.md` - what it is, the workflow, the `## Live` ladder
2. `TODO.md` -> **RESUME HERE** - the live state; it outranks every other document here
3. `PLAYBOOK_DELTA.md` - what this build cost to learn (Lessons 1-7)
4. `docs/superpowers/specs/2026-08-30-eventfinds-v1-design.md` - the frozen decisions
5. `F:\RapidForge\modules\event-finder.md` - the shape, its 21 traps, and section 7b's record
   of which acceptance checks ran here and in which form
6. `CHATLOG.md` - the trail, if you need the why (questionnaire answers verbatim; every ruling)

## Standing rules (locked)

*Labelled by LEVEL, because the levels are currently tangled. Lance, 2026-09-06: "somehow rapidforge
leaked it's rules into the sub systems when it shouldn't have and I have not had time to clean that
up and separate the rules out that are federal rules at the rapidforge level only and the state
level where each session has it's own rules to govern items." Nothing below is deleted on that
basis - a session does not get to drop a rule by reclassifying it - but the origin of each is now
visible, so the cleanup is a reading rather than an investigation. **[STATE]** is this project's own
and this session governs it. **[FEDERAL]** arrived from `PROJECT_STANDARD.md` and is RapidForge's to
keep or drop. **[OWNER]** is Lance's own global convention and outranks both.*


- **[STATE] The publish gate lives in exactly one place**: `is_published()` in `pipeline/export.py`.
  The page carries no copy; gate G6 fails the build if the gate vocabulary or an inline handler
  reappears in the page.
- **[STATE] No contact columns, anywhere.** The CSV header is a closed 18-column list; gate G7 fails any
  exported key containing contact, email or phone.
- **[STATE] No auto-publish, ever.** A human sets `visibility`; machines only propose. *(Provenance:
  inherited from the reference project's own written constraint, the crawler design spec 9.5,
  not an instruction from Lance. Held because its reasoning is sound and this repo agrees with
  it, which is a different kind of authority - and a weaker one - than an owner directive.)*
- **[FEDERAL, and kept regardless] Failure is not emptiness.** A bad row or unknown town exits 1 naming it and writes nothing;
  a failed page load renders the error box naming the file; zero published rows is an honest
  `event_count: 0`, never a symptom.
- **~~Nothing is shared with the reference project~~ - LIFTED, confirmed by Lance in this
  session 2026-09-06:** *"you can share with other peers."* Sharing across peer repos is permitted:
  rows, schemas, method documents, city tables. **Two limits survive the lift and are this
  project's own, not his:** (a) **no contact columns, ever** - not `contact_name`,
  `contact_email`, `contact_phone`, whatever the source schema calls them; gate G7 enforces it,
  and the reason is consent rather than storage. (b) **Canonical-directory first**: nothing is
  imported wholesale until it is settled which directory is the canonical one, because two public
  directories over one dataset fork at the first re-verification (`event-finder` trap 6.20). Ask;
  do not assume.
  *(Provenance, kept because it explains how this rule got its authority: it was an AGENT DEFAULT -
  questionnaire item 2, "start empty", accepted by Lance's silence rather than chosen - plus a
  boundary RapidForge asserted on its own. A default written into the owner's file and quoted back
  to him had acquired the standing of a directive.)*
- **[STATE] Stdlib only** in the pipeline; the page's only dependency is vendored.
- **[OWNER] Draft-then-apply**: credentialed steps (the Pages dashboard) are Lance's, batched into one
  sitting. An agent never performs them. *(Provenance: Lance's own global conventions - the one
  rule here that is unambiguously his.)*
- **[FEDERAL] Dates and times come from the terminal clock** (`date +'%Y-%m-%d %H:%M %Z'`), never from
  context, and carry their zone. Commit times come from `git log --date=iso`.
- **[FEDERAL] Plain ASCII punctuation in live documents** (standard rule 15); CHATLOG history stays as
  written.
- Commit trailer: `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`. (Commits up to
  the 2026-08-30 14:40 commit carry `Claude Fable 5`, which was the correct trailer when they were made; history
  stays as written.)

## Honest status

**BUILT** (rung one): `python -m pytest -q` 65, `npm test` 10, `python pipeline/checks.py`
0 of 10 gates failed - but 4 report N/A on an empty publication (G1, G7, G8, G10 have nothing to
check until rows are published), so coverage is honestly incomplete until Lance adds events; page
verified in a browser in four states; merged to `master`.
**NOT VIEWABLE**: Cloudflare Pages is not connected. The connect parameters, so no session
reconstructs them: repo `lazrexmc/eventfinds`, production
branch `master`, root directory `site`, build command EMPTY, output directory EMPTY, project
`eventfinds` -> https://eventfinds.pages.dev. After connecting, `python pipeline/verify_deploy.py`
must print ALL DEPLOYED (rung two). `event-finder`'s promotion to proven is HELD at RapidForge
until that check (7.8) runs green here.

## Deviations from the standard (declared, each with its reason)

*These four are the concrete answer to "which federal rules should not reach this project": a
65-test static-site repo with no database, no server and one contributor. Each is declared rather
than silently skipped, which under the standard's own section 3b counts as compliance.*


- **No `verify_claims.py` of the usual kind.** `pipeline/checks.py` is the claim checker: G3
  derives the publication from the source, G5 proves the committed pair is self-consistent, G9
  checks the headers. A second checker would be a second place for the same rules to drift.
- **No RLS probe, no migration ledger.** There is no database; the exporter's filter is the wall
  and gates G2/G4 are its probe.
- **No `AUDIT_LOG.md` yet.** The whole-branch review and its eight findings are in `CHATLOG.md`
  (2026-08-30) with verdicts; the log file is owed at the first post-deploy audit, per the
  standard's next-touch rule.
- **No `REBUILD.md` yet.** Rebuild is currently `git clone` + the README's seven steps; the file
  is owed when there is deployed state a clone does not capture (the Pages project settings).
- **No PII guard.** The repo holds no contact data by construction (see the closed header). If a
  contacts table is ever added, add the guard first.
