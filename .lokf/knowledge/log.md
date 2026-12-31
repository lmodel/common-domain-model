# Change Log

## 2026-12-21

* **Changed**: the pinned FINOS release moved from 8.0.0-dev.13 to 8.0.0-dev.19 (commit c1864bdd1c8a, 11 December 2026), as `.linkml/upstream/pin.yaml` and `.linkml/NOTICE` now state.
* **Changed**: `knowledge-sync.yaml` runs daily (`cron: "10 4 * * *"`), not weekly as the description said.
* **Changed**: `main.yaml` only runs the full `just test` (the ten-minute `gen-project` regeneration) on Python 3.13; the other four matrix versions run `just _test-python _test-examples` instead, per the workflow's `if: matrix.python-version` guards.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: FINOS's tree is unchanged but for `.github/dependabot.yml`, which now holds this project's Dependabot settings.
* **Changed**: the site moved from `knowledge-website/` to `ktl-website/`, and Hugo builds it.

## 2026-11-06

* **Changed**: the adapt copy moved to `.lokf/schema/common-domain-model.yaml`, beside `.lokf/schema/lokf.yaml`.
* **Changed**: the converter now states `<>` as a `none_of`, requires an optional attribute it compares, and leaves an ancestor's rules to the generator; the FpML code lists carry their codes alone, under the FpML Public License.
* **Prose**: reworded 4 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: [Knowledge sources](playbooks/knowledge-sources.md) and the first concepts of the bundle, derived from the schema project, its workflows, the site and FINOS's Rosetta model, with the map of knowledge sources; the sidecar's two example services are gone.
* **Removal**: the sidecar's placeholder service; the concepts above describe the repository instead.
* **Initialization**: Scaffolded the LOKF bundle for common-domain-model with placeholder
  services. Real concepts to follow.
