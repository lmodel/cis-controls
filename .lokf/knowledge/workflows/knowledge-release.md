---
type: Service
id: https://w3id.org/lmodel/cis-controls/knowledge/workflows/knowledge-release
genre: reference
title: Knowledge Release (knowledge-release.yaml)
description: "The Knowledge Release workflow, `.github/workflows/knowledge-release.yaml`: dispatched with a release's tag, or started by a published release once `KNOWLEDGE_RELEASE_ENABLED` is true, its pack job attaches the bundle zip, the domain schema as `schema-<tag>-cis-controls.yaml` and an evidence table, each with its checksum, when the bundle or the schema changed or `force` is set; a Microsoft 365 Copilot skill zip joins them only once `KNOWLEDGE_M365_ENABLED` is true."
resource: .github/workflows/knowledge-release.yaml
sources:
  - id: knowledge-release.yaml
    resource: .github/workflows/knowledge-release.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:57:06Z"
status: draft
---

# Knowledge Release (knowledge-release.yaml)

`.github/workflows/knowledge-release.yaml` is the workflow named "Knowledge Release", a copy of the ktl-sidecar template. It runs when dispatched by hand with a tag, and on each published release once the repository variable `KNOWLEDGE_RELEASE_ENABLED` is `true`.[^knowledge-release.yaml] Its `pack` job resolves the tag, and under a read-only token validates the bundle against the domain schema, runs the conventions script, and builds:

- the bundle zip;
- the schema copy named `schema-<tag>-cis-controls.yaml`, with its `.sha256`, when `.lokf/justfile` names a domain vocabulary;
- an evidence table, `evidence-<tag>-cis-controls.tsv`, one row per concept's `generated` record and `verified` event, when the sidecar's `knowledge-report.sh` supports it;
- one Copilot skill zip per instructions file under `.lokf/m365/`, only once the repository variable `KNOWLEDGE_M365_ENABLED` is `true`.

The `pack` job skips a release whose bundle and schema match the last one released, unless `force` is set. Its `attach` job alone can write: it uploads the assets to the release and signs each with a build-provenance attestation, `provenance-<tag>-cis-controls.intoto.jsonl`. `KNOWLEDGE_RELEASE_NAME` names the assets when the repository's name is not wanted.

[^knowledge-release.yaml]: .github/workflows/knowledge-release.yaml, the header comment, the on key and the jobs
