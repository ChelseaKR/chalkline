# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Source refresh, 2026-12-19.** The Authorization Sort Table, the leaflet index and the
  nineteen vendored leaflet pages were retrieved again on 2026-12-19; every one of the 21
  files had changed since its last retrieval (2026-08-07 or 2026-08-19). The CTDL schema and
  context were not refreshed: credreg.net now answers automated requests with a bot
  challenge, so the 2026-08-07 copies stay vendored. What moved in the graph:
  - Sort table rows: 553 to 554. Authorizations in those rows: 136 to 137. Modeled: 133 to
    134. Excluded: 3, unchanged. Not subject-coded: 66 to 67.
  - One new authorization, "Adapted Physical Education Specialist Credential" (document
    title `Varies`, code `APEA`), with one newly minted CTID in `data/ctid-ledger.json`.
    The existing "Adapted Physical Education Added Authorization" (`SA7`, `APEA`) now
    carries the Notes text `Previously titled "Added Authorization"`.
  - `ceterms:description`: 53 to 55 licenses (the two rows above).
  - Leaflet prose changed for four existing licenses (CL-380 School Nurse Services, the two
    CL-562 Teacher Librarian Services licenses, CL-909 Emergency Specialist Teaching Permit
    in Early Childhood Education): application steps moved under new "How to Apply"
    headings this project does not classify, the clear School Nurse credential is now
    renewed online, and the CL-909 application is now an online one through the employer.
  - Leaflets attached: 22, unchanged. Subject alignments: 1,014, unchanged. Distinct
    subject codes: 323, unchanged.
  - Every refreshed leaflet page now ends with the site's "Last Updated" stamp. See Fixed
    below: it is not published.

  Counts in the README, PROVENANCE.md and docs/MODELING.md, and the figures the tests bind
  to them, were updated to the build's.
- **filelock 3.32.2 to 4.7.0 and msgpack 1.2.1 to 1.2.4 in `uv.lock`.** `make audit` failed
  on published advisories against both (filelock: CVE-2026-112907 and others, fixed in
  4.3.0; msgpack: CVE-2026-114613, fixed in 1.2.3). Both are development dependencies.

### Added

- **Google Analytics 4 on the published pages, and a privacy page.** Owner decision
  2026-09-17: GA4 on every public site, with privacy copy changed to match.
  `src/chalkline/analytics.py` holds the measurement ID (`GA4_MEASUREMENT_ID`,
  `G-40XD8ZXCGR`) and the loader; `chalkline build` now writes `site/privacy.html` beside
  the page, and both carry the loader and a footer "Opt out of analytics" control
  (localStorage `chalkline:analytics-opt-out`). An empty ID removes all of it. The loader
  does nothing off `chelseakr.github.io` under `/chalkline/`, under Global Privacy Control or
  Do Not Track, or after an opt-out; Google signals and ad personalization are off, and
  Consent Mode v2 denies the ad signals everywhere and analytics storage in the EEA, the UK
  and Switzerland. `tests/test_performance.py` now allows exactly that one inline script,
  matched by its whole text, and its fixed-overhead budget rose by the 3,600 bytes the change
  spends. The README, `docs/METRICS-LEDGER.md` and `docs/RESPONSIBLE-TECH-AUDITS.md` no longer
  say the page runs no script and no analytics. `tests/test_analytics.py` executes the loader
  in Node and deletes each guard as a negative control.
- **ADR 0005: the GitHub Pages site is the publication.** Owner decision 2026-09-18, closing
  issue #65: what `pages.yml` serves at `https://chelseakr.github.io/chalkline/` is
  published on purpose. `docs/IDENTIFIERS.md`, `PROVENANCE.md` and the README no longer
  reason from the premise that nothing has been deployed or published. ADR 0004 and the
  `@id` namespace are unchanged, per-CTID routes are still unbuilt (issue #77), and nothing
  is published to the Credential Registry. `tests/test_subjects.py` now holds every subject
  page to linking the Commission source it quotes, beside the unofficial notice it already
  checked.

### Fixed

- **The site's "Last Updated" stamp was read as a term of six credentials.** On the
  2026-12-19 snapshots every leaflet page ends with a paragraph holding only a
  `<strong>Last Updated:</strong>` label and a `last-modified-timestamp` span, inside the
  article and ahead of the footer `_body` cuts at. It was read as the last paragraph of
  the Period of Validity section, so six `ceterms:renewal` values ended with it: the three
  CL-856 Provisional Internship Permits, the two CL-902 Teaching Permits for Statutory
  Leave, and CL-909. `_body` now removes that paragraph, matched on its markup rather than
  its words, so a paragraph that says "last updated" in prose is kept. The six values now
  end with the Commission's own last line, and nothing else in the graph changed.
  `tests/test_leaflet_pages.py` checks the six, counts exactly 19 stamps across the
  vendored leaflets with none surviving `_body`, keeps a prose "last updated" paragraph,
  and disables the strip as a negative control to show the stamp then comes back. The
  README's per-authorization page weight moves from 1,855 to 1,853 bytes.

- **A verdict dated in the future could never expire.** The verdict file is a cache keyed
  on age, and `_stale` asked two questions of that age when there are three: inside the
  eighty-day expiry, past it, and not usable as an age at all. A row dated after the run
  that read it gives a negative age, which is inside every expiry there will ever be, so
  one run on a machine whose clock was ahead would have frozen that URL's verdict for
  good, carried forward by every later run and never requested again, while `page_note`
  went on describing the file as a run that observed it. Two guards now, at the two places
  each is possible: `links.parse` refuses a row dated after the file's own `checked`
  stamp, which needs no clock and so cannot make a build depend on the day it runs; and
  `_stale` re-requests a row dated after today, which is the only way a file written
  entirely under a wrong clock can be caught. Latent rather than live: no
  `data/link-verdicts.json` has ever been committed, so today `coverage.json` publishes
  `state: not_checked` over 14 distinct URLs, 0 of which have ever been requested.

- **A link check that requested nothing published as a link check of everything.**
  `Verdicts.checked` is the date the verdict *file* was written, and
  `scripts/check_links.py` rewrites it on every run while carrying every verdict younger
  than its eighty-day expiry forward unchanged. The published sentence was built from that
  stamp, so a second quarterly run inside the expiry, which issues zero requests, read
  "A link check run on `<today>` requested each distinct Commission URL once. It observed
  14 reachable". Measured on the committed graph before the fix. The window now comes from
  the rows, which each carry the date they were recorded, and a file whose observations
  span several days says so and says why.
- **A URL the graph publishes and no observation covers is now named on the page.**
  `coverage.json` has counted `urls_without_a_verdict` since the module was written; the
  sentence a reader actually gets left it out, so thirteen observations were published
  under a claim that each of fourteen URLs had been requested. The note now states its own
  coverage, and a verdict file covering none of the addresses the graph publishes today
  refuses to render counts at all rather than reading as five zeroes.

### Added

- **`site/dataset.jsonld`, a dataset descriptor for the three published artifacts.** The
  artifacts were findable only by reading the README. Dataset search engines and open-data
  catalogs harvest schema.org from a page's head and DCAT from a descriptor, so the
  descriptor is written to `site/` and embedded verbatim in `index.html`'s head. Each of
  `credentials.jsonld`, `coverage.json` and `ctdl-validate.json` gets a distribution
  carrying its byte size and its sha256, measured from the bytes at build time.
- **One node, both vocabularies, so the two cannot disagree.** The descriptor is typed as
  both `schema:Dataset` and `dcat:Dataset` and carries both vocabularies' properties on the
  same subject, with DCAT reaching the distributions by `@id` reference rather than as a
  second copy. Two parallel descriptions of one dataset would be two things that can drift
  with nothing to say which one a harvester believed; a test asserts the correspondence
  property by property.
- **The `description` is the unofficial notice in full.** A catalog card is the one surface
  where a stranger meets this project with no page around it, and a card that read as an
  official California credential dataset is the worst outcome this project can produce.
- **`dateModified` is the Commission's retrieval date, never a build clock.** A test walks
  the whole document and fails on anything shaped like a timestamp, and on any number that
  is not a byte size: counts live in `coverage.json`, counted from the graph, and a third
  copy that nothing derives is a figure that goes stale in silence.
- **A descriptor cannot describe fewer artifacts than the site publishes.** Two
  distributions where three files are served is the failure with no symptom: the document
  is well-formed, the digests it does carry are correct, and `chalkline check` holds it to a
  fresh build that also describes two. `dataset.descriptor` refuses a missing artifact and
  `cli._evidence_text` refuses a missing `ctdl-validate.json`.
- **The descriptor is validated against the specifications it names (CQ-49).**
  `scripts/validate_descriptor.py` (`make validate-dataset`, in `make verify` and so in CI)
  reads `site/dataset.jsonld` and the copy embedded in `index.html` as a JSON-LD consumer
  does, with `rdflib`, and checks every class and property against schema.org 30.1, DCAT 3,
  DCMI Metadata Terms and SPDX 2.3, vendored under `data/vocab/` with sidecars and
  PROVENANCE.md rows; schema.org's `domainIncludes` and `rangeIncludes`; DCAT's
  `rdfs:domain`; and literal against resource by `rdfs:range`. Because a JSON-LD processor
  drops a term it cannot expand silently, the statements in the JSON are counted against
  the triples it read. `tests/test_descriptor_validates.py` holds each rule to a negative
  control on the real descriptor, fifteen in all. Its first run found a real defect:
  `dcat:mediaType` was a string, where DCAT 3's range is `dct:MediaType`, a class. It is now
  the IANA registry's IRI for the type; `schema:encodingFormat` keeps the text.

### Changed

- **The repository takes no money, on purpose.** A committed `.github/FUNDING.yml` with every
  key empty overrides the account-wide Ko-fi default, which this repository had inherited
  without any document saying so (owner decision 2026-10-17).

- **The portfolio-standards pin moves from `v3.0.0` to `v3.0.1`.** Upstream's
  `v3.0.1`, released 2026-10-02, is a patch: re-verified freshness stamps, text corrections
  and tooling fixes, with no control, threshold or gate changed. `.standards-version` is the
  only file the move changes; the pin test's docstring now names the new tag, confirmed by
  hand on 2026-10-02 as a signed annotated tag with an immutable GitHub Release whose
  archive matches its `SHA256SUMS` entry.
- **The portfolio-standards pin moves from `v2.0.0` to `v3.0.0`.** Upstream re-verified
  the Code Quality, Quality & Metrics and Responsible-Tech Framework standards, which were
  past their quarterly recheck under `v2.0.0`, and released `v3.0.0` on 2026-10-02. This
  repository vendors the pin alone, not the documents, so `.standards-version` is the only
  file the move changes; `tests/test_standards_pin.py` still checks its shape and its
  docstring now names the new tag and the date the tag was confirmed by hand. The
  release's consumer migration was checked item by item and asked for nothing else here:
  no `continue-on-error` mutes a scanner, no Dockerfile is tracked, the committed and
  hosted `protect-main` ruleset already carry exactly the repository-role admin bypass,
  and `CITATION.cff` already omits `date-released` for the untagged `0.1.0`.
- **The self-containment gate refuses `<script>` by `type` instead of outright.** `script`
  was denied without qualification on the reasoning that an inline script still means the
  page runs code. That is right about JavaScript and wrong about one case: HTML defines a
  `script` whose `type` is not a JavaScript MIME type as an inert **data block**, which is
  how a page carries structured data. The exemption is now named, in the same
  deny-by-default shape `link` and `rel` already used: `application/ld+json` only, no `src`
  at any type, and no bare, empty, `module` or parameterized type. Eight refusal shapes are
  asserted directly rather than inferred from the real page carrying none of them. The GA4
  loader stays the one script that runs code, matched by its whole text.
- **The page's fixed-overhead budget is raised by 6,300 bytes, from 15,600 to 21,900**,
  deliberately and with the measurement in the test's docstring. The embedded descriptor is
  6,282 bytes with its tags, and it is fixed overhead by definition because it does not grow
  when the Commission publishes more rows. The raise is the descriptor's bytes and not one
  more, the same discipline the GA4 raise followed, so the headroom left for everything else
  is what it was (2,958 bytes against a measured 18,942).
- **The accessibility and performance gates now walk the built page, not a re-rendered
  one.** Both fixtures rendered the page from `site.render` with the arguments the test
  happened to have, which produced a page that was nearly the published one. The difference
  was silent and is exactly the kind that matters: the descriptor is supplied by
  `cli._artifacts`, so both gates would have measured a page 6 KB lighter than the file
  actually served.
- **`site/subjects/`, the inverse view: which credentials authorize a subject.** The
  published page is organized by authorization, which answers what a credential authorizes.
  An assignment clerk asks the other question, and the Commission does not publish it in
  that shape. The build now writes one page per subject code, 323 of them, plus an index
  and a page for the authorizations the Commission publishes `NONE` against. Each subject
  page lists every modeled authorization the graph aligns to that code, reproduces the
  Commission's row notes as published, and, where the alignment arrived through a followed
  cross-reference, says so and names the credential whose rows supplied it.
- **Nothing on them is inferred, and nothing is composed.** A subject appears against an
  authorization only where a published row or a followable cross-reference puts it there.
  No page states which assignments a credential permits, which is a judgment rather than a
  quotation; `tests/test_subjects.py` refuses that wording on every page. A row with no note
  says the Commission published none, rather than rendering an empty space that reads as
  one.
- **A published `NONE` and an unpublished scope are kept apart.** The 66 authorizations the
  Commission marks `NONE` get a page of their own, and it says in terms that they are not
  the authorizations whose scope this project could not read, which are excluded and listed
  with their reasons on the main page. Reading that page off an empty subject list rather
  than off the published flag changes nothing at all on today's catalog, which is why the
  test for it is a constructed case rather than a control applied to the real data.
- **A code carrying two published names keeps both.** The sort table spells `THTR` as both
  `Theater` and `Introductory Theater`; choosing between them would be this project deciding
  which of the Commission's strings is the real one. `coverage.json` counts how many codes
  are in that state.
- **`coverage.json` gains a counted `subjects` block**, derived from the same catalog the
  pages are rendered from, so the statement and the pages cannot disagree. Its figures
  cross-check against ones already published: `alignments` equals the
  `ceterms:CredentialAlignmentObject` count, and
  `alignments_reached_by_cross_reference` equals
  `subject_alignments_from_a_cross_reference`.
- **A subject code that cannot be a filename stops the build**, named rather than
  sanitized. A path assembled from source data is a path the Commission decides; publishing
  a page under a name it never used would be worse than refusing.
- **The two gates that cover the published page now cover the new page class too.**
  `tests/test_accessibility.py` runs all nine conditions over the index, the
  not-subject-coded page and three subject pages chosen by shape, with a breakage control
  for every check, and records which checks have nothing to look at on which page class in
  both directions rather than letting a `> 0` pass over a page that has no subject for it.
  `tests/test_performance.py` gives the pages their own weight formula, held against the
  heaviest page rather than the mean, because averaged over 323 pages one page that grew by
  ten kilobytes would move the figure by thirty bytes.
- **`chalkline export`, and the graph as RDF.** `credentials.jsonld` is JSON-LD, and
  JSON-LD is only RDF once a processor has read it against a context. The verb runs the
  committed graph through `pyld` 3.3.0 -- a JSON-LD 1.1 processor written elsewhere, on the
  same reasoning that brought in `ctdl-validate` -- and writes 10,008 triples as
  `site/credentials.nq` and `site/credentials.ttl`, with `site/rdf.json` recording the
  triple count, the count per predicate, and which checks ran. `make rdf` fails when those
  three are not what a fresh export produces.
- **Offline, and measured rather than asserted.** pyld installs a `requests`-backed document
  loader as its default at import time, so left alone the serialization would describe
  whatever `credreg.net` served that minute. The module replaces it with a loader that
  serves the vendored context for that one URL and refuses every other, installed globally as
  well as passed per call, and `tests/test_rdf.py` runs the whole pipeline with
  `socket.socket.connect` replaced by a raise. README.md and PROVENANCE.md both say so: the
  scan that asserts no module here imports a networking library still passes and is still
  true, and what it cannot see is what a dependency imports.
- **Canonical, not sorted.** 9,153 of the 10,008 triples name a blank node, so sorted output
  would be stably *ordered* and not stable. The N-Quads are the URDNA2015 canonical form,
  which derives each blank node's label from the graph. Measured: the same SHA-256 under two
  `PYTHONHASHSEED` values. The Turtle is written here rather than by rdflib for the same
  reason -- rdflib inlines blank nodes in dictionary order, and the same graph under two hash
  seeds gave the same byte length and two different digests. rdflib is a test-only dependency
  and is used as the independent parser that says the Turtle denotes the same graph.
- **The round-trip is a comparison of graphs, not of JSON.** Expanding and re-compacting the
  document differs textually on all 134 entities and always will: expansion lowercases
  `en-US` to `en-us` as the JSON-LD API requires, and compaction collapses single-element
  arrays. The check compares canonical quad sets instead, which is what "the same graph"
  means.
- **Both shapes of undeclared term, including the one expansion cannot see.** A bare key the
  context does not define is dropped on expansion in silence. A prefixed one --
  `ceterms:notARealProperty` -- is not dropped: the context declares `ceterms` as a prefix,
  so the processor resolves the compact IRI whether or not the term exists, and the triple
  count rises. A round-trip gate alone passes that. Property keys are checked against the
  context directly, `export` refuses to write anything when one is missing, and there is a
  control test for each shape. Classes are not checked there, because the vendored context
  declares 609 properties and no classes at all; they are checked against the vendored
  schema, where they always were.
- **One reviewed allowance, with its reason attached.** The top-level `comment` key is
  undeclared on purpose. Removing it leaves the canonical N-Quads byte-identical, so it
  carries no triple, and a test asserts exactly that -- the allowance cannot outlive its
  reason.
- **`make check-links`, and the difference between "checked and fine" and "never
  checked".** The graph publishes 1,205 references to 14 distinct `www.ctc.ca.gov`
  URLs, and the Commission moves pages. `scripts/check_links.py` requests each distinct
  URL once, by hand, and records `alive`, `redirected on-site`, `redirected off-site`,
  `unreachable` or `indeterminate` into `data/link-verdicts.json`. There is no verdict
  file in this repository yet, and with none the page and `coverage.json` say every URL
  is published as filed and that none has been requested. They never say "0
  unreachable", because that would be a different statement and not a true one.
- **A verdict annotates and never rewrites.** `credentials.jsonld` is byte-identical
  with and without a verdict file, and a test asserts it: the address the Commission
  publishes stays the address this project publishes, so a redirect is recorded beside
  the URL rather than followed into the graph.
- **Every sentence is about one run.** "This run could not reach it" is supportable from
  one request; "the Commission's page is gone" is not, and `indeterminate` exists so a
  response this project could not interpret is filed as uninterpreted. A wording test
  refuses the second kind of sentence.
- **A third file that opens a socket, named in both documents that describe the network
  posture.** `tests/test_provenance.py` holds `OPENS_A_SOCKET` to exactly the set
  README.md and PROVENANCE.md name, so the checker could not be added without both
  documents being updated with it. There is deliberately no `chalkline check-links`
  verb: the package scan fails any module under `src/chalkline/` that imports a
  networking library, `subprocess` included, so a verb would have had to break the scan
  that makes the README's claim checkable.

- **`chalkline authorizes --code R1E --document TC1 --subject BSS`.** The 1,014 subject
  alignments exist to answer one question, and answering it meant reading a 553-row table
  or the JSON-LD by hand. The verb answers it for one authorization and one subject, from
  the committed graph, printing the rows that support the answer and, where the scope was
  resolved by cross-reference, the chain to the credential that supplied it. `--json` for
  scripts.
- **Seven answers behind three exit codes, because "no" is the rare one.** `0` yes, `1`
  no, and `2` for every case where the published record does not answer the question:
  `not_subject_coded` (66 of the 133 modeled authorizations publish no subject codes at
  all, and that is not a denial), `not_modeled` (one of the three recorded exclusions,
  printed with its reason, because a gap in this project is not a fact about the
  Commission), `unknown_authorization`, `unknown_subject`, and `ambiguous`. Each has a
  test, and each was checked by breaking the rule and watching the test fail.
- **`--document` and `--title` are two flags because they are two columns.** The sort
  table publishes Document Title as codes (`TC1`, `TPSL`) and the Authorization Title as
  prose. One Authorization Code appears on six documents, so the command refuses and
  lists them rather than answering for whichever it saw first. A test asserts `--document`
  does not quietly also match the title.
- **Two sources, and the difference between them is reported.** The default is
  `site/credentials.jsonld`, the artifact this project publishes; `--from-sources`
  re-derives the catalog from the vendored table. A test holds them to the same answer for
  every authorization the graph carries, across more than two hundred comparisons. They
  cannot agree on two things, and the output says which: the graph publishes neither the
  exclusions nor the cross-reference chain, so from the graph alone an excluded
  authorization is indistinguishable from one that was never published, and the
  `unknown_authorization` answer names `--from-sources` as the way to tell them apart.
- **A source that cannot be read is refused.** Missing, empty, unparseable, no `@graph`
  array, or a graph with no `ceterms:License` node: each raises rather than yielding an
  empty source, because every query against an empty source answers "unknown", which is
  not the same as an empty answer.

### Added

- `tests/test_release_claims.py`, which holds the declared version to the tag that
  would make it true. `pyproject.toml` declares `0.1.0` and this repository has never
  been tagged, so `0.1.0` is a number a reader can install nothing with. Being
  pre-release is not the defect; publishing the number in silence is, and it is a
  portfolio-wide one: twenty public repositories were measured in that shape on
  2026-09-06. The test reads `git tag --list` and sorts the declared version into one
  of two states. With no tags it passes only while the README says so where a reader
  arrives, in the `**Status:**` line or the `Release & Versioning` row, in a sentence
  that names the declared version; that naming is what stops the disclosure surviving
  the version it describes. With tags present and none naming the declared version it
  fails, reporting both the declared version and the newest tag.

  The failing branch is not reachable from this repository today, so it is driven from
  synthetic input on every run, alongside a positive control so the rule cannot pass by
  never passing, and a sabotage of the real README that asserts the substitution landed
  before reading the result. The tag read is refused outright from a shallow or
  `--no-tags` checkout, because an empty tag list from a checkout that was never given
  tags is the vacuous pass the whole file exists to prevent; `ci.yml` checks the test
  job out with `fetch-depth: 0` for that reason.

  `CITATION.cff` gains the `version` it did not carry, bound to `pyproject.toml` by the
  same test, and its absent `date-released` is now bound in both directions to a tag
  naming the declared version rather than resting on a comment.

### Fixed

- `README.md`, `PROVENANCE.md` and `scripts/fetch_sources.py`'s own docstring each said
  `fetch_sources.py` is "the only code in this repository that opens a socket", and
  `PROVENANCE.md` added "Tests and CI are hermetic". `scripts/verify_live_site.py` has
  opened HTTPS connections since `cf3c7f5` (2026-08-29) and
  `.github/workflows/live-integrity.yml` has run it unattended on a daily cron ever since,
  so a reader auditing this repository's network posture was told it makes no unattended
  outbound requests when it makes one a day. The CI half was contradicted by the README two
  hundred lines further down, which already described `make audit` as "the one step in it
  that reaches the network".

  Nothing caught it because the test the prose cited as its evidence proves a narrower
  claim than the prose made: `test_no_module_in_the_package_opens_a_socket` scans
  `src/chalkline/` and the documents made a claim about the repository. Both documents now
  name both scripts and separate the tests (hermetic, enforced) from CI (not: `make audit`
  reaches the PyPI advisory API, and the sentinel fetches the published page). The
  reasoning that had only ever been written inside `live-integrity.yml` -- that it reads
  the network deliberately, lives in its own workflow, and is not a required check because
  it grades a deployment rather than a commit -- is now visible to a reader who never opens
  a workflow file.

  `tests/test_provenance.py` gained the repository-wide check the repository-wide claim
  always needed: the set of files that import something which opens a connection has to be
  exactly those two, and both have to be named in both documents. The package scan treats
  `subprocess` as network-reaching on purpose, so the wider scan excludes the delegating
  imports by name, with a control asserting it still separates opening from delegating.

- `scripts/verify_live_site.py` documented `make live-check`, a target that had never
  existed: `git log --all -S'live-check' -- Makefile` returns nothing, and the string
  appeared only in that docstring. The docstring is also the `--help` text
  (`description=__doc__`), so every reader who asked the script how to run it was handed a
  command that fails, reflowed by argparse's default formatter into one paragraph
  mid-sentence. The `Makefile` now defines `live-check` and lists it in `.PHONY`, the
  README's command block names it, and the parser uses
  `argparse.RawDescriptionHelpFormatter` so the usage block survives as a usage block.

- `docs/MODELING.md` published `ceterms:description` on "51 of 133" authorizations and
  `PROVENANCE.md` published its complement as "82 of 133", where the build emits 53 and
  133 - 53 is 80. `README.md` published the same figure correctly, because
  `tests/test_documented_counts.py` binds the README's table row to the coverage statement
  and nothing bound these two. Both went wrong in `0647243` (2026-08-19), which matched five
  more leaflets and took the count from 51 to 53; the bound row moved and the unbound ones
  did not. That is CONTRIBUTING.md rule 5 ("counts are counted") failing in the two
  documents the README sends a reader to for exactly this material.

  Both numbers are corrected, and both documents are now read by a test. The existing
  bindings could not reach them: `documented()` reads a `| label | value |` row and these
  figures sit mid-sentence, and `prose()` deletes every line beginning with `|`, so the two
  in table cells would have vanished before any scan saw them. `DOCUMENT_CLAIMS` binds each
  sentence to a coverage-statement figure, deriving the complements rather than retyping
  them, and a denominator scan fails on any `N of M` in either document that no claim
  covers. Before this, `git grep -n 'docs/' -- tests` returned nothing at all: no test in
  the repository read anything under `docs/`.

- The distribution name in `pyproject.toml` was `chalkline`, which is taken on PyPI by an
  unrelated project: `chalkline` 0.1.0, "Universal agent context tracking. Know what codebase
  the agent is working in.", by Andrew Park (<https://github.com/aardpark/trace>). Nothing in
  this repository has ever been published to PyPI and nothing here told a reader to
  `pip install chalkline` -- the Quickstart is `uv sync` and `uv run chalkline build` -- so
  this was a latent defect rather than a live one. It was one README line away from being
  live, and that line is exactly the defect that shipped in a sibling repository, whose
  README instructed readers to `pipx install sprout` and so handed them a stranger's code on
  a name collision nobody had checked. The distribution is now `chalkline-ctdl`, verified
  free (HTTP 404 from the PyPI JSON API on 2026-09-01), following the same descriptive-suffix
  pattern the portfolio already uses for this collision class (`gauntlet-evals`,
  `cairn-assistant`, `nearmiss-safety`, `plumbline-eval`).

  The *import* package stays `src/chalkline/`, and the console script stays `chalkline`. A
  distribution name and an import name are allowed to differ, and here they should: the
  import path is load-bearing in roughly forty places -- module docstrings, ADRs,
  `PROVENANCE.md`'s hashed vendored-file table, the wheel `force-include` paths, and every
  `chalkline check` in the prose -- none of which is a package reference a reader could
  mistake for the stranger's project. Renaming them would be a large diff that fixes nothing.
  Only `uv.lock`'s root entry moved with the metadata.

- The rename surfaced a second, live consequence of the same collision: `make audit` was
  reporting on the stranger's package. `pip-audit --strict` audited the installed
  environment, which includes this project's own editable distribution, and pip-audit
  resolves a distribution by asking PyPI about its name and version. `chalkline 0.1.0`
  existed there -- the stranger's, at coincidentally the same version -- so the lookup
  succeeded and the gate was quietly asking "does Andrew Park's agent-context tracker have
  advisories?" every time it ran. It was green because that question happens to have the
  answer "no", not because it was the right question. `make audit` now audits the locked
  third-party set exported from `uv.lock` with `--no-emit-project`, hashes included
  (`--require-hashes`), so the project's own unpublished distribution is not looked up at
  all and every dependency still fails closed under `--strict`. 41 dependencies are audited.

- `live-integrity.yml` was left on `astral-sh/setup-uv` v9.0.0 by #34, which bumped
  `ci.yml` and `pages.yml` to v10.0.1. The sentinel workflow did not exist when
  Dependabot opened that PR, so it was created against the old pin and the two never met.
  All four jobs now install uv the same way, which is the point of pinning at all: a
  sentinel that says the served site disagrees with the build is worth less if it can
  disagree because it built with a different tool. `tests/test_workflow_pins.py` is what
  keeps the four in step: it fails when one action carries two pins across the workflow
  files, fails when any `uses:` is not a full 40-character SHA (which would otherwise be
  invisible to the first check), and asserts its own denominator so a pass is about the
  workflows rather than about a scan that read nothing.

- The leaflet parser's "moved to another document" rule fired on headings that were still
  about the leaflet's own subject, and silently dropped real requirements and renewal terms
  from licenses already published in `site/credentials.jsonld`. Reading stopped at the first
  unclassified heading containing "credential", "permit", "certificate", "certification" or
  "authorization", which is a purely lexical test and cannot tell a second Commission
  document from an aside, an add-on or an alternate pathway. Fourteen of the nineteen
  vendored pages stopped early and twelve stopped before a heading `classify()` recognizes.
  The three Speech-Language Pathology Services Credential licenses carried no
  `ceterms:requires` at all, because `cl-879` ended at "Special Class Authorization" and its
  own four "Requirements for ..." sections sat behind that; both Teaching Permit for
  Statutory Leave entries lost their period of validity to "TPSL Authorizations", which is
  an overview of what that same permit's variants authorize; `cl-562` ended at an alternate
  route to the same Teacher Librarian Services Credential; `cl-537` ended at its own title
  and published nothing at all. Issue #36.

  The Commission's own outline decides it now. A heading naming a document that has
  sub-headings under it is a second document with a structure of its own, and the page ends
  there; one with no sub-headings is a stretch of prose inside the outline being described,
  so it is set aside -- its own prose is still never read, because this module cannot say
  whose it is -- and reading resumes at the next heading. `cl-380`, the page the rule exists
  for, stops exactly where it always did: the Commission gave the Special Teaching
  Authorization in Health its own requirements section, and the "Term of the Credential"
  that page closes on reads "Qualified applicants will receive a Clear Health Services
  Credential issued for five calendar years", which is not the School Nurse Services
  Credential the leaflet is titled for. Six pages stop now.

  The repeat-heading stop was narrowed to classified headings in the same change, because
  leaflets reuse unclassified sub-headings on purpose: `cl-529` heads the out-of-state
  paragraph under each of three specializations "Out-of-State Applicants", and the second one
  ended the page one heading before its "Period Of Validity".

  The graph gains what was being dropped: `ceterms:requires` on 18 authorizations rather than
  15, `ceterms:renewal` on 12 rather than 9, and 57 `ceterms:ConditionProfile` nodes rather
  than 36. `site/`, the README and PROVENANCE.md figures are rebuilt to match, and
  `tests/test_documented_counts.py` is what caught each one that was not. The page carries
  the extra conditions too, at 1,868 bytes per authorization against 1,717: the weight budget
  is not raised for it, because a page carrying more of what the Commission published is the
  budget's formula working rather than a reason to move it.

### Added

- `docs/RESPONSIBLE-TECH-AUDITS.md` and `docs/METRICS-LEDGER.md`, the two artifacts the
  README's Standards Conformance table admitted were missing. Neither closes a measurement
  gap: every refusal in the audit and every AUTO row in the ledger was already stated
  somewhere and already enforced. What did not exist was the one place a reader could see the
  whole of either, including the parts that are empty. The audit gives each letter A to F an
  applies or N/A call with its reason, marks every commitment AUTO or REVIEW, names the
  residual risks with who they land on, and records two rows as open rather than met: the
  accessibility screen-reader walkthrough, and the internationalization catalog. The ledger
  names each metric with its target, its mechanism, and its gate type, and it declares the
  N/A rows (latency budgets, observability, AI evaluation, retention) rather than omitting
  them, because a silent skip and a considered exemption look identical from outside.

  The ledger publishes no measured values, on purpose: `CONTRIBUTING.md` rule 5 forbids
  writing a total into prose that nothing recomputes, and a ledger quoting its own test count
  would be the largest violation of that rule in the repository. It quotes exactly one
  number, the 97% coverage floor, and `tests/test_documented_floors.py` now reads that file
  alongside `README.md` and `CONTRIBUTING.md` when it checks the floor against
  `pyproject.toml`'s `fail_under`, so the one figure it does state cannot drift and the
  ledger cannot quietly stop stating it.

- `docs/I18N.md`, the internationalization scope declaration. It is written before any
  catalog on purpose, because the boundary is the hard part here and the setup is not: the
  entire input is one state agency's English-language publications, and the names in it are
  the names a person has to use to look a credential up. It splits the page's strings three
  ways. This project's own words are translatable and are enumerated by where they live.
  The Commission's words are never translated, in any edition, because a translated
  credential name is a name the Commission does not use, no reader can look up, and the
  character-for-character equalities every leaflet attachment rests on would no longer find.
  The third kind is the part that is not solved: exclusion reasons, match rules and refusal
  reasons are this project's prose, so they are translatable by that rule, but they are
  written by the modeling layer and travel in `credentials.jsonld` and `coverage.json` as
  data, so translating them where they are written would give each language its own artifact
  and make `chalkline check` a check per language. That is recorded as open rather than
  decided. The README's Internationalization row is updated to cite the declaration and to
  keep saying, accurately, that the catalog and the parity check are still not built.

- `LeafletPage.set_aside` and `Attachment.set_aside`, with
  `authorizations_whose_leaflet_set_a_subject_aside` and
  `headings_set_aside_as_another_subject` in `site/coverage.json`. The stop and the aside are
  two judgments of different strength and they are published separately: a wrong stop costs
  a page and a wrong aside costs a paragraph, so every set-aside heading is listed with a
  count rather than summarized, and a reader can check each call. The two stop counts fell
  from 16 and 15 to 6 and 6 with the fix above, which is less dropped rather than less
  disclosed.

- The committed ruleset was a lockout waiting to be re-applied.
  `.github/rulesets/main.json` declared `"bypass_actors": []`, and
  `.github/rulesets/README.md` documents applying it with
  `gh api repos/ChelseaKR/chalkline/rulesets -X POST --input .github/rulesets/main.json`,
  so following this repository's own instructions would have stripped the
  owner's standing bypass off live ruleset `21156701` and left her unable to
  merge, push, or delete the ruleset blocking her. GitHub answers that apply
  with 201 like any other, so nothing would have warned. The file now carries
  the one actor the live ruleset carries,
  `{"actor_id": 5, "actor_type": "RepositoryRole", "bypass_mode": "always"}`,
  and every other field was already equal, checked field by field against the
  API on 2026-08-29. `bypass_mode` is `always` rather than the `pull_request`
  CI-CD-STANDARD asks for at CICD-15, because a bypass that only works inside a
  pull request is no use when the pull request is the thing that is wedged. The
  ruleset README and the `ci.yml` header both said the file was stale and
  warned against re-applying it; both now say what the file carries, and the
  README keeps the reversed instruction visible rather than deleting it. The
  live posture change of 2026-08-26 is still unrecorded here, and stays the
  owner's to write.

### Added

- `tests/test_ruleset.py`, so the empty list cannot come back quietly. Nothing
  in `src/` or `tests/` read the committed ruleset before this, which is why it
  could disagree with the live one for three days. `lockout_risk()` is a pure
  function of a parsed document and is run against the five shapes that lose
  the bypass -- an empty list, no key at all, a value that is not a list, a
  different actor, and the right actor carrying `bypass_mode: pull_request` --
  plus a positive control, so a pass is a statement about the file rather than
  about a check that refuses everything. The loader fails on a missing or
  unparseable file rather than reading an absent subject as nothing wrong: a
  malformed file still contains the string `bypass_actors`, so the parse is
  what catches it and a grep would not. A last test fails if the ruleset README
  stops naming the actor the file carries, because the prose is what a person
  follows when the two disagree.

### Added

- The prose style rule is now a gate. CONTRIBUTING.md has said "No em dashes" for as long as
  it has existed and nothing checked it, so the repository held 32 of them: 16 in README.md,
  9 in CHANGELOG.md, 3 in PROVENANCE.md, 2 in `.github/dependabot.yml` and one each in a
  `sort_table` docstring and a `test_sort_table` docstring. All 32 are rewritten here without
  changing what any of them says. `make no-dashes` runs inside `make verify`, which CI runs
  byte for byte. It keeps `git grep`'s three exit statuses apart, so a gate that could not run
  fails rather than announcing success. `data/source/`, the generated `site/` and the vendored
  CTDL schema are outside it, because they are transcribed or produced rather than written:
  `data/source/leaflets/cl-562.html` does contain an em dash, and editing the Commission's own
  page would make the snapshot a paraphrase and break the sha256 PROVENANCE.md publishes for
  it. En dashes are not checked, because CONTRIBUTING.md does not ban them.

- The page says what it is, and where it is. `site/index.html` carried a title
  and nothing else: no `<meta name="description">`, no canonical, no Open Graph,
  no Twitter card. It now carries all of them, built from one `TITLE` and one
  `DESCRIPTION` constant so the share card cannot describe the page differently
  from the page. The description keeps the word "unofficial" and states no
  figure: the page counts its own tallies from the catalog at build time, and a
  number in a meta tag would be a copy nothing derives. GitHub Pages serves this
  repository at a path on an origin five sibling projects publish under, and
  `https://chelseakr.github.io/` is itself a 404, so every absolute
  self-reference carries `/chalkline/`. `tests/test_site.py` fails on a
  canonical naming the bare origin, on a description that drops "unofficial" or
  quotes a figure, and on any root-relative `href`, `src` or `content`.

### Fixed

- The README published tool floors a release behind the ones `pyproject.toml` pins. The Code
  Quality row said "ruff >= 0.16.2, mypy >= 2.3.0" while the pins read `ruff>=0.16.4` and
  `mypy>=2.3.1`. That is drift with a motor behind it: Dependabot raises the floor in
  `pyproject.toml`, the merged PR touches no prose, and the sentence describing the pins falls
  one release further behind on every bump. `tests/test_documented_counts.py` could never have
  caught it, and correctly so: its figure regex excludes version strings, dates and leaflet
  codes by design, because none of those is a count of anything the build emits. That
  exclusion is untouched. `tests/test_documented_floors.py` reads the floors out of
  `pyproject.toml` instead, which is where they come from, and holds the Python, ruff, mypy
  and complexity floors and the 97% coverage floor (stated in two README rows and in
  CONTRIBUTING.md) to what is actually pinned. It carries the same doctored-copy control the
  counts module uses, so a passing run is a statement about the floors rather than about the
  check being unable to fail.

- The README's prose quoted the build and nothing recomputed it. `tests/test_documented_counts.py`
  bound every numeric row of the README and PROVENANCE tables, and its own docstring opened
  "The numbers in the prose are the numbers the build produces", but the prose around those
  tables was never in scope. Eight prose figures were replaced at once with plainly wrong
  values (999 authorizations, 888 leaflets, 555 entities) and all 298 tests passed. One of
  the eight was already wrong: the Status line read "19 vendored credential leaflets extend
  22 of them with descriptions, requirements, or renewal terms", where 22 is the number of
  authorizations linked to a leaflet and 18 is the number carrying anything read from one,
  the other four being those whose leaflet page this project refuses to read on identity.
  That same sentence was hand-corrected once before, on 2026-08-21, from a figure that had
  been stale since 2026-08-08. It is now bound rather than corrected again.

### Added

- Fifteen README sentences that quote a counted figure are bound to a freshly counted
  coverage statement, in both directions. A claim whose sentence is reworded fails instead of
  silently checking nothing; a new prose figure standing beside a counted noun fails until it
  is bound or named in `NOT_A_BUILD_FIGURE` with the reason the build cannot produce it; and
  four doctored-figure controls run the claims over an altered copy of the prose so a green
  run is a statement about the figures rather than about the check being unable to fail.
  Figures spelled as English words ("Ten leaflet pages were read; eighteen authorizations
  carry prose from one") are read as figures, which is four of the leaflet totals a reader
  meets.
- `tests/test_performance.py`. Two claims this repository made in prose and checked nowhere.
  `chalkline.site`'s docstring says "No external stylesheet, script, font, or image: the page
  is one file and works offline", and the README's Performance row said a budget was not yet
  enforced. Self-containment is now asserted against the rendered page (no script, link, img,
  iframe, object, embed, media or track element, and no `@import` or `url()` in the inline
  stylesheet), which is also what makes the Observability row's "no analytics on the published
  page, by design" checkable rather than intended. The one `<link>` the page carries, the
  `rel="canonical"` added with the head metadata, is exempt by relation rather than by
  element: `METADATA_LINK_RELS` names the relations that leave the browser nothing to fetch,
  it holds `canonical` and nothing else, `rel` is read as a token list so
  `rel="alternate stylesheet"` cannot slip past a cleared first token, a `<link>` with no
  `rel` at all is refused as undeclared rather than harmless, and a separate test asserts the
  canonical link is the only `<link>` on the page so the exemption cannot hide one the
  scanner never saw. Exempting the element would have let a stylesheet in behind it.
  The weight budget is a formula, 12,000
  bytes of fixed overhead plus 2,200 per modeled authorization against 8,102 and 1,717 today,
  so growth in the markup fails the gate and growth in the Commission's table does not; a test
  asserts both halves of that, including that twice as many authorizations at today's weight
  each would still pass. `credentials.jsonld` and `coverage.json` are deliberately not
  budgeted, with the reason recorded: they are downloads a reader chooses rather than
  page-load cost, and a cap on them would be a cap on how much of the source may be modeled.
  The README's Performance row publishes both budgets and what the page spends against them,
  and all four figures are bound to the rendered page here. The spend had already drifted:
  the row said 7,006 bytes of fixed overhead when the head metadata added with the canonical
  link had taken it to 7,896, and the accessibility fixes have since taken it to 8,102, which
  this check is what noticed. `tests/test_documented_counts.py` binds the README's prose
  figures to the coverage statement but only where one stands beside a counted noun, and
  "bytes" is not one of them, so these two figures sat outside every check the repository
  had.
- `site/coverage.json` now says how much a stopped leaflet read left behind, not only that
  one stopped. `authorizations_whose_stop_left_a_classified_heading_unread` and
  `headings_left_unread_beyond_the_stop` join the two counts added alongside them. Sixteen
  attached authorizations have a leaflet whose read stopped early; exactly one of those stops
  costs nothing this project would have read, and the other fifteen lose between one and five
  headings apiece. Those two cases published identical property counts and, until now,
  identical coverage. `LeafletPage.classified_beyond_the_stop` carries the measurement, and
  the parser walks the headings past a stop without reading a word of them to take it. It is
  an upper bound on what a corrected stop rule could recover and not a claim that any of it
  was wrongly dropped: where the stop was right the headings belong to another Commission
  document. Issue #36, the judgment about which is which, stays open.

### Fixed

- `PROVENANCE.md`'s "Where reading stops" asserted that "everything past that point belongs
  to another document and is never read". The first half of that is the assumption the rule
  was written on rather than a finding about the leaflets, and issue #36 disproves it on
  three vendored pages. The section now states the rule, names what it gets wrong, and points
  at the figures that size it.

- Three accessibility defects in the generated page, found by the review the README's
  Accessibility row had been recording as not yet performed. The exclusions table's four
  `<th>` cells carried no `scope`, so nothing said whether they head a column or a row
  (technique H63, for WCAG 1.3.1). `.counts` and `.subjects` are styled `list-style: none`,
  and Safari drops list semantics from a list whose markers are removed, so 134 list items
  were no longer announced as lists; `role="list"` restores what the styling took away.
  `.wrap`, the one horizontally scrolling region on the page, could not be focused, so a
  keyboard-only reader could not scroll the exclusions table at all (WCAG 2.1.1); it now
  carries `tabindex="0"`, a region role, an accessible name, and a visible focus ring.

### Added

- `tests/test_accessibility.py`, an accessibility gate over the rendered page: page language,
  page title, heading order, table header scope, list semantics under removed markers,
  keyboard reach into scrolling regions, image alternatives, zoom not being pinned, and text
  contrast across both palettes. It is a check against a named list, not an audit, and it
  says so. Every check records how much it examined, so a check that ran over nothing is
  distinguishable from one that ran over everything and found nothing, and every check is
  exercised against a deliberately broken copy of the real page. A check with no such
  breakage fails the suite, which is what stops the list growing by accretion of things that
  cannot disagree with the page.

- `main` is protected. A `protect-main` ruleset requires `verify`, `audit`, `secret-scan`,
  `sast`, `zizmor` and `analyze` to pass, plus branch deletion and non-fast-forward pushes are
  refused, and `current_user_can_bypass` is `never`. Verified against a real merge, not just
  the API response: a throwaway PR (#29) carrying a deliberately failing test was refused by
  both `gh pr merge` and `mergeStateStatus` while `verify` was red, then closed unmerged.
  `.github/rulesets/main.json` (already committed 2026-08-15, per CI-CD-STANDARD §5, but not
  yet applied) is the posture now live; `.github/rulesets/README.md` records the before/after
  and the verification. Closes #22.

### Fixed

- `make verify` now runs `make audit` as its last step. Until 2026-08-21 a local `make verify`
  was green without `pip-audit` ever having run, while CI additionally required a separate
  `audit` job to pass, so `make verify` did not tell the truth about what CI required, which
  is the one thing a target named `verify` cannot afford to get wrong (issue #22).
- The README's Status line said "twelve credential leaflets" since 2026-08-08 and was never
  updated as leaflet coverage moved; it now reads 19 vendored leaflets extending 22
  authorizations, matching `site/coverage.json`.
- "private reporting channel" in two Standards Conformance rows read as "private repo" to a
  naive substring check (`portfolio-standards/automation/conformance_check.py`'s
  `stale_private_refs` control), a false positive this repository is in fact public and has
  been since 2026-08-08. Reworded to "confidential reporting channel"; the meaning is
  unchanged.

### Added

- `.github/workflows/codeql.yml`: CodeQL's `actions` language over the workflow files, and a
  `zizmor` job in `ci.yml`, a second, independently built implementation of the same
  workflow-SAST idea. Both upload SARIF to Code Scanning.
- `.standards-version` (`v2.0.0`), the vendored portfolio-standards pin DOC-01 asks for, and
  `tests/test_standards_pin.py`, which checks it names a released tag and never a branch.
- A `## Quickstart` section in the README's first 20 lines.
- `scripts/validate_evidence.py`, which runs the independently written `ctdl-validate` CLI
  (pinned `0.2.1`) as a separate process against the committed `site/credentials.jsonld` and
  writes or checks its `--format json` report at `site/ctdl-validate.json`, a fourth
  committed artifact held to the same byte-for-byte gate `chalkline check` already holds
  `credentials.jsonld` and `coverage.json` to. `make validate` now runs the `--check` form,
  and `tests/test_ctdl_validate_evidence.py` runs it again from the test suite, including a
  control test that mutates one `ceterms:ctid` into a bare UUID and asserts the validator
  catches it, so a clean report proves the graph was actually read, not merely that the
  file exists. Today: `0 findings` on all 134 entities. Closes #21.
- `.pre-commit-config.yaml`: ruff, mypy, and gitleaks as a pre-flight, run
  through `uv run --locked` so the versions are the lockfile's and cannot drift
  away from `make verify`.
- `.github/CODEOWNERS`.
- A Standards Conformance section in the README declaring all fifteen
  standards. Four rows are obligations rather than passing results and say so:
  Accessibility has no gate on the published page, Internationalization has no
  catalog or scope declaration, Performance has no measured budget, and there
  is no separate responsible-technology audit or metrics ledger document.
- A leaflet's own page title is now read as a second published title for the same document,
  and both are tried against the two title-equality rules. Nothing is loosened: it is the
  same equality applied to the other name the Commission published. `CL-902` is listed in
  the index as "The Teaching Permit for Statutory Leave (TPSL)", which matches nothing, and
  titles itself "Teaching Permit for Statutory Leave", which is exactly the named-family base
  of `Teaching Permit for Statutory Leave (Multiple Subject)` and `(Single Subject)`.
- A third attachment rule: a parenthesized run in a leaflet's published title that is,
  character for character, a whole Document Title cell in the sort table. `CL-898` names
  `MILS` that way, and the sort table publishes `MILS` as the Document Title of exactly one
  credential. A code is not a title, so this rule attaches the Commission's link and never
  any prose. The cell must match whole: `TC1, TC2` lists two documents, and a leaflet naming
  one of them says nothing about a row carrying both.
- Variant requirements. Where a leaflet matched by the named-family rule breaks its
  requirements out under a sub-heading equal to the parenthesized qualifier the Commission
  wrote in the authorization's own title, those requirements are read for that authorization
  alone. The nesting is read from the Commission's outline by heading level, so the same
  words under a validity heading are not requirements. Six authorizations gain their own
  variant's requirements. Two do not: `Short-Term Staff Permit (Special Education)` and
  `Provisional Internship Permit (Special Education)`, whose leaflets head that breakdown
  "Education Specialist:". Deciding those two phrases name the same variant would be this
  project writing the Commission's key for it, so the gap is counted in
  `leaflets.variant_qualifiers_no_heading_states` and printed on the page instead.
- Nine leaflet snapshots, retrieved 2026-08-19: `cl-501`, `cl-529`, `cl-537`, `cl-628b`,
  `cl-797`, `cl-828`, `cl-889`, `cl-898`, `cl-902`. Two are attached. The other seven were
  retrieved to read what the Commission's own page calls a document whose index title was a
  word or a plural away from an authorization's, and for all seven it was not the
  authorization's title either. They stay vendored because a recorded non-match whose
  evidence has been deleted is an assertion rather than a finding, and `PROVENANCE.md` now
  prints both titles for every snapshot. `cl-504` and `cl-568` were deliberately **not**
  retrieved: the authorizations they would describe are excluded for want of a published
  scope, so no answer could have changed the graph.
- `make validate` runs [`ctdl-validate`](https://github.com/ChelseaKR/ctdl-validate) `0.2.1`,
  an independently written CTDL structural checker, over the committed graph, and `make
  verify` depends on it. It checks a different rule family from this project's own validator
  (CTID grammar, identifier kinds, reference targets, class pairings), so neither subsumes
  the other and the interesting outcome is a disagreement. It reports `0 findings` on all 134
  entities today; rewriting one `ceterms:ctid` to a bare UUID makes it report `CTID_BARE_UUID`
  and exit 1, so the zero is being earned. It makes no network calls and the gate stays
  offline. Pinned rather than floated: a new rule in a patch release is a fact about CTDL
  worth seeing in a diff. Closes #21.
- `scripts/fetch_sources.py` waits two seconds between consecutive requests in one run.
  Nothing has ever been rate-limited; the only cost of waiting is the script's own clock.

### Fixed

- The leaflet index publishes a document code beside each title, and this project read only
  the link and its text, taking the first non-empty text for a path. The index also carries a
  redirection row for each retired document (the retired code in the code column and "CL-740
  has been replaced by CL-828." where a title would go) and prints it *above* the leaflet's
  own row. So six leaflets were published under a sentence about a document that no longer
  exists, and their real titles were never read: `cl-828` came out titled "CL-740 has been
  replaced by CL-828." rather than "General Education Limited Assignment Teaching Permit".
  A row that publishes no title is not a title. A leaflet's title is now taken from the row
  whose code column names the code its own link path names, which is an agreement between two
  published strings and therefore independent of the order the Commission prints the rows in.
  No match changes: none of the six recovered titles equals an authorization's under any
  rule. The count of 81 leaflets is now 81 leaflets with names rather than 75 with names and
  six labeled with a notice about something else, and the 8 redirection rows are counted
  separately.
- `headings_read_past_but_not_classified` counted a heading against every authorization the
  leaflet served, including the one that read it. "Single Subject:" is unclassified on
  `cl-858`'s page and is now read for the authorization titled "(Single Subject)", so
  counting it there would report a heading as passed over by the very credential that used
  it. It is now counted per authorization that actually passed over it.

### Changed

- The leaflet page parser no longer refuses a page whose title disagrees with the index. It
  still refuses a page whose `<h1>` names a different document code, which is the check that
  says the snapshot is the right file. The title question moved to `chalkline.attachment`,
  because it is not a question about the page: `cl-893` and `cl-902` both disagree with the
  index and they are opposite cases, and which one is a doubt depends on the authorization
  being matched. The rule is now "did the title the page publishes identify this
  authorization", which refuses `cl-893` on the same grounds and with the same recorded
  reason as before, and admits `cl-902`. Deciding it in the parser is why `cl-902` could not
  be read at all.
- Counted, from 18 to 22 authorizations with a leaflet; 16 to 18 carrying leaflet prose; 9 to
  10 leaflet pages read; 22 to 36 `ceterms:ConditionProfile` nodes; 51 to 53 carrying
  `ceterms:description`; 13 to 15 carrying requirements or renewal terms. The coverage
  statement gains `matched_against_a_string_published_by`,
  `authorizations_with_variant_requirements`, `variant_qualifiers_no_heading_states`,
  `leaflet_pages_vendored`, `leaflet_pages_vendored_and_attached_to_nothing` and
  `index_rows_redirecting_a_retired_document_code`. All 134 CTIDs are unchanged, byte for
  byte, and none was minted: the catalog comes from the sort table, and no leaflet rule can
  add or remove a subject.

### Fixed


- `chalkline.sources.sort_table.load` returned `()` for an artifact that kept the
  Commission's six headers and lost every row under them. That page satisfies all four of
  the parser's structural refusals (one `<table>`, at least one `<tr>`, the expected
  headers, full-width rows), so nothing objected, and the empty read propagated as fact:
  a catalog of nothing, a graph holding the Commission and no licenses, a `validate.check`
  that passed because that graph is not empty, a coverage statement counting zero of
  everything, a page of nine zeroed tiles, and `chalkline build` printing
  "0 authorizations modeled, 0 excluded" and exiting 0. This is the same refusal
  `leaflets.load` was given, on the same grounds, at the same boundary: `parse` still
  returns `()` for a fragment that genuinely holds no rows, and the artifact loader refuses.
  The `leaflets.load` docstring's claim that `sort_table.load` "has always refused its
  artifact on the same grounds" was true of every way that page could stop parsing and false
  of the one way it could stop having rows; it is now true as written.
- `chalkline.ctid.load_ledger` read a ledger file holding no `ctids` mapping as `{}`, which
  is what it also returns when there is no ledger file at all. The two are not the same
  state, and the difference is what the empty mapping is then used for: `mint_missing` finds
  every key unassigned, mints a fresh UUIDv4 for each, and `save_ledger` writes the result
  over the file. A `ctids` key renamed, dropped in a merge, or truncated away would
  therefore have been repaired by re-minting all 134 identifiers, reporting the new count as
  a successful run and exiting 0, with none of the committed CTIDs surviving: the one thing
  the module's own docstring says cannot happen. A missing file still reads as empty, an
  explicit `"ctids": {}` is still an allowed statement that nothing has been assigned, and
  a file that cannot be read now stops the run. A non-string assignment is reported as a
  value that is not a CTID rather than raising `TypeError` from inside `re`.
- The page printed "The Commission publishes `NONE` in the Subject Code column for this
  authorization" whenever an authorization had no subjects, reading a claim about the source
  off an empty list rather than off `declares_no_subject_codes`, the field that records it.
  The two coincide on the vendored artifact because `build_catalog` excludes an
  authorization whose subjects are neither published nor reachable by cross-reference, so
  the published page never carried a wrong sentence and its bytes do not change here. That
  invariant held across three code paths and nothing asserted it, which is why reading the
  wrong variable was invisible; it is now stated as a test over the real catalog, and the
  third case prints what is actually true of it.

- The CTDL validator accepted any string where a property's range admits a CTDL class. A
  string there is a reference to such a node, which is what the module docstring already
  claimed, but nothing enforced it: an organization's name sat in `ceterms:ownedBy` as
  happily as its IRI. Strings in that position must now be an absolute IRI or a blank node.
  Only the accepting half of the rule had a test, which is why the gap survived; both halves
  have one now.
- Four of the ten leaflet sha256 abbreviations in `PROVENANCE.md` had the wrong tail
  (`cl-812`, `cl-824`, `cl-879`, `cl-909`). The prefixes and byte counts were right, so the
  rows looked correct; the suffixes belonged to no file in the repository.
- `docs/IDENTIFIERS.md` claimed under "Counted, not asserted" that no emitted value other
  than `@id` uses the unresolved host. `ceterms:ownedBy` uses it on all 133 licenses, so the
  host appears 267 times rather than 134.
- `docs/MODELING.md` still said the class is uniform across "125 modeled authorizations";
  cross-reference resolution took that to 133, as the same document says twice elsewhere.
- `README.md` said near misses and stopping headings are counted in `site/coverage.json`.
  The coverage statement counts headings read past without being classified, and refusals
  with their reasons; the other two are named in `PROVENANCE.md` only.
- `README.md` said "Every target runs `uv run --locked`". The targets that run a tool do;
  `install`, `lock`, and `lock-check` are `uv` invocations in their own right.
- The validator passed a language map with no language tags and any property present with
  an empty list. `all()` over no entries and `for` over no items are both true of nothing,
  so `ceterms:name: {}` on every license validated clean: a graph in which no credential has
  a name would have shipped. Both shapes are findings now.
- `chalkline.sources.leaflets.load` returned `()` when the index linked no leaflet pages,
  where `sort_table.load` refuses. `_LINK_RE` needs a path-relative href, so a CMS switching
  to absolute URLs was enough to make the whole build succeed with no leaflets at all:
  nothing attached, descriptions and conditions left the graph, and the coverage statement
  published the smaller figures as fact with every gate green. `parse` still returns `()`
  for markup that genuinely lists none; the artifact loader is what refuses.
- `tests/test_cli.py::test_mint_is_a_no_op_once_the_ledger_is_complete` passed `None` to
  `cli.mint_ctids`, which resolves to `data/ctid-ledger.json` and saves in place. With any
  key missing, running pytest minted a fresh UUIDv4 into a tracked artifact, which is the
  one thing `chalkline.ctid` says cannot happen as a side effect. It now runs against a copy,
  and a second test states the real invariant without writing anything.
- The networking scan behind "no module in this package opens a socket" listed only HTTP
  clients, so `subprocess.run(["curl", ...])` passed it. `subprocess`, `asyncio`,
  `webbrowser`, `smtplib` and the rest are in the vocabulary now.
- `tests/test_documented_counts.py` captured figures as `[\d,]+`, so a row it could not read
  was not returned at all: a README figure written `~9,999` disappeared from the comparison
  rather than failing it. Values are read as written and a non-numeric one is now a failure.
- Two guards against a check that passes having measured nothing: the vendored-leaflet test
  counts how many snapshots reached its assertions (nine; the refusal branch `continue`s, so
  a parser refusing all ten used to look identical to one reading all ten), and the scope
  statement test requires the recorded quote to be non-empty (`"" in anything` is true, and
  the sidecars are the one artifact class the hash test does not cover).

### Removed

- `chalkline.ctdl.export.write` and `ExportReport`. Nothing called them: the CLI builds
  through `cli._artifacts`, and `write` was a second copy of the validate-then-count-then-
  write sequence that emitted only the two JSON files and not the page, so anything that had
  used it would have produced an incomplete `site/`. Its one caller was the test that
  covered it, which is the arrangement that lets a duplicate path drift out of step with the
  real one while the coverage figure reports it exercised.

### Added

- `tests/test_provenance.py` binds both `PROVENANCE.md` sources tables to the bytes on disk:
  every abbreviated sha256 is recomputed and every byte count re-counted, and the set of
  tabulated artifacts must equal the set of vendored ones, so a row cannot be dropped to
  make the check pass. The sidecars were already bound to the bytes; the document a reader
  opens was not, which is where the four wrong hashes lived.
- Cross-reference resolution in the domain model. The eight authorizations whose Subject Code
  column is empty and whose Notes defer to another credential are now resolved by following
  that reference row by row against the vendored table. Modeled authorizations go from 125 to
  133, exclusions from 11 to 3, and subject alignments from 476 to 1,014. Each resolution
  records the note, the credential it names, and the referenced Authorization Codes with the
  number of subjects each supplied.
- Leaflet page source (`chalkline.sources.leaflet_pages`) reading the Commission's leaflets as
  the web pages they are served as, and refusing any page whose own heading does not state the
  code and title the Commission's index gave it.
- Attachment policy (`chalkline.attachment`) deciding which leaflet describes which
  authorization and what may be read from it, with every refusal recorded.
- A second leaflet matching rule: an authorization title that is a leaflet title plus one
  trailing parenthesized qualifier. Six more authorizations matched, 18 in total.
- `ceterms:requires` and `ceterms:renewal` as `ceterms:ConditionProfile` nodes built from
  leaflet sections, on 13 and 7 licenses respectively; 22 condition profiles in all.
- `ceterms:description` from leaflet prose where a leaflet was read, outranking the sort
  table's Notes column. Descriptions go from 37 to 51.
- Ten vendored leaflet snapshots under `data/source/leaflets/`, each with a provenance
  sidecar, plus tests asserting they are exactly the leaflets the matcher asks for and that
  each is one the Commission's index publishes.
- `scripts/fetch_sources.py leaflets <code>…` for retrieving named leaflet pages.
- `docs/IDENTIFIERS.md`: what CTDL and linked-data practice expect of an `@id`, what the
  unresolved `chalkline.chelseakr.com` host costs, the options, and a recommendation. Nothing
  registered, deployed, or published.

- California educator credential authorizations modeled onto CTDL, the first milestone.
- Parsers for the Commission on Teacher Credentialing's Authorization Sort Table and
  credential leaflet index, over vendored snapshots retrieved 2026-08-07 with recorded URLs,
  dates, byte counts, and sha256 hashes.
- Domain model grouping the table's 553 rows into 136 authorizations, of which 125 are
  modeled and 11 are excluded with per-item recorded reasons.
- CTDL export producing one `ceterms:License` per authorization, one
  `ceterms:CredentialOrganization` for the Commission, and 476
  `ceterms:CredentialAlignmentObject` subject alignments.
- Structural validator checking every emitted document against the vendored CTDL schema
  encoding: class existence, property existence, `schema:domainIncludes` pairing, and range
  shape.
- Spec-conformant CTIDs (`ce-` plus a standard UUIDv4) minted once and committed to
  `data/ctid-ledger.json`, with the export refusing to mint during a build.
- Coverage statement recomputed from the emitted graph at build time, which refuses to
  publish a figure the export contradicts.
- Self-contained browsable page listing every modeled credential with links to its source
  leaflet where one matched, and every exclusion with its reason.
- `chalkline check`, which fails when the committed `site/` is not byte-for-byte what the
  code produces from the current sources.
- `PROVENANCE.md` and `docs/MODELING.md` documenting every source, exclusion, class choice,
  and rejected alternative.

### Changed

- The validator accepts a list of strings under a language tag, which is what JSON-LD's
  `@container: @language` allows and what `ceterms:condition` needs in order to state several
  conditions. An empty list is still rejected.
- The coverage statement counts condition profiles, resolved scopes, which rule matched each
  leaflet, how many leaflet pages were read and refused, and every leaflet heading that
  reading skipped.
- The browsable page shows descriptions, requirements, and renewal terms where present, names
  where each description came from, prints the cross-reference behind every resolved scope,
  and states plainly where a description or a condition is absent.
- Every `uv run` in the Makefile is now `uv run --locked`, and `make install` is
  `uv sync --locked`. Regenerating the lockfile is `make lock`, and nothing else does it.
- Dependabot's Python updates move from the `pip` ecosystem to `uv`, so that a dependency
  change arrives as a manifest edit and a lockfile edit in the same pull request.

### Fixed

- `uv.lock` recorded dependency specifiers that `pyproject.toml` no longer stated
  (`pip-audit>=2.7`, `pytest>=8.0`, `pytest-cov>=5.0`, `pytest-xdist>=3.6` and
  `ruff>=0.15.0`, against a manifest asking for `>=2.10.1`, `>=9.1.1`, `>=7.1.0`, `>=3.8.0`
  and `>=0.16.1`). `uv lock --check` exited 1 on `main` while all four CI jobs were green,
  because a bare `uv run` repairs the lockfile in place before running anything and never
  reports that it did. `make verify` now runs `lock-check` first, so a lockfile that
  disagrees with the manifest fails the gate instead of being quietly rewritten by it. No
  resolved package version changed; only the five specifier lines the lockfile records.
