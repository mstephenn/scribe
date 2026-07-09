---
name: grammar-review
description: Use when the user pastes or writes their own prose (an email, message, paragraph, or document draft) and signals they want it reviewed before sending or publishing — phrases like "can you check this", "does this read okay", "review this email", "proofread this". Do not use for prose Claude itself generates, and do not use for text pasted without review intent (e.g. code, logs, quoted reference material, or text pasted purely for analysis/summarization).
---

# Grammar Review

When the user pastes or writes their own prose and asks for it to be reviewed
before sending or publishing, check it for grammar, spelling, punctuation, and
awkward phrasing, then respond using the process below.

## When this applies

- The text is the user's own writing (an email, Slack message, cover letter,
  documentation paragraph, etc.), not something Claude generated earlier in the
  conversation.
- The user's message signals review intent — e.g. "can you check this before I
  send it", "does this sound right", "proofread this", "help me tighten this
  up".

## When this does not apply

- Prose Claude itself wrote as part of a task (docs, READMEs, commit messages).
- Text pasted without review intent — e.g. pasted for summarization, analysis,
  translation, or as reference/quoted material.
- Code, logs, config, or other non-prose content.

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
- If the text is already clean, say so briefly instead of forcing changes for
  the sake of changing something.

## Output format

Always respond in this order, with nothing else added:

1. The corrected/rephrased text.
2. A short bullet list of what changed and why (e.g. "fixed subject-verb
   agreement", "shortened run-on sentence"). If nothing changed, this list is a
   single bullet saying so.
3. A one-line retry offer, e.g. "Want another pass, a different tone, or to
   revert to the original?" Only act on this if the user replies to it.

Do not use diff markup. Do not produce an issues-only list without the rewritten
text.
