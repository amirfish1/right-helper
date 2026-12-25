# right-helper

Claude Code hands big jobs to helpers (subagents). By default a general-purpose helper runs on the same model as your main session, and its cache lasts 5 minutes. That costs you twice:

- Simple jobs run on Opus.
- Helpers that build code often wait more than 5 minutes for tests or a server. When they continue, they reload their whole context.

This plugin adds four helper types with the model and cache already set. Claude sees them each time it starts a helper and picks one by the job.

| Helper | Use it for | Model | Cache |
|---|---|---|---|
| `lookup` | Finding one fact or location | Haiku | 5 min |
| `analyst` | Grading, audits, reports, summaries | Sonnet | 5 min |
| `builder` | Routine code changes | Sonnet | 1 hour |
| `critical-builder` | Payments, permissions, data deletion, live messages | Opus | 1 hour |

## Install

Requires Claude Code 2.1.248 or later. In Claude Code, run:

```
/plugin marketplace add amirfish1/right-helper
/plugin install right-helper@right-helper
```

New sessions pick it up. There is nothing else to set. You can also ask for a type by name: "use the builder helper for this".

## Why not a 1-hour cache for every helper?

Saving to a 1-hour cache costs 2x the input price, against 1.25x for 5 minutes. It only pays back when a helper pauses for 5 to 60 minutes and then continues. Builders do that a lot. Lookups and grading finish quickly, so they would just cost more.

## What to expect

Replaying one heavy day of Opus 5.6 use with these rules gave an estimated 18% lower total cost at API list prices. That is a calculation from one person's day, not a measured result with the plugin installed. Your saving depends on how much of your work goes to helpers.

## Good to know

- Claude chooses the helper, so it can still pick `general-purpose`.
- Claude Code ignores the 1-hour setting while a subscription is running on usage credits.
- To change a model or cache, copy a file from `agents/` into `~/.claude/agents/` and edit it.

## Uninstall

```
/plugin uninstall right-helper@right-helper
```

MIT license.
