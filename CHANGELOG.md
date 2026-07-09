# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-07-09

### Added

- `/scribe:grammar` command — on-demand grammar check and rephrase. Accepts
  pasted text, a file path, or no argument (checks the most recent prose in
  the conversation).
- `grammar-review` skill — auto-triggers when the user pastes or writes their
  own prose and signals review intent (e.g. "check this email before I send
  it"). Does not trigger on Claude's own generated content or on unrelated
  pastes.
- Shared output format for both: corrected text first, then a bullet list of
  what changed and why. No diff markup, no issues-only mode.
- Self-hosted marketplace catalog (`.claude-plugin/marketplace.json`) for
  installation via `/plugin marketplace add mstephenn/scribe`.
- MIT license.

[0.1.0]: https://github.com/mstephenn/scribe/releases/tag/scribe--v0.1.0
