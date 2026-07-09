# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.3.0] - 2026-07-09

### Added

- `/scribe:summarize` command — condenses prose down to key points, decisions,
  and action items. Accepts pasted text, a file path, or no argument (uses the
  most recent prose in the conversation).
- `/scribe:expand` command — elaborates terse or short prose into a more
  detailed version, adding context and reasoning without inventing facts.
  Same input handling as the other commands.
- Both share the em-dash-free, human-sounding output style and end-of-response
  retry offer introduced in 0.2.0.

## [0.2.0] - 2026-07-09

### Changed

- Rewrites no longer use em dashes; phrasing is rephrased with periods,
  commas, or plain connectors instead.
- Output now reads more like natural human writing rather than polished AI
  copy, for both `/scribe:grammar` and the `grammar-review` skill.
- Both now end with a one-line offer to retry, use a different tone, or
  revert to the original, acted on only if the user replies.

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
