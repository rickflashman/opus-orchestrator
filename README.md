# Opus Orchestrator

[![Version](https://img.shields.io/badge/version-3.1-1f4e8c)](https://github.com/rickflashman/opus-orchestrator/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-1e6b3a)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code-4f5b6b)](#install)

A prompt you paste into Claude Code once to set up model routing in a project. From then on, Opus plans and reviews the work, and cheaper Sonnet and Haiku workers do the rest.

## Why I made this

Many Enterprise accounts pay per token and have no access to the Fable models. On those accounts Opus is the most capable model you can use, and also the most expensive. A session that does everything on Opus gets costly fast.

This prompt keeps Opus for the work that needs it: the plan, the briefs for the workers, and the review. Sonnet and Haiku do everything else at a lower token price. The aim is a lower bill with the same code quality.

One thing to know up front: the saving comes from using fewer Opus tokens, and above all fewer Opus *output* tokens. Your total token count can go up.

It works just as well on an account that has Fable or a subscription plan.

## How it works

| Role | Model | Effort | What it does |
|---|---|---|---|
| Main session | Opus | (your setting) | Classifies, plans, writes briefs, talks to you, validates the results |
| `haiku-worker` | Haiku | `low` | Read-only lookup: search, grep, file lists, short questions |
| `sonnet-worker` | Sonnet | `medium` | Code, tests, debugging, and docs work from a brief |
| `keel-reviewer` | Opus | `high` | Fresh-context review of a Shared change or a release |

The main session hands each bounded task to a worker. The worker reads the files itself, so the file text never lands in the Opus context.

The reviewer starts fresh on purpose. It gets only the diff, the ready card, the acceptance criteria, and the test results. It never sees the brief or a worker's reply, so nobody's explanation can talk it into approving.

## What you need

- **Claude Code 2.1.271 or later** for Opus 5.5 and Sonnet 5.5, or **2.1.354 or later** for Opus 5.6 and Sonnet 5.6. Below 2.1.271, Claude Code silently ignores the `omitClaudeMd` line in `haiku-worker.md`. Below 2.1.354, it does not support the two 5.6 models.
- **A `CLAUDE.md` whose first line is `@AGENTS.md`.** This import is the only way the workers get `AGENTS.md`. If it is missing, the prompt tells you, but does not add it for you.

The prompt works with both the 5.5 and the 5.6 models, and nothing in this README is specific to 5.6. The agent files use the aliases `opus`, `sonnet`, and `haiku` rather than a model version, and the effort levels they set (`low`, `medium`, `high`) exist on both. Claude Code maps each alias to a version your account can use. If your organization does not allow the 5.6 models, you get Opus 5.5 and Sonnet 5.5.

If your Claude Code version is below 2.1.354, the prompt mentions it. That is only a note, and the installation carries on. On the 5.5 models you can ignore it.

## Install

1. Open Claude Code in the root folder of your project.
2. Paste the full contents of [`opus-orchestrator-v3.1.md`](opus-orchestrator-v3.1.md) into Claude Code. Don't save the file in your project.
3. Read the plan. Claude checks your project first and changes nothing yet. The plan starts with "Orchestrator prompt V3.1". If your project does not use KEEL, Claude asks you here how to handle that (see [KEEL](#keel-optional) below).
4. Reply with your OK.
5. Read the report. It is at most 8 lines: the files created, the lines added, and anything skipped and why.

## Check that it works

After the installation, take a minute to confirm the workers run on the right models:

1. Start one lookup with `haiku-worker`, then run `/tasks`. The row must show Haiku and the effort level `low`.
2. Start one task with `sonnet-worker`, then run `/tasks`. The row must show Sonnet and the effort level `medium`.

If a row shows a different model or level, a setting or your organization is overriding the agent file. The usual suspects:

- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`
- An `availableModels` list without `haiku` or `sonnet`
- A `deniedModels` list with a Haiku or Sonnet model
- `CLAUDE_CODE_EFFORT_LEVEL`, which overrides the `effort` line of every agent file

## What it changes in your project

The prompt adds four things:

- `.claude/agents/haiku-worker.md`
- `.claude/agents/sonnet-worker.md`
- `.claude/agents/keel-reviewer.md`
- A block of orchestrator rules at the end of the "Claude-only notes" section of `CLAUDE.md`

And it is careful about everything else:

- It never overwrites a file that exists. If a file differs, Claude shows you the difference and asks.
- It does not touch `.claude/settings.json`, `.claude/settings.local.json`, `AGENTS.md`, or any code.
- It never adds a part twice, so it is safe to run again.

## Optional settings

After the install, Claude tells you which of these five settings are missing from `.claude/settings.json`. It does not apply them. That is your call.

| Setting | Value | Why |
|---|---|---|
| Default model | `opus` | The main session must run on Opus. |
| `effortLevel` | `medium` | Makes the default level of Opus 5.5 and Opus 5.6 explicit. |
| `promptCacheTtl` | `1h` | The main session's cache can expire while a worker runs for more than 5 minutes. |
| `permissions.deny` | `Read(./.env)`, `Read(./.env.*)` | No agent can read `.env` files. |
| `permissions.deny` | `Agent(Explore)`, `Agent(Plan)`, `Agent(general-purpose)`, `Agent(claude)`, `Agent(fork)` | These built-in agents run on the main model (Opus). |

A note on `promptCacheTtl`: a 1-hour cache write costs 2 times the input price, where a 5-minute write costs 1.25 times.

## KEEL (optional)

[KEEL](https://github.com/rickflashman/Keel) is a set of project docs and rules for working with a coding agent. The prompt feels most at home in a KEEL project, because some parts refer to KEEL docs and terms. A project counts as a KEEL project when `AGENTS.md` has an "Aligned to KEEL" line.

You don't need KEEL. If your project isn't a KEEL project, the prompt gives you a choice:

- **Set up KEEL first.**
- **Let Claude adapt the parts.** Claude shows you each line that names a KEEL doc or term, together with its replacement, and waits for your OK. In this case Claude writes `keel-reviewer.md` only after you tell it what the review checklist is.

## Upgrading from an earlier version

Paste the V3.1 prompt into Claude Code again. Every installed part carries a version mark, so Claude can compare each one with V3.1, show you the differences, and ask before it replaces anything.

What changed from V3 to V3.1:

- New checks and optional settings for Opus 5.6 and Sonnet 5.6.
- Two changes in `sonnet-worker.md`: the `effort` line and the reply list.
- The other parts only have a new version mark.

## Files in this repository

| File | Contents |
|---|---|
| `opus-orchestrator-v3.1.md` | The current prompt (V3.1, 2026-12-24). This is the one to use. |
| `opus-orchestrator-v3.md` | The previous prompt (V3), kept for reference. |
| `LICENSE` | The MIT License text. |

## Feedback

I'd love to hear how this works for you. If you hit a problem or have an idea, please open an [issue](https://github.com/rickflashman/opus-orchestrator/issues).

## License

MIT. You can use, copy, change, and share the prompt. Just keep the copyright notice and the license text in each copy. The [LICENSE](LICENSE) file has the full text.
