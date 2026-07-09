# scribe

Grammar checking and rephrasing for Claude Code — like Grammarly, but inside
your Claude Code session.

## What it does

- **`/scribe:grammar`** — on-demand grammar check and rephrase. Pass text, a file
  path, or run it with nothing to check the most recent prose in the
  conversation.
- **`grammar-review` skill** — auto-triggers when you paste or write your own
  prose (an email, message, draft) and ask for it to be reviewed before
  sending. It does not trigger on Claude's own generated content or on text
  pasted without review intent.

Both always respond with the corrected text first, followed by a short bullet
list of what changed and why. No diff markup, no issues-only mode.

## Install

```
/plugin marketplace add mstephenn/scribe
/plugin install scribe@scribe
```

## Local development

```
claude --plugin-dir ./scribe
```

(run from the directory containing your clone of this repo)

## License

MIT
