---
type: Service
id: https://w3id.org/lmodel/cis-controls/knowledge/workflows/knowledge-sync
genre: reference
title: Knowledge sync (knowledge-sync.yaml)
description: "The Knowledge sync workflow, `.github/workflows/knowledge-sync.yaml`: each day at 04:10 UTC and by hand, it reads the `ktl` pin in `.lokf/pyproject.toml` against the package index, and once a newer release exists, moves the sidecar's copies and the pin through one pull request opened with the `KNOWLEDGE_SYNC_TOKEN` secret; a release's own changes to the workflow files are held as a run artifact for a person to apply by hand."
resource: .github/workflows/knowledge-sync.yaml
sources:
  - id: knowledge-sync.yaml
    resource: .github/workflows/knowledge-sync.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:57:06Z"
status: draft
---

# Knowledge sync (knowledge-sync.yaml)

`.github/workflows/knowledge-sync.yaml` is the workflow named "Knowledge sync", a copy of the ktl-sidecar template. It runs each day at 04:10 UTC, so a release reaches this host within a day, and by hand, naming a tag to sync to.[^knowledge-sync.yaml]

Four jobs, for least privilege. Its `earlier` job reads the `ktl` pin out of `.lokf/pyproject.toml`, the newest release the package index offers, and the state of this workflow's own branch and last pull request, with a token that reads the repository and its pull requests. Its `sync` job, under a read-only token with no git credentials on disk, runs `.lokf/scripts/knowledge-sync.sh` to move the pin, relock, and copy the release's templates as data from the locked package, then hands the change on as a patch artifact with its SHA-256. Its `lock` job checks that patch against the default branch's own copy of the script and has uv resolve the lock again from the index. Its `publish` job alone holds a write token: it takes the checked patch, opens or refreshes one pull request with the `KNOWLEDGE_SYNC_TOKEN` secret, and writes the pull request's body from it; without the secret, it attaches the patch to the run instead and opens nothing.

The three jobs that reach the package index run in the `knowledge-sync` Environment, for the private index credentials `UV_INDEX_KNOWLEDGE_USERNAME` and `UV_INDEX_KNOWLEDGE_PASSWORD`. A release's own changes to the workflow files are never pushed, since a pushed branch could read secrets and raise its own token; they are held as the run artifact `knowledge-sync-workflows` instead, for a person to read and apply by hand. One pull request stays open at a time, refreshed until merged; a tag whose pull request a person closed without merging is not proposed again until the pin moves or a reader asks again.

[^knowledge-sync.yaml]: .github/workflows/knowledge-sync.yaml, the header comment, the on key and the jobs
