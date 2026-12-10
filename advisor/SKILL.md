---
name: advisor
description: "Use when the user asks to set up or consult an advisor, save tokens/limits by routing models, delegate searching to a fast explore/haiku agent, validate a plan before execution, break a recurring-error loop, or do a final review before marking a task complete. Covers the Sonnet(main)/Opus(advisor)/Haiku(search) routing pattern."
---

# Advisor & Search Optimization Strategy

Delegate by cost/capability instead of doing everything on the main model:

| Role | OpenCode form | Model here | Job |
| --- | --- | --- | --- |
| Main agent | `build` primary (session model) | your fast everyday model | Coding, running scripts, execution |
| Advisor | `advisor` subagent (`~/.config/opencode/agents/advisor.md`) | `freellmapi/claude-opus-4-5` | Planning checks, recurring errors, final review |
| Search | built-in `explore` subagent, model pinned in `~/.config/opencode/agents/explore.md` | `freellmapi/claude-haiku-4-5` | File search, directory scans, reading code/web |

> OpenCode has no `/advisor` command, `advisorModel` setting, or `CLAUDE_CODE_DISABLE_ADVISOR_TOOL` — those are Claude Code. The equivalents above are subagents with their own models. Swap the `freellmapi/...` IDs for `anthropic/claude-sonnet-...` / `anthropic/claude-opus-...` / `anthropic/claude-haiku-...` if you use Anthropic directly.

## When to consult the advisor

Launch the `advisor` subagent (pass it the plan, error output, or diff — not just a summary request) at exactly these moments:

1. **Before executing a non-trivial plan** — validate the approach before writing code.
2. **Recurring error** — the same failure repeats (2nd/3rd attempt). Stop retrying; give the advisor the error, what was tried, and the relevant code, and let it pick the new direction.
3. **Before marking a task complete** — final verification of the result against the request.

On request: if the user says "consult the advisor before you continue", launch it immediately, before further edits.

Do not consult it for trivial edits, lookups, or work already verified by a passing test.

## When to delegate search

Send file finding, code search, directory scans, and web reading to the `explore` subagent instead of reading files into the main context. Expect back: file paths, line numbers, short excerpts — then verify load-bearing claims yourself before acting on them.

## Model constraints

- Advisor model must be **equal to or stronger than** the main model. Never set Haiku (or any fast/small model) as advisor.
- If no stronger model is configured, say the advisor adds nothing and skip it rather than routing to an equal/cheaper model.

## Disable

Delete `~/.config/opencode/agents/advisor.md`, or add `"agents": {"advisor": {"disabled": true}}` to `~/.config/opencode/opencode.json`. Reloads apply live.

## Setup (already applied by this skill's install)

- `~/.config/opencode/agents/advisor.md` — read-only, Opus slot, review-only prompt.
- `~/.config/opencode/agents/explore.md` — read-only override of the built-in explore agent, Haiku slot.
- Main model unchanged: set `"model": "freellmapi/claude-sonnet-4-5"` in `~/.config/opencode/opencode.json` only if you want Sonnet-slot as default instead of `freellmapi/auto`.
