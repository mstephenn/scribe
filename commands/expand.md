---
description: Expand terse or short prose into a more detailed version. Pass text directly, a file path, or leave $ARGUMENTS empty to expand the most recently discussed prose in this conversation.
---

# Expand

Expand the following input into a more detailed version, then respond using the
exact process below.

**Input:** "$ARGUMENTS"

- If the input looks like a file path that exists, read that file and treat its
  prose content as the text to expand.
- Otherwise, treat the input itself as the text to expand.
- If "$ARGUMENTS" is empty, use the most recent block of prose the user shared in
  this conversation.
- If there is no prose to expand, say so and stop — do not guess at input.

## Expanding rules

- Add the context, reasoning, or explanation a reader would need to fully
  understand the point being made, not filler words or padding.
- Do not invent facts, numbers, names, or claims that aren't implied by the
  source — expand on what's there, don't fabricate new content.
- Preserve the original meaning, tone, and voice. Casual input should expand
  into more detailed but still casual prose, not a formal document.
- Do not use em dashes (—) in the expanded text. Use a period, comma, or a
  plain connector (e.g. "and", "so", "but") instead.
- Write like a person elaborating on their own point, not AI-generated
  padding.
- Leave code blocks, commands, and other non-prose content untouched; only
  expand surrounding prose.

## Output format

Always respond in this order, with nothing else added:

1. The expanded text.
2. A short bullet list of what was added and why (e.g. "added the deadline
   context", "spelled out the reasoning behind the decision").
3. A one-line retry offer, e.g. "Want it even more detailed, or scaled back a
   bit?" Only act on this if the user replies to it.
