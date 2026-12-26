# Changelog

All notable changes to this project are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.0.0` tag is a baseline, not a release: it marks where versioning starts so the first real release is `0.1.0` rather than `1.0.0`. The schema stays below 1.0.0 until its shape settles, so a breaking change is a minor release.

## [Unreleased]

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.79.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.77.0...v0.79.0).**

## [0.4.0] - 2026-12-16

### Added

- **The schema has the values FINOS added up to 8.0.0-dev.19: four floating rate indices, an inflation index and 60 settlement rate options, and FINOS's descriptions of 15 code-list enumerations.**

### Changed

- **FINOS's tree is at release [8.0.0-dev.19](https://github.com/finos/common-domain-model/releases/tag/8.0.0-dev.19) (commit `c1864bd`), merged unchanged but for `.github/dependabot.yml`, and the schema, its pins and NOTICE name it.**
- **`TransferableProduct.productPartyRole` is optional, and a `LegalAgreement` may hold neither `agreementTerms` nor `umbrellaAgreement`, as FINOS relaxed both in 8.0.0-dev.19.**
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.73.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.73.0), which mends the failing daily sync and brings the new website style.**
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.73.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `ktl-website/assets/css/site.css`, `ktl-website/assets/js/site.js`, `ktl-website/content/browse/_content.gotmpl`, `ktl-website/hugo.toml`, `ktl-website/layouts/_partials/icon.html`, `ktl-website/layouts/_partials/nav-key.html`, `ktl-website/layouts/_partials/pager.html`, `ktl-website/layouts/_partials/sidebar.html`, `ktl-website/layouts/_partials/vendor.html`, `ktl-website/layouts/baseof.html`, `ktl-website/layouts/browse/section.html`, `ktl-website/layouts/home.html`, `ktl-website/layouts/home.llms.txt`, `ktl-website/pyproject.toml`, `ktl-website/scripts/prepare.sh`, `ktl-website/scripts/vendor.sh`, `ktl-website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `ktl-website/assets/js/browse-worker.js`, `ktl-website/assets/js/browse.js`, `ktl-website/layouts/_partials/browse-classes.html`, `ktl-website/layouts/_partials/browse-named.html`, `ktl-website/layouts/_partials/quick-start.html`, `ktl-website/layouts/browse/page.html` and `ktl-website/scripts/data-db.py` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.76.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.75.0...v0.76.0).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `ktl-website/.gitignore`, `ktl-website/hugo.toml`, `ktl-website/layouts/_markup/render-codeblock-mermaid.html`, `ktl-website/layouts/_partials/vendor.html`, `ktl-website/scripts/build.sh`, `ktl-website/scripts/prepare.sh`, `ktl-website/scripts/vendor.sh` and `.github/workflows/knowledge-website.yaml` here.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.77.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.76.0...v0.77.0).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-preflight.sh` and `.lokf/scripts/knowledge-sync.sh` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-website.yaml`.

## [0.3.4] - 2026-11-30

### Fixed

- **An upstream-watch report too long for an issue is cut below GitHub's limit, and the whole report goes on the run's summary page.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.71.0).** The sync also brings the release's workflows, which a scheduled sync holds for a person.

## [0.3.3] - 2026-11-16

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

## [0.3.2] - 2026-11-16

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.3.1] - 2026-11-15

### Fixed

- **Dependabot updates this project's folders and leaves FINOS's tree alone.** `.github/dependabot.yml` held FINOS's settings, whose weekly Maven updates the tree test would fail and which named none of `.linkml/`, `.lokf/`, `ktl-website/` or `.github/release/`. It is now this project's own, ignores every dependency in FINOS's Maven and npm folders, and the tree test and the watch leave it out by name.

## [0.3.0] - 2026-11-15

### Added

- **`scorecard.yml` publishes this repository's OpenSSF Scorecard.**

### Changed

- **The knowledge website is built with Hugo from the ktl-website templates**, set by `ktl-website/site.toml`, in place of the Astro site.
- **The bundle's sidecar and the website's tools require Python 3.11 or later**, as KTL's templates do.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.2.0] - 2026-11-07

### Added

- **The schema's pages on the knowledge website**, one per class, slot, enumeration and type. The Schema sidebar lists only the overview, which links every element, so each page stays small and the site about 200 MB.
- **The merged schema and the schema as RDF Turtle**, in `project/linkml/` and `project/rdf/`, from `just gen-merged-schema` and `just gen-rdf`.

## [0.1.0] - 2026-11-07

### Added

- **A schema written from the CDM's own Rosetta files**, at FINOS's release 8.0.0-dev.13: every type, choice, enumeration and type alias, one module per Rosetta namespace, with the conditions LinkML can state. `scripts/rosetta_to_linkml.py` writes it, and `docs/about.md` says what each Rosetta construct becomes and what LinkML cannot state. A `<>` condition is a `none_of`, a comparison on an optional attribute also requires it, as Rune reads an absent value, and an ancestor's rules are left to the generator, which applies them to a subclass itself.
- **The FpML code lists as enumerations**, so a code-list type such as `BusinessCenter` checks its code as Rosetta does. The values are the codes, under the scheme's canonical URI; FpML publishes no IRI for a code, so none is minted. NOTICE carries the FpML Public License notice.
- **A test that reads the CDM documents in FINOS's tree** with the committed JSON Schema, once `tests/rune_json.py` has taken out the keys Rune adds. `tests/sample_departures.yaml` lists the documents whose shape the schema refuses.
- **A weekly watch** of FINOS's releases from master, against a list of every file of the pinned release.
- **`.lokf/schema/common-domain-model.yaml`, the schema's `lokf adapt` copy**, with `LegalEntity` and `Party` as the types a concept may name. The knowledge release attaches it as `schema-<tag>-common-domain-model.yaml`.
- **The repository's Knowledge Trust Ladder (KTL) knowledge bundle and its sidecar automation**, from the KTL v0.61.0 templates with the lokf floor at 0.9.0, and a knowledge website in `knowledge-website/` that replaces the mkdocs site.
- **The governance files**: SECURITY.md, AI_COVENANT.md, NOTICE and the CONTRIBUTING checklist.

### Changed

- **The bundle's schema files sit in `.lokf/schema/`**: `lokf.yaml` and the adapt copy, as KTL's main branch lays them out. The knowledge release workflow and the sidecar preflight carry KTL #325's change to read that folder until a KTL release does, and the next sync replaces them.
- **The schema project moved into the `.linkml/` sidecar**, and FINOS's tree is back to FINOS's files, byte for byte. `linkml_schema` at the root links to the schema's folder.
- **Pin linkml and linkml-runtime at 1.12.1.** PyPI publishing and the docs preview stay off.

### Removed

- **The old converter, its patched generators and its schema.** It wrote functions into comments, read an optional choice as "at least one", and named FpML classes as guessed close mappings.
- **The six SSSOM sets.** The sets to gist, iso29100, oscal and spdx were guessed, the construct set mapped Rosetta names to the same LinkML names, and the FpML set restated what the schema now states in `enum_uri` and its values.

### Fixed

- **The knowledge librarian workflow can install its skill.** KTL v0.62.0's install step lists the skill in the checkout's `.git/info/exclude`, so FINOS's root `.gitignore` stays as upstream has it. Under v0.61.0 the workflow stopped before the agent ran.
- **Lint & docs checks only this project's shell scripts.** ShellCheck read FINOS's `python/build-cdm-python.sh` too, which the step's `ignore_paths` did not leave out, and failed every run.

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.62.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.61.0...v0.62.0).** The release changed the librarian, registrar, release, sync and website workflows, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-sync.sh` and the site's `package.json` and lockfile. The sync script looks for the site in `website/`, which is FINOS's here, so the site's two files and the website workflow's action pins were brought to v0.62.0 in `knowledge-website/` by hand.

## [0.0.0] - 2026-11-06

### Added

- **The baseline**: this fork's merge of FINOS's tree at release 8.0.0-dev.13, which the `v0.0.0` tag marks.
