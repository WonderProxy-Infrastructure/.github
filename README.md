# .github

<!-- soc2-badge:start -->
[![SOC 2: in scope](https://img.shields.io/badge/SOC%202-in%20scope-2ea44f)](https://github.com/organizations/WonderProxy-Infrastructure/settings/custom-properties)
<!-- soc2-badge:end -->

Organization-wide GitHub defaults for WonderProxy-Infrastructure, currently the default pull request template.

This repository is public, so don't put anything sensitive in it.

## Required workflows

`.github/workflows/require-trello-link.yml` checks that a PR's description links its Trello card (`https://trello.com/c/...`). The org ruleset "SOC 2 - protect default branch" requires it on every repo whose `soc2_scope` property is `in-scope`, so those repos don't need their own copy. Editing the description re-runs the check. Dependabot PRs are skipped.
