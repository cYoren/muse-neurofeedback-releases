# Muse Neurofeedback releases: agent guide

> Status: current. Last verified: 2026-12-25. Owner: docs index and write
> rules for this repo. This file is the docs index: the only other doc is
> `README.md` (current, user-facing).

This repo holds downloadable installers only. It is a publishing target,
not a source repo: installers are built and published by the release
workflow in the private `cYoren/muse-neurofeedback` repo, which also owns
the version (its `pyproject.toml`), product facts, protocol docs and
install guidance.

## Docs write rules

- One canonical owner per fact, and almost none of them live here: version
  and product facts in `cYoren/muse-neurofeedback`, published installer
  state in this repo's GitHub Releases. Never copy a version, installer
  name, platform claim or download state into prose here; point at the
  Releases page or the source repo instead.
- No new guidance doc in this repo. Guidance belongs in the source repo;
  a doc added here would drift from its owner. If a doc is ever truly
  needed here, it needs in the same PR: an entry in the index above, a
  status header (current, superseded, archived or historical, plus last
  verified), an owner, and a supersedes or expiry line.
- Snapshot types (audit, plan, handoff, status) do not live in this repo.
- Release assets and release notes are generated publishing output: never
  hand-edit them to fix a doc problem; fix the source repo and republish.
- `README.md` is user-facing: status header as an HTML comment only.
- No secrets or credential values in docs. Names of secrets only.
