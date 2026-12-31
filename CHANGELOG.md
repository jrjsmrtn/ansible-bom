# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Versioning note**: 0.x carries provisional component identifiers. **1.0 is gated on the
`ansible` purl type being approved and implemented upstream** — see
[ADR-0004](docs/adr/0004-provisional-purl-identifiers.md).

## [Unreleased]

### Fixed

- **Role sources follow ansible-core's SCM parsing** ([#25](https://github.com/jrjsmrtn/ansible-bom/issues/25)).
  Split an explicit prefix such as `git+` once. Infer git for GitHub HTTP sources in role mappings,
  excluding `.tar.gz` archives. When carrying a role through `lock --requirements -r`, preserve
  the original scalar or `src` and `scm` values.

- **`include:` inside a v2 `roles:` section is no longer dropped silently** ([#24](https://github.com/jrjsmrtn/ansible-bom/issues/24)).
  [#15](https://github.com/jrjsmrtn/ansible-bom/issues/15) covered only the legacy bare-list form,
  while ansible routes both through the same `parse_role_req` and follows the include either way —
  so the form people actually write still hid content from `drift`. The two hand-written loops
  that allowed that are now one, mirroring ansible's own structure; the duplication was the bug,
  so a second copy of the check would have left the same trap for the next rule. Following the
  include, rather than reporting it, is [#26](https://github.com/jrjsmrtn/ansible-bom/issues/26)

- **Collection names are checked against Python's keyword list, as ansible does** ([#20](https://github.com/jrjsmrtn/ansible-bom/issues/20)).
  `is_valid_collection_name` rejects a name whose namespace or collection half is a Python
  keyword, and this did not — so `if.name` or `class.thing` were recorded as identities for
  declarations ansible refuses. Soft keywords (`match`, `case`, `type`, `_`) stay legal, because
  `keyword.iskeyword()` returns false for them
- The identifier half now accepts Unicode letters rather than ASCII only, matching ansible for
  every plausible name
- ⚠ **The Unicode half cannot be made exact, and the code now says so with measurements.**
  Sweeping all 0x110000 code points against the running interpreter found 4666 disagreements on
  `ID_Start` and 4718 on `ID_Continue`, from two causes: Python tests the NFKC-closed
  `XID_Start`/`XID_Continue` while Go's stdlib ships no XID tables, and the two runtimes carry
  **different Unicode versions** — Go 17.0.0 against Python 16.0.0 here, which flips whenever
  either updates. It does not matter in practice: ansible's own error states a collection name
  must "contain characters from `[a-zA-Z0-9_]` only", so a name landing in the gap cannot be a
  real Galaxy name

### Added

- **`lock --requirements -r <requirements.yml>` recovers declared sources** ([#9](https://github.com/jrjsmrtn/ansible-bom/issues/9)),
  so git- and locally-sourced components reach the projection instead of being omitted. The
  installed tree records nothing trustworthy about where content came from; the file the operator
  wrote does. The declaration is emitted **verbatim** — this tool does not reconstruct a source it
  never observed. Without `-r`, behaviour is unchanged
  - the field differs by section: collections carry `source` + `type`, roles `src` + `scm`.
    Writing one where the other belongs produces a file that fails to install
  - **only declarations matchable by name are usable.** A collection declared by URL has no name
    until its artefact is fetched ([#14](https://github.com/jrjsmrtn/ansible-bom/issues/14)), so
    it stays omitted — with its declared source now named in the omission list
  - **a carried ref is usually not a pin.** Only a full 40-character commit SHA counts as
    immutable; a tag can be moved or deleted upstream. Everything else is listed under
    `CARRIED THROUGH … NOT immutably pinned`, in the file and on stderr, because a reinstall
    follows the ref rather than reproducing this tree
  - `-r` without `--requirements` is a usage error, not a silent no-op

### Changed

- **A collection declared by path or URL no longer gets an invented name** ([#14](https://github.com/jrjsmrtn/ansible-bom/issues/14)).
  Ansible derives nothing here: `Requirement.from_requirement_dict` sets the name to `None` when
  it is not a valid FQCN, and identity comes from the fetched artefact's `galaxy.yml` or
  `MANIFEST.json`. This tool never fetches, so it now records the path or URL in `Source`, leaves
  `Name` empty, and `drift` reports a new **"Declared, but what it installs as cannot be known
  from the file"** finding instead of comparing against a guess. Previously it derived a name from
  the URL's last path segment, and every such declaration read as *declared but not installed* —
  a fabricated finding about content the tool cannot name
- Mutability and pinning are still reported for these declarations: both are properties of the
  declaration and do not depend on identity
- `IsDerived()` is now always false for collections. With the above, a collection either declares
  a valid FQCN outright or has no name at all — nothing is inferred either way

### Fixed

- **A `requirements.yml` this tool cannot fully read now says so** ([#15](https://github.com/jrjsmrtn/ansible-bom/issues/15)).
  Four cases, all silent before, and all of them made `drift` report installed content as
  undeclared — a finding that was an artefact of the gap rather than of the estate:
  - `role:`, the old-style alias for `name`, is now read. It is in ansible's `VALID_SPEC_KEYS`
    and was dropped because the entry carried neither `name` nor `src`
  - a legacy `include:` is **recorded as unread** and named on stderr. Following it means
    resolving relative paths and detecting cycles; saying the content was not read costs nothing
  - an **empty file** and an **unknown top-level key** are now errors, matching ansible, which
    refuses to install from either. A typo'd `collection:` is the case that matters — every
    collection it declares would otherwise read as undeclared
  - entry-level tolerance is unchanged (ADR-0007): unknown keys **on an entry** are still
    ignored. Ansible is asymmetric the same way — it drops unknown role-entry keys silently while
    treating an unknown top-level key as fatal

- **Role names are now derived exactly as `ansible-galaxy` derives them** ([#13](https://github.com/jrjsmrtn/ansible-bom/issues/13)).
  `FQN()` approximated `RoleRequirement.repo_url_to_role_name` and diverged in four ways: strip
  order, `.tar.gz`, trailing slash, and URL detection. It is now a faithful port — **quirks
  included**, because `drift` compares against what ansible actually installed. So
  `…/r.git,v1.2.3` derives `r.git` (the `.git` is not terminal when that check runs) and a
  trailing slash derives an **empty** name. Verified by running ansible's own function over 22
  inputs and comparing: 0 mismatches
- **The `src,version[,name]` form on a bare-string role entry is now parsed** ([#13](https://github.com/jrjsmrtn/ansible-bom/issues/13)).
  This is the one path where the comma really is ansible's separator — the mapping `src:` path
  does not split, despite a comment in ansible itself claiming it does. More than two commas is
  an error there; here the entry is recorded unsplit, so it matches nothing installed
- ⚠ **Collections are deliberately unchanged.** Ansible derives *nothing* for a collection: when
  `name` is not a valid FQCN it becomes `None` and identity comes from the fetched artefact's
  manifest. Our derivation there is an invention with no upstream counterpart, and rethinking it
  is [#14](https://github.com/jrjsmrtn/ansible-bom/issues/14)

### Added

- **A table test covering every shape `requirements.yml` admits** ([#16](https://github.com/jrjsmrtn/ansible-bom/issues/16)),
  the executable counterpart to `docs/reference/requirements-formats.md`: the reference says what
  the formats are, the table says what the parser does with each. It records **current** behaviour,
  including nine shapes that diverge from ansible-core 2.20.0 — each row naming the issue that
  fixes it ([#13](https://github.com/jrjsmrtn/ansible-bom/issues/13),
  [#14](https://github.com/jrjsmrtn/ansible-bom/issues/14),
  [#15](https://github.com/jrjsmrtn/ansible-bom/issues/15)), so a fix flips one expectation rather
  than being written blind. Package coverage 83.1% → 95.4%; `Parse` was previously untested

### Fixed

- **The emitted YAML now passes `yamllint` and `ansible-lint` at their defaults** ([#8](https://github.com/jrjsmrtn/ansible-bom/issues/8)),
  for both `lock` and `lock --requirements`. Three faults: no document start marker, header
  comment lines over 88 characters, and four-space indentation, which puts a mapping nested under
  a sequence item at an indent yamllint reads as wrong — the one fault `ansible-lint` rated fatal
  rather than a warning. A generated file that a linter flags is one every consumer has to write
  an exemption for, and the exemption is easy to get wrong: naming the path on the command line
  lints it even when the config excludes it
- The `unpinnable` entries' `reason` string is shorter, so its emitted line also fits the
  88-character limit. It was the only non-comment line over it

- **`lock --requirements` no longer emits components that `ansible-galaxy` cannot resolve** ([#7](https://github.com/jrjsmrtn/ansible-bom/issues/7)).
  Components whose recorded origin is not `galaxy` were projected as bare `name`/`version` pairs.
  `ansible-galaxy` resolves the file as one dependency problem, so a single unresolvable entry
  aborted the whole run and **nothing** was installed — including the Galaxy-sourced collections
  that were fine. They are now omitted, and named with their origin in both the file header and
  on stderr. The filter keys on origin alone: a component can be versioned, checksummed and carry
  a digest and still be unresolvable by name
- The omission errs toward an incomplete file that installs cleanly over a complete one that
  installs nothing. `origin: unknown` means the tree carries no install marker, not that the
  component is definitely off-Galaxy, so a Galaxy collection with a missing marker is now omitted
  too — announced in both channels rather than silently dropped. Carrying declared git sources
  through from `requirements.yml` is [#9](https://github.com/jrjsmrtn/ansible-bom/issues/9)

## [0.4.1] - 2026-09-04

**Additive output change.** A BOM produced by 0.4.1 carries one new object in
`metadata.lifecycles`; every identifier, component, property and composition is unchanged from
0.4.0. Verified by diffing both over the same content tree, normalising only `serialNumber`,
`metadata.timestamp` and the recorded tool version: the `lifecycles` array is the whole diff.
Consumers that ignore unknown metadata fields see no difference.

**`main` carries two `Release v0.4.1` merge commits, and only the second is tagged.** `f710578`
came first and is **untagged**; it was created before the CI action bumps landed on `develop`, and
a `sync-remotes` hook pushed it to both remotes on creation, so it could not be amended or dropped
without force-pushing a public branch. `62b176b` supersedes it, folds in those bumps, and is what
`v0.4.1` points at. Nothing was released from `f710578` — the release workflow fires on the tag.
Read the tag, not the subject line, when identifying what shipped.

### Added

- **`scan` now declares its SBOM type in `metadata.lifecycles`.** The document was silent about
  where its data came from, which left a consumer to infer the type from the tool that produced
  it. It is a **Deployed** SBOM in [CISA's six-type taxonomy](https://www.cisa.gov/sites/default/files/2023-04/sbom-types-document-508c.pdf):
  content already installed on the controller, read from each artefact's own manifest. The custom
  `name`/`description` form is used rather than a predefined `phase` because CycloneDX's nearest
  phase, `operations`, is the value for **both** Deployed and Runtime — it cannot express the
  distinction between what is installed and what actually loaded during a play, which is precisely
  the distinction this tool exists to make. Output validated against the CycloneDX 1.6 schema

### Changed

- `cataloger/` now requires the parent module at **v0.4.0** and imports the promoted public `purl`
  package instead of reaching into `internal/`. Both had to move together: the module resolves the
  parent through the proxy, so the import could only be switched once a published release carried
  `purl/`. Verified with `GOWORK=off` against the published v0.4.0 rather than the working tree
- **The cataloger no longer depends on sharing the parent's module path prefix.** That was the only
  thing making its `internal/` import legal, and it is the property an upstream contribution in
  `github.com/anchore/syft` would not have. This file is now portable there

## [0.4.0] - 2026-08-02

**No change to output.** A BOM produced by 0.3.1 and one produced by 0.4.0 carry byte-identical
identifiers; verified by diffing both, normalising only `serialNumber` and `timestamp`. The minor
bump reflects an import path moving, not behaviour changing.

### Changed

- **`internal/purl` is now the public `purl` package.** An upstream syft cataloger cannot import
  `internal/` — the constraint that put the parsers in `content/` (ADR-0008) applies to identifier
  construction too, and was simply not yet load-bearing, because the only consumer is this
  repository's own cataloger, which could reach in because Go's rule is lexical. A package at
  `github.com/anchore/syft` cannot. `purl.For`, `purl.Type`, `purl.Status`, `purl.RoleQualifier`
  and `purl.ProposalURL` are now public API: breaking them breaks consumers, and the v1.0 identity
  change is a breaking change by design (ADR-0004)
- `cataloger/` now requires the parent module at **v0.3.1**, the release that contains the
  delegation fix. It had been pinned to v0.3.0, which works — v0.3.0 carries the conformant
  `internal/purl` the delegation calls — but pinning to the release that actually fixed the
  cataloger is the honest edge. Verified with `GOWORK=off` against the published module rather
  than the working tree, per ADR-0008
- `cataloger/` still imports the **old** `internal/purl` path, deliberately. It resolves the parent
  through the module proxy rather than the working tree, so it can only name `purl/` once a release
  contains it — this one. The import and the requirement move together in the next change

## [0.3.1] - 2026-08-02

Documentation and internal consistency. **No change to identifiers, output, or the CLI** — a BOM
produced by 0.3.0 and one produced by 0.3.1 are identical.

### Added

- `docs/reference/upstream-purl-findings.md` — the three things implementing purl-spec#854 against
  real content surfaced, drafted for contribution: roles are outside the proposed type's scope and
  will collide with collections; `MANIFEST.json`'s `repository` field is author-supplied and the
  proposal's note calls it authoritative; and `repository_url`/`vcs_url`/`download_url` are not
  recoverable by a tool that inspects an installed tree rather than performing the install

  **Nothing has been reported upstream** — no comment from this project exists on the PR. The
  findings existed only as working notes, which is how the ADR-0004 paraphrase went wrong before:
  a claim nobody could check. Each one now names the fixture or parse site that grounds it

### Fixed

- **The README claimed `syft` covers "61 ecosystems".** syft publishes no such number — its own
  README says *"dozens of packaging ecosystems"* and gives no count. The figure circulates in
  secondary sources; it was not upstream's claim and should not have been stated as fact. Replaced
  with upstream's own wording, quoted

  The surrounding premise was checked rather than assumed at the same time, and it holds: searching
  `anchore/syft` for `ansible` returns nothing, and the six hits in `cdxgen/cdxgen` are evaluation
  results, a gtfobins index, PyPI aliases and a test lockfile — no cataloger anywhere. **No
  mainstream SBOM generator catalogs Ansible content**

- **The syft cataloger was building identifiers with its own copy of the constructor**, and the
  copy had diverged. It kept the pre-0.3.0 dotted namespace form after the CLI conformed to
  purl-spec#854, and it never percent-encoded at all. ADR-0004 and `CLAUDE.md` both state that purl
  construction lives in exactly one function so the 1.0 identity change is one edit — with two
  construction sites that was simply untrue, and the divergence surfaced only because the
  conformance change forced the two to be compared. The cataloger now delegates to the CLI's
  constructor, so the claim holds

  This works because the cataloger module shares the parent's import path prefix and may therefore
  reach into its `internal/`. An upstream syft contribution would not share it and would need the
  constructor promoted to a public package — the same argument that moved `content` out of
  `internal/` (ADR-0008). Recorded rather than pre-emptively done

## [0.3.0] - 2026-08-01

**Component identifiers have changed shape.** BOMs and lockfiles from earlier releases carry
identifiers that do not match what this release emits, and should be regenerated. This is why 0.x
labels its identifiers provisional in the output.

### Changed

- **Identifiers now conform to [purl-spec#854](https://github.com/package-url/purl-spec/pull/854).**
  `namespace` is a separate purl component rather than folded into the name, and both components
  are lowercased as the proposal requires:

  | | |
  |---|---|
  | before | `pkg:ansible/community.general@11.4.0` |
  | after | `pkg:ansible/community/general@11.4.0` |

  The previous form matched neither the proposal nor any other convention. If the aim is to
  conform, a third syntax has no value — it is simply harder to migrate and impossible to join.
  ADR-0004 previously *claimed* conformance while emitting the dotted form; see below

### Added

- The proposal is **vendored** at `internal/purl/testdata/purl-spec-854/`, with its upstream
  commit, sha256 and PR state recorded, marked clearly as an unmerged proposal and not a
  specification
- `internal/purl/conformance_test.go` round-trips **every example the proposal publishes** through
  this tool's construction and requires the same identifier back. Expectations come from upstream,
  so refreshing the snapshot re-tests conformance rather than re-asserting a stale reading of it.
  The failure direction was exercised before committing: reverting to the dotted form fails six
  round trips, and editing the snapshot's constraints fails the guard tests

### Fixed

- **ADR-0004 claimed 0.x identifiers followed purl-spec#854 when they did not.** The claim survived
  for months because the proposal was paraphrased into prose and never captured, so nothing could
  contradict it. Correcting the sentence alone would have left the same gap — the vendored snapshot
  and conformance tests are the actual fix
- `purl.go` stated the role-qualifier gap had been "reported upstream". It has not — no comment
  from this project exists on purl-spec#854. Corrected to say so

### Notes

Two departures from the proposal remain, both deliberate and both asserted by tests rather than
left to prose:

- **`?kind=role` is kept.** The proposal is scoped to collections and has no equivalent. Galaxy
  namespaces roles and collections alike, so `author/name@version` is ambiguous between them and
  identifiers would silently collide. A separate proposal covering roles is intended
- **No namespace is emitted when none was observed.** The proposal marks it required because it
  models Galaxy-installed content; a locally-authored role under `roles/` genuinely has none.
  Inventing one to satisfy a schema would fabricate identity

## [0.2.2] - 2026-07-31

### Fixed

- The release pipeline can now sign and attest. Both defects were found by running the pipeline on
  a throwaway tag once the repository was public — the signing and provenance steps are gated on
  the repository *not* being private, so v0.2.1 skipped them legitimately and neither bug could
  have surfaced before now:
  - **cosign v3 uses the Sigstore bundle format.** `cosign-installer` v4.1.2 installs cosign 3.0.6,
    where the v2 pair of `--output-signature` and `--output-certificate` fails with
    `create bundle file: open : no such file or directory`. Signing now emits a single
    `SHA256SUMS.sigstore.json` bundle carrying the signature, the signing certificate and the Rekor
    inclusion proof
  - **The release is created before provenance runs.** The SLSA generator creates the release
    itself when none exists, and running alongside the publish job it won that race: the release
    appeared with neither the changelog notes nor the prerelease flag, and our own step then found
    it present and skipped creation. Provenance now depends on publish, and the creation step
    applies our notes and flags whether or not a release already exists
- A release now **verifies the signature it just produced**, pinned to this repository's release
  workflow identity and GitHub's OIDC issuer. Producing a signature is not the same as producing a
  verifiable one, and shipping an unverifiable signature is worse than shipping none
- `go install` builds now report their version. The README recommends installing that way, which
  applies no ldflags, so the binary printed `ansible-bom dev` — verified against the public module
  immediately after going public. It now falls back to the module version in the build info

### Changed

- `cataloger/` requires the parent module at a published version instead of reaching it through a
  `replace`, so it is now resolvable by anyone — closing the limitation ADR-0008 recorded. Verified
  with `GOWORK=off` against the published module, not the working tree
- `go.work` is deliberately **not** committed: a workspace unifies the build list, so syft's
  `go >= 1.26.3` requirement would propagate to the CLI module and break both its declared 1.23
  floor and the CI job that proves it

## [0.2.1] - 2026-07-31

Public-release preparation. No change to the tool's behaviour: community health files, SPDX
headers, and a correction to which Go toolchain builds the artifacts.

### Added

- Community health files for public release: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`
  (Contributor Covenant 2.1), `SECURITY.md`, issue and pull-request templates, and
  `.github/release.yml`
- SPDX headers on all 25 Go source files
- CodeQL analysis workflow
- README install instructions, quick start, badges and contribution pointers
- `docs/reference/quality-configuration.md`: single source of truth for toolchain versions,
  quality gates and formatting — including the three distinct Go versions, which of the eight
  `setup-go` call sites reads which, and a runnable validation checklist
- SPARK analysis and ADR-0003 record an inception-stage omission: the analysis asked whether syft
  would *want* a cataloger but never what syft *requires of a contributor*. Checked only after the
  code was written — syft has no AI-contribution policy, but does require DCO sign-off, which this
  history does not carry
- ADR-0009 recording that the backlog stays in-repo and the tracker stays thin — a decision, not
  an omission

### Changed

- Go floor lowered from 1.26.5 to **1.23.0** for the CLI, verified against a real downloaded
  1.23.0 toolchain rather than inferred from an API survey. `cataloger/` stays at 1.26.3 because
  syft requires it — an inherited floor, and a further argument for the module split. Closes the
  risk ADR-0003 recorded for this gate
- CI and release builds now use a pinned Go line (`1.26`) rather than the floor declared in
  `go.mod`. Pinned rather than `stable` so a new Go major release cannot change what is built
  without a commit; patch releases within the line are still picked up, which is what carries
  stdlib security fixes. Building at the minimum meant building against the least-patched
  standard library — `govulncheck` caught two `os` advisories in go1.23.0 — and released binaries
  embed the stdlib they are built with. A separate `floor` job builds and tests at the declared
  minimum, so the compatibility claim stays verified
- ADR-0008 corrected: the cataloger module is not independently consumable because the repository
  is **private**, not because no tag contained `content/`. Tagging v0.2.0 and dropping the
  `replace` was tried and fails — the module proxy and checksum database cannot read a private
  repository, and a `go.work` workspace does not avoid the verification. The exit is the
  `public-release` gate

## [0.2.0] - 2026-07-31

Publishes the parsers as a public API and adds syft catalogers as a separate module. No change to
the CLI's behaviour or to its dependency graph, which remains three modules.

### Added

- `cataloger/`: syft catalogers for Ansible collections and legacy roles, as a **separate Go
  module** so the shipped CLI never acquires syft's dependency graph — measured at 3 modules
  versus 445 (ADR-0008). Tested through syft's real directory resolver
- CI asserts the root module remains free of syft
- Direct tests for the reader-based decoders, which are the public contract this release
  publishes and were previously exercised only through the path-based wrappers

### Changed

- `internal/content` is now the public `content` package, with reader-based decoders
  (`DecodeManifest`, `DecodeFiles`, `DecodeRoleMeta`, `DecodeInstallInfo`) beneath the existing
  path-based functions. syft parsers are handed a reader, and `internal/` cannot be imported by an
  upstream contribution, so neither the cataloger nor a future syft PR could have reused a single
  line of the previous shape
- A nonexistent content root is now an error. It previously produced a valid, empty BOM, making a
  typo'd path indistinguishable from a control node with nothing installed
- An empty inventory now serialises `"components": []` rather than `null`, which the CycloneDX
  schema rejects
- README milestones are labelled M1–M5 rather than 0.1–0.4: those were never version numbers, and
  once v0.2.0 existed the collision was actively misleading

## [0.1.1] - 2026-07-31

Ships artifacts for the first time. No change to the tool's behaviour — every change here is to
what a release publishes and how.

### Added

- Release workflow: cross-compiled binaries for linux/darwin/windows on amd64 and arm64, a
  `SHA256SUMS` file, and a CycloneDX SBOM **per binary**, catalogued from the built artefact so it
  records the linked Go module graph and `pkg:golang/stdlib`
- SLSA build provenance and cosign signing of the checksum file, both gated on the repository
  being public — keyless signing publishes the repository identity to a public transparency log,
  which would defeat the point of keeping the repository private
- CI assertions on every released SBOM: it must carry Go components including `stdlib`, must not
  catalogue CI configuration, must not include the PE cataloger's filename-derived identifiers,
  and must contain no absolute build paths

### Changed

- Version is injected from the git tag at build time and defaults to `dev`, so an untagged local
  build cannot claim to be a release. **v0.1.0's binaries report `0.1.0` rather than `v0.1.0`**
  because that tag predates the change; v0.1.1 is the first release where injection takes effect
- Release SBOMs are catalogued from the binaries rather than the repository directory. The
  previous approach returned 23 components of which 16 were the GitHub Actions workflow files,
  and missed the Go standard library entirely
- Release SBOMs no longer embed the absolute path they were scanned from

## [0.1.0] - 2026-07-31

First release. All four commands work; identifiers are provisional until v1.0.

### Added

- SPARK inception analysis, measured against a real Ansible control node
- Audience registry covering seven audiences across four Diátaxis categories
- Foundation ADRs (0001–0003) and decision ADRs (0004–0007)
- POC-2: confirmed OSV has no Ansible ecosystem, and that the gap surfaces as zero findings
  rather than as an error
- Go module scaffold, Apache-2.0 licence, pre-commit quality gate
- `internal/content`: collection and role parsers, and a tree scanner
  - collections parsed from `MANIFEST.json` + `FILES.json`, with `format` as a hard version gate
  - roles parsed from `meta/main.yml` and `meta/.galaxy_install_info`, always name-and-version-only
  - dependency constraints recorded verbatim, never resolved
  - `.info` marker directories ignored; unparseable content reported rather than dropped
- Parser fixtures captured from real installed content, with provenance recorded in
  `internal/content/testdata/README.md`
- `ANSIBLE_BOM_REAL_TREE` env-guarded test for running the parser against a real control node
- `internal/lockfile`: lockfile rendering and an installable `requirements.yml` projection
  - unversioned content is recorded as `unpinnable`, never dropped and never given an invented
    version — a lockfile that omits it would overstate the reproducibility it provides
  - per-collection content digest over the file manifest, so a version republished with different
    content is detectable; roles get none, because nothing exists to derive one from
  - the header states what the file does not assert, where a reader will see it
- `ansible-bom lock` command, with `--output`, `--requirements` and `--fail-on-problems`
- collection origin inferred from `.info` install markers: presence means Galaxy, absence means
  unknown rather than git
- `internal/requirements`: permissive `requirements.yml` parser — modern and legacy forms, bare
  strings, `name`/`src` spellings, git URLs with ansible's comma-separated ref
- `internal/drift`: comparison of installed content against declarations
  - findings ordered worst-first: mutable source, unpinnable, version mismatch, undeclared,
    missing, unpinned
  - first-party roles reported as context rather than as drift
- `ansible-bom drift` command, with `--requirements` and `--fail-on-drift`
- `internal/purl`: the single construction site for provisional `pkg:ansible` identifiers, with a
  `kind=role` qualifier because the upstream proposal addresses collections only
- `internal/cyclonedx`: CycloneDX 1.6 emission
  - per-component assurance tier and vulnerability-coverage status, with the reason stated
  - content digest carried as a property, never as `hashes` — it is computed over the file
    manifest, not over a distributed artefact
  - dependency graph linking only components present in the BOM
  - `compositions` declaring the inventory incomplete whenever content could not be parsed
- `ansible-bom scan` command, with `--output` and `--fail-on-problems`
- `scripts/validate-bom.py`: schema conformance check against the official CycloneDX schema
- `internal/verify`: checks installed files against the checksums recorded at install time
  - verifies `FILES.json` against the digest `MANIFEST.json` records for it *before* trusting the
    per-file checksums it contains
  - roles are reported as unverifiable and never as verified
  - verified and unverifiable counts are kept separate so one cannot be read as the other
- `ansible-bom verify` command, with `--quiet` and `--exit-zero`; exits non-zero on failure by
  default, unlike the other commands
- CLI end-to-end tests covering all four commands, their flags and their exit codes
- exit status 2 for a malformed invocation, distinct from 1 for a failed operation
- GitHub Actions CI: build, gofmt, vet, race-enabled tests with coverage, govulncheck,
  CycloneDX schema conformance, and dependency review on PRs
- OpenSSF Scorecard workflow plus a weekly scheduled govulncheck
- Dependabot for Go modules and GitHub Actions, with a 7-day cooldown
- all actions SHA-pinned; read-only default token permissions; no credentials persisted
- `post-merge` hook (`scripts/sync-remotes.sh`) propagating a merged branch to every remote that
  already tracks it, so a pull request merged on one forge does not leave the other silently
  behind
- Upstream cataloger proposal opened at anchore/syft#5129
- Confirmed from `ansible-core` 2.20.0 source that `ansible-galaxy` has no extension point,
  upgrading a negative-evidence finding to a verified one

[Unreleased]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.4.1...HEAD
[0.4.1]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/jrjsmrtn/ansible-bom/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jrjsmrtn/ansible-bom/releases/tag/v0.1.0
