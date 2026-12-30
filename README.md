# Opus Orchestrator

[![Version](https://img.shields.io/badge/version-3.1-1f4e8c)](https://github.com/rickflashman/opus-orchestrator/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-1e6b3a)](LICENSE)
[![Works with](https://img.shields.io/badge/works%20with-Claude%20Code-4f5b6b)](#install)

A prompt for Claude Code that adds a model routing rule to a project. Opus plans and controls the work. Haiku and Sonnet workers do the bounded tasks.

The goal is lower cost. The rule decreases the Opus tokens, and most of all the Opus output tokens. The total token count can go up.

## Design goal

Many Enterprise accounts pay for each token and cannot use the Fable models. On these accounts, Opus is the most capable model available, and Opus tokens have the highest price. A session that does all the work on Opus is expensive.

The prompt is designed for this situation. Opus does only the tasks that need Opus: the plan, the briefs, and the review. Sonnet and Haiku have a lower token price, and they do the other tasks. The aim is a lower cost with the same code quality.

You can also use the prompt on an account that has Fable or a subscription plan.

## How it works

| Role | Model | Effort | Task |
|---|---|---|---|
| Main session | Opus | (your setting) | Classifies, plans, writes briefs, talks to you, validates the results |
| `haiku-worker` | Haiku | `low` | Read-only lookup: search, grep, file lists, short questions |
| `sonnet-worker` | Sonnet | `medium` | Code, tests, debug, and docs work from a brief |
| `keel-reviewer` | Opus | `high` | Fresh-context review of a Shared change or a release |

The main session gives each bounded task to a worker. The worker reads the files, so the file text stays out of the Opus context. The reviewer gets only the diff, the ready card, the acceptance criteria, and the test results. It does not see the brief or a worker reply.

## Files in this repository

| File | Contents |
|---|---|
| `opus-orchestrator-v3.1.md` | The current prompt (V3.1, 2026-12-24). Use this file. |
| `opus-orchestrator-v3.md` | The previous prompt (V3). Kept for reference. |
| `LICENSE` | The MIT License text. |

## Supported models

The prompt works with the 5.5 models and with the 5.6 models.

- The agent files use the aliases `opus`, `sonnet`, and `haiku`. They do not name a model version.
- Claude Code gives each alias a model version that your account can use. If your organization does not allow the 5.6 models, the main session and the workers use Opus 5.5 and Sonnet 5.5.
- All effort levels in the agent files (`low`, `medium`, `high`) are available on the 5.5 models and on the 5.6 models.
- No setting in this README is only for the 5.6 models.

The `/tasks` check in "Make sure that it works" shows you the model of each worker.

## Requirements

- Claude Code 2.1.271 or later, if you use Opus 5.5 and Sonnet 5.5. Earlier versions ignore the `omitClaudeMd` line of `haiku-worker.md` and give no error.
- Claude Code 2.1.354 or later, if you use Opus 5.6 and Sonnet 5.6. Earlier versions do not support these 2 models.
- The prompt tells you if your version is below 2.1.354. This is a note, and the installation continues. If you use the 5.5 models, you can ignore the note.
- A `CLAUDE.md` file whose first line is `@AGENTS.md`. The workers get `AGENTS.md` only through this import.

## KEEL (optional)

[KEEL](https://github.com/rickflashman/Keel) is a set of project docs and rules for work with a coding agent. The prompt gives the best result in a KEEL project, because some parts refer to KEEL docs and terms. A project is a KEEL project if `AGENTS.md` has an "Aligned to KEEL" line.

You do not need KEEL. If the project is not a KEEL project, the prompt asks you to make a choice:

- Set up KEEL first.
- Let Claude adapt the parts. Claude shows you each line that names a KEEL doc or term, and its replacement. Claude waits for your OK.

## Install

1. Open Claude Code in the root folder of your project.
2. Paste the full contents of `opus-orchestrator-v3.1.md` into Claude Code. Do not save the file in your project.
3. Read the plan. Claude checks the project first and changes nothing. The plan starts with "Orchestrator prompt V3.1".
4. Reply with your OK.
5. Read the report. It has at most 8 lines and lists the files, the added lines, and the skipped parts.

## What the prompt adds

- `.claude/agents/haiku-worker.md`
- `.claude/agents/sonnet-worker.md`
- `.claude/agents/keel-reviewer.md`
- A block of orchestrator rules at the end of the "Claude-only notes" section of `CLAUDE.md`

## What the prompt does not change

- It does not overwrite a file that exists. If a file differs, Claude shows you the difference and asks.
- It does not change `.claude/settings.json`, `.claude/settings.local.json`, `AGENTS.md`, or any code.
- It does not add a part twice. You can run the prompt again safely.

## Make sure that it works

Do this check after the installation:

1. Start 1 lookup with `haiku-worker`.
2. Run `/tasks`. The row must show Haiku and the effort level `low`.
3. Start 1 task with `sonnet-worker`.
4. Run `/tasks`. The row must show Sonnet and the effort level `medium`.

If a row shows a different model or level, a setting or your organization overrides the agent file. These settings can cause this:

- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`
- An `availableModels` list without `haiku` or `sonnet`
- A `deniedModels` list with a Haiku or Sonnet model
- `CLAUDE_CODE_EFFORT_LEVEL`, which overrides the `effort` line of each agent file

## Optional settings

Claude tells you which of these 5 settings are missing from `.claude/settings.json`. Claude does not apply them. You decide.

| Setting | Value | Reason |
|---|---|---|
| Default model | `opus` | The main session must run on Opus. |
| `effortLevel` | `medium` | Makes the default level of Opus 5.5 and Opus 5.6 explicit. |
| `promptCacheTtl` | `1h` | The cache of the main session can expire while a worker runs for more than 5 minutes. |
| `permissions.deny` | `Read(./.env)`, `Read(./.env.*)` | No agent can read `.env` files. |
| `permissions.deny` | `Agent(Explore)`, `Agent(Plan)`, `Agent(general-purpose)`, `Agent(claude)`, `Agent(fork)` | These agents run on the main model (Opus). |

A 1-hour cache write costs 2 times the input price. A 5-minute cache write costs 1.25 times the input price.

## Upgrade from an earlier version

Paste the V3.1 prompt into Claude Code again. Each installed part has a version mark. Claude compares each part with V3.1, shows you each difference, and asks before it replaces a part.

Changes from V3 to V3.1:

- New checks and optional settings for Opus 5.6 and Sonnet 5.6.
- 2 changes in `sonnet-worker.md`: the `effort` line and the reply list.
- The other parts have only a new version mark.

## Feedback

Feedback is welcome. If you find a problem or have an idea, open an [issue](https://github.com/rickflashman/opus-orchestrator/issues).

## License

This repository uses the MIT License. You can use, copy, change, and share the prompt. Keep the copyright notice and the license text in each copy. See the [LICENSE](LICENSE) file for the full text.
