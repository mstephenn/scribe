# scribe — Claude Code Grammar/Rephrase Plugin

**Date:** 2026-07-09
**Status:** Approved

## Problem

There's no lightweight way to get Grammarly-style grammar checking and rephrasing
directly inside a Claude Code session — either on demand or automatically when
pasting prose that clearly wants review.

## Goals

- On-demand grammar/rephrase check via a slash command.
- Automatic check when the user pastes/writes their own prose with review intent
  (e.g. "can you check this email before I send it").
- Corrected text plus a short explanation of what changed.
- Publishable as a public, installable Claude Code plugin.

## Non-goals

- No external API calls or code — this is a prompt-only plugin; Claude Code itself
  is the engine.
- No file-scanning/repo-wide linting mode.
- Does not review or self-check Claude's own generated prose.
- No diff-markup or issue-only output modes.

## Architecture

Prompt-only Claude Code plugin, no external dependencies:

```
scribe/
  .claude-plugin/
    plugin.json               # plugin manifest
    marketplace.json          # self-hosted marketplace catalog entry
  commands/
    grammar.md                # /grammar slash command
  skills/
    grammar-review/
      SKILL.md                # auto-triggered skill
  README.md
```

## Components

### `/grammar` command (`commands/grammar.md`)

- Explicit, on-demand invocation: `/grammar <pasted text | file path | selection>`.
- Runs the shared grammar/rephrase check described below and returns output in
  the shared output format.

### `grammar-review` skill (`skills/grammar-review/SKILL.md`)

- Auto-triggers when the user pastes or writes their own prose *and* signals
  review intent (e.g. "does this read okay", "check this email", "can you review
  this message before I send it").
- Does **not** trigger on every paste, and does not trigger on Claude's own
  generated content (docs, READMEs, commit messages Claude writes as part of a
  task).

### Shared check behavior

Both the command and the skill apply the same rules, stated once and referenced
by both:

- Fix grammar, spelling, and punctuation errors.
- Tighten awkward or run-on phrasing.
- Preserve the original meaning, tone, and voice — don't over-formalize casual
  text.
- Leave code blocks and non-prose content untouched; only edit surrounding
  prose.

## Output format

Always:
1. The corrected/rephrased text.
2. A short bullet list of what changed and why (e.g. "fixed subject-verb
   agreement", "shortened run-on sentence").

No diff markup. No issues-only mode.

## Edge cases

- No prose detected → skill doesn't fire; command reports nothing to check.
- Text is already clean → say so briefly, don't force changes for the sake of
  changing something.
- Mixed code + prose input → only touch the prose portions.

## Distribution

- Public GitHub repo: `github.com/mstephenn/scribe`, created and pushed under
  the `mstephenn` GitHub account.
- Repo includes `.claude-plugin/marketplace.json` so it's immediately
  installable without waiting on review:
  ```
  /plugin marketplace add mstephenn/scribe
  /plugin install scribe@scribe
  ```
- Submission to the official Anthropic plugin directory
  (platform.claude.com/plugins/submit) is a manual follow-up step for the user
  after the repo is live — out of scope for this build.

## Testing / validation

Pure prompt content, so validation is manual:
- Run `claude --plugin-dir ./scribe` locally before publishing.
- Run `claude plugin validate` against the plugin directory.
- Try `/grammar` on: a typo-laden paragraph, an already-clean paragraph, and a
  mixed code+prose block.
- Paste a few review-intent messages ("can you check this email") and a few
  unrelated pastes to confirm the skill triggers appropriately and doesn't
  over-fire.
