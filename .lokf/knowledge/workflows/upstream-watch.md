---
type: Service
id: https://w3id.org/lmodel/cis-controls/knowledge/workflows/upstream-watch
genre: reference
title: Upstream watch (upstream-watch.yaml)
description: "The Upstream watch workflow, `.github/workflows/upstream-watch.yaml`: every Monday at 07:00 UTC and by hand, its cis-pages job runs `scripts/check_upstream_release.py` against CIS's pages for the CIS Controls, and opens, updates or closes the issue titled Upstream watch: the CIS Controls have changed; a source that fails to answer two weeks running counts as a finding, one week alone does not."
resource: .github/workflows/upstream-watch.yaml
sources:
  - id: upstream-watch.yaml
    resource: .github/workflows/upstream-watch.yaml
    title: the header comment, the on key and the jobs
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:57:06Z"
status: draft
---

# Upstream watch (upstream-watch.yaml)

`.github/workflows/upstream-watch.yaml` is the workflow named "Upstream watch". It runs every Monday at 07:00 UTC and by hand, since nothing in a pull request can change what it checks.[^upstream-watch.yaml] Its one job, `cis-pages`, reads the checkout and holds `issues: write`, to open, update or close the finding's issue, and `actions: read`, to read whether last week's scheduled run met the same finding. It runs `scripts/check_upstream_release.py` on the runner's Python and gives it no token. The script exits 2, not 1, when nothing else needs a person but a source did not answer, such as a blocked reader or a timeout. `.github/scripts/report-issue.sh` then tolerates one such week: it warns and passes, and opens or comments on the issue titled "Upstream watch: the CIS Controls have changed" only on a real finding, or when the same source still has not answered the week after. A run that finds nothing, or whose once-unanswered source now answers, closes the issue if one is open. [Update the upstream pins](../playbooks/update-upstream-pins.md) says what each finding asks for.

[^upstream-watch.yaml]: .github/workflows/upstream-watch.yaml, the header comment, the on key and the jobs
