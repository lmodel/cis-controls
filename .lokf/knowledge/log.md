# Change Log

## 2027-01-01

* **Changed**: Upstream watch now tolerates one week a source does not answer before it counts as a finding, and closes its issue once the check passes, as `.github/workflows/upstream-watch.yaml` and `.github/scripts/report-issue.sh` do since #46.
* **Changed**: `scripts/check_upstream_release.py` now exits 2, not 1, when a source merely does not answer, and Upstream watch tolerates one such week before it opens an issue, since #46.
* **Changed**: Security policy follows SECURITY.md: the knowledge release attaches two assets by default, not three, with the Copilot skill zip now gated by `KNOWLEDGE_M365_ENABLED`.
* **Changed**: Test data and tests notes the eleven cases `tests/test_watch.py` added for which failures its `_unanswered` helper counts as no answer, since #46.
* **Changed**: Generated artefacts adds `project/linkml/` and `project/rdf/`, written by the `gen-merged-schema` and `gen-rdf` recipes `project.justfile` added (#16), which no concept named.
* **Changed**: Knowledge Registrar's weekly schedule moved off the start of the hour, to 06:17 UTC, where GitHub delays scheduled runs less.
* **Changed**: Knowledge Librarian now fires daily and runs on one weekday of the repository's own, installs the ktl-librarian skill from the `ktl` package rather than a pinned skills-repository ref, and writes a run record to `knowledge-run-records` through two added jobs, `record` and `keep`.
* **Changed**: Knowledge sync now runs daily, not weekly, and syncs from a package index's `ktl` release rather than reading a GitHub release's manifest directly; its former `review` job is gone, replaced by a held `knowledge-sync-workflows` artifact a person applies by hand.
* **Changed**: Knowledge Release's Copilot skill zip is now opt-in behind `KNOWLEDGE_M365_ENABLED`, not attached by default, and the workflow now also packs an evidence table and signs every asset with a build-provenance attestation.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The knowledge website workflow and the concepts that name the site's build describe the Hugo build that replaced the Astro one.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `cis-controls.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-10-31

* **Changed**: the 18 Control concepts give each Control's title and description from the edition file, in the project's own words, and no longer say it is named by its number alone.
* **Changed**: Control says the bundle names each Control by its number and by the title the edition file gives it.
* **Changed**: Test data and tests adds `tests/test_edition.py`, which v0.2.0 added, and counts six tests in `tests/test_data.py`.
* **Changed**: Knowledge sources lists the edition file, `src/cis_controls/data/`, and the concepts it yields.
* **Added**: The edition file, from `src/cis_controls/data/cis-controls-8.1.2.yaml`, which v0.2.0 added.
* **Changed**: the 18 Control concepts and the licence policy now point to the edition file, `src/cis_controls/data/cis-controls-8.1.2.yaml`, which describes each Control and Safeguard in the project's own words; no Control's counts changed.
* **Prose**: reworded 9 concept bodies in plain English, splitting long sentences and blocks. No fact, link, number or frontmatter changed.
* **Changed**: `tests/test_data.py` now checks that no example repeats a Control or Safeguard identifier, so the validate-data playbook and the test-data concept say it checks all three rules.
* **Changed**: the security policy now names the three assets a release carries, as SECURITY.md does.
* **Changed**: the Controls and Safeguards are named by CIS's own numbers, such as "4" and "4.1", as the schema now names them.

## 2026-10-30

* **Prose**: reworded 35 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Added**: cis-controls LinkML schema, from `src/cis_controls/schema/cis_controls.yaml`.
* **Added**: Generated artefacts, from the justfile, `.linkml/generators.yaml` and `project/`.
* **Added**: Test data and tests, from `tests/`.
* **Added**: Control 1, from CIS's guide at v8.1.2.
* **Added**: Control 2, from CIS's guide at v8.1.2.
* **Added**: Control 3, from CIS's guide at v8.1.2.
* **Added**: Control 4, from CIS's guide at v8.1.2.
* **Added**: Control 5, from CIS's guide at v8.1.2.
* **Added**: Control 6, from CIS's guide at v8.1.2.
* **Added**: Control 7, from CIS's guide at v8.1.2.
* **Added**: Control 8, from CIS's guide at v8.1.2.
* **Added**: Control 9, from CIS's guide at v8.1.2.
* **Added**: Control 10, from CIS's guide at v8.1.2.
* **Added**: Control 11, from CIS's guide at v8.1.2.
* **Added**: Control 12, from CIS's guide at v8.1.2.
* **Added**: Control 13, from CIS's guide at v8.1.2.
* **Added**: Control 14, from CIS's guide at v8.1.2.
* **Added**: Control 15, from CIS's guide at v8.1.2.
* **Added**: Control 16, from CIS's guide at v8.1.2.
* **Added**: Control 17, from CIS's guide at v8.1.2.
* **Added**: Control 18, from CIS's guide at v8.1.2.
* **Added**: Control, a glossary term, from CIS's pages and the schema.
* **Added**: Safeguard, a glossary term, from CIS's pages and the schema.
* **Added**: Implementation Group, a glossary term, from CIS's pages and the schema.
* **Added**: Asset class, a glossary term, from CIS's pages and the schema.
* **Added**: Security function, a glossary term, from CIS's pages and the schema.
* **Added**: CIS Critical Security Controls, Version 8.1, the guide the schema renders.
* **Added**: CIS's pages on the CIS Controls, which the schema cites.
* **Added**: Scope, influences and mappings, from the README, the changelog and `docs/about.md`.
* **Added**: Element names and the shared namespace, from `docs/about.md`, `.linkmllint.yaml` and the README.
* **Added**: Regenerate and test after a schema change, from CONTRIBUTING.md and the justfiles.
* **Added**: Cut a release, from `.releaserc.json`, the changelog and CONTRIBUTING.md.
* **Added**: Update the upstream pins, from `scripts/check_upstream_release.py`.
* **Added**: Validate data against the schema, from `docs/index.md`.
* **Added**: AI covenant, from `AI_COVENANT.md`.
* **Added**: License and attribution, from NOTICE, LICENSE and the README.
* **Added**: Security policy, from SECURITY.md and the Dependabot settings.
* **Added**: Documentation site, from `website/`.
* **Added**: Knowledge Librarian (knowledge-librarian.yaml), from `.github/workflows/knowledge-librarian.yaml`.
* **Added**: Knowledge Registrar (knowledge-registrar.yaml), from `.github/workflows/knowledge-registrar.yaml`.
* **Added**: Knowledge Release (knowledge-release.yaml), from `.github/workflows/knowledge-release.yaml`.
* **Added**: Knowledge sync (knowledge-sync.yaml), from `.github/workflows/knowledge-sync.yaml`.
* **Added**: Knowledge website (knowledge-website.yaml), from `.github/workflows/knowledge-website.yaml`.
* **Added**: Lint & docs (lint-and-docs.yaml), from `.github/workflows/lint-and-docs.yaml`.
* **Added**: Build and test (main.yaml), from `.github/workflows/main.yaml`.
* **Added**: Semantic release (semantic-release.yml), from `.github/workflows/semantic-release.yml`.
* **Added**: Upstream watch (upstream-watch.yaml), from `.github/workflows/upstream-watch.yaml`.
* **Added**: Knowledge sources map, the first scrape map of this repository.
* **Removal**: Example Service A, the sidecar's placeholder, now that real concepts stand in its place.
* **Removal**: Example Service B, the sidecar's placeholder, now that real concepts stand in its place.
* **Initialization**: Scaffolded the LOKF bundle for cis-controls with placeholder
  services. Real concepts to follow.
