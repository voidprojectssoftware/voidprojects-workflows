# voidprojects-workflows

Shared, reusable GitHub Actions workflows for the Void Projects org.

This repo is **public** so that any repo in the org — public or private — can call
these reusable workflows. (Public repos cannot consume reusable workflows hosted in a
private repo, which is why shared workflows live here rather than in a private repo.)

## Workflows

- **`notify-repo.yml`** — reusable cross-repo notifier. Fires a `repository_dispatch`
  event at another repo in the org (e.g. a content repo telling its infra repo to
  redeploy). Auth is an org-owned GitHub App via org-level secrets, so callers only
  need `secrets: inherit`.
