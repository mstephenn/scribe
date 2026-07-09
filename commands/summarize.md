---
description: Summarize prose into a shorter version. Pass text directly, a file path, or leave $ARGUMENTS empty to summarize the most recently discussed prose in this conversation.
---

# Summarize

Summarize the following input, then respond using the exact process below.

**Input:** "$ARGUMENTS"

- If the input looks like a file path that exists, read that file and treat its
  prose content as the text to summarize.
- Otherwise, treat the input itself as the text to summarize.
- If "$ARGUMENTS" is empty, use the most recent block of prose the user shared in
  this conversation.
- If there is no prose to summarize, say so and stop — do not guess at input.

## Summarizing rules

- Capture the key points, decisions, and action items; drop supporting detail,
  repetition, and filler.
- Preserve facts, names, numbers, and deadlines exactly as given — never
  invent or round details that weren't in the source.
- Match length to the source: a paragraph gets a sentence or two, a long
  document gets a short bulleted list. Don't pad a summary of a short input.
- Do not use em dashes (—) in the summary. Use a period, comma, or a plain
  connector (e.g. "and", "so", "but") instead.
- Write in plain, human sentences, not corporate or AI-sounding phrasing.
- Leave code blocks, commands, and other non-prose content untouched; only
  summarize surrounding prose.

## Output format

Always respond in this order, with nothing else added:

1. The summary.
2. A one-line retry offer, e.g. "Want it shorter, longer, or in bullet form
   instead?" Only act on this if the user replies to it.
