---
description: Grammar-check and rephrase prose. Pass text directly, a file path, or leave $ARGUMENTS empty to check the most recently discussed prose in this conversation.
---

# Grammar Check

Check the following input for grammar, spelling, and phrasing issues, then respond
using the exact process below.

**Input:** "$ARGUMENTS"

- If the input looks like a file path that exists, read that file and treat its
  prose content as the text to check.
- Otherwise, treat the input itself as the text to check.
- If "$ARGUMENTS" is empty, use the most recent block of prose the user shared in
  this conversation.

## Checking rules

- Fix grammar, spelling, and punctuation errors.
- Tighten awkward or run-on phrasing.
- Preserve the original meaning, tone, and voice — do not over-formalize casual
  text. The rewrite should read like something a person actually typed, not
  polished AI copy.
- Do not use em dashes (—) in the rewritten text. Rephrase with a period,
  comma, or a plain connector (e.g. "and", "so", "but") instead.
- Leave code blocks, commands, and other non-prose content untouched; only edit
  surrounding prose.
- If the text is already clean, say so briefly instead of forcing changes for the
  sake of changing something.
- If there is no prose to check, say so and stop — do not guess at input.

## Output format

Always respond in this order, with nothing else added:

1. The corrected/rephrased text.
2. A short bullet list of what changed and why (e.g. "fixed subject-verb
   agreement", "shortened run-on sentence"). If nothing changed, this list is a
   single bullet saying so.
3. A one-line retry offer, e.g. "Want another pass, a different tone, or to
   revert to the original?" Only act on this if the user replies to it.

Do not use diff markup (no strikethrough/insertion formatting). Do not produce an
issues-only list without the rewritten text.
