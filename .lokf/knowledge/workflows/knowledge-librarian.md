---
type: Service
id: https://w3id.org/lmodel/cis-controls/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge Librarian (knowledge-librarian.yaml)
description: "The Knowledge Librarian workflow, `.github/workflows/knowledge-librarian.yaml`: it fires every day at 05:17 UTC, one line per weekday, but a scheduled run goes ahead only on this repository's own day; once `KNOWLEDGE_LIBRARIAN_ENABLED` is true it runs an agent with the ktl-librarian skill, installed from the `ktl` package `.lokf/pyproject.toml` pins, in a read-only job, applies the resulting patch on a separate clean checkout, opens a review pull request from a job that runs no agent, and writes a run record to the `knowledge-run-records` branch."
resource: .github/workflows/knowledge-librarian.yaml
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:57:06Z"
status: draft
---

# Knowledge Librarian (knowledge-librarian.yaml)

`.github/workflows/knowledge-librarian.yaml` is the workflow named "Knowledge Librarian", a copy of the ktl-sidecar template. It fires every day at 05:17 UTC, one cron line per weekday, and by hand, and does nothing until the repository variable `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.[^knowledge-librarian.yaml] A scheduled run goes ahead only on the weekday `KNOWLEDGE_LIBRARIAN_DAY` names, or else the weekday the repository's numeric ID picks, so that repositories sharing one agent account spread their runs across the week; a run a person starts goes ahead on any day.

Six jobs, for least privilege. Its `earlier` job finds a pull request it opened before, so it never opens a second one, and reads what a person declined. Its `refresh` job installs the ktl-librarian skill from the `ktl` package that `.lokf/pyproject.toml` pins and `.lokf/uv.lock` holds by hash, runs the agent through `.lokf/scripts/knowledge-librarian.sh` under a read-only token with no git credentials on disk, and hands on the patch it wrote. Its `apply` job, on a runner the agent never shared, applies that patch with the default branch's own pen and toolkit and validates the result. Its `publish` job runs no agent: it alone holds a token that can write, and it pushes the branch and opens the review pull request. Its `record` job, read-only and with no agent, writes a run record naming the skill, model, harness and commit and which checks ran; its `keep` job commits that record to the branch `knowledge-run-records`, under `.lokf/runs/`, outside any pull request. A scheduled week with nothing waiting for the librarian runs no agent.

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment, the on key and the jobs
