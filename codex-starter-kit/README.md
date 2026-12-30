# Portfolio Analyser: agent scrum team starter kit

A lean Scrum team for Codex. You approve three things: the backlog, the design and the finished work.

## The team
| Role | Where it lives |
|---|---|
| You: sponsor and approver | |
| Delivery lead (Scrum Master) | the main Codex session, via `AGENTS.md` |
| Product Owner, Architect, UX Designer | `.codex/agents/` |
| Back-end and front-end developers | `.codex/agents/` |
| Code Reviewer and QA Engineer | `.codex/agents/` |

## The prompts (type these in Codex)
They are skills in `.agents/skills/`. Each runs only when you name it.

| Command | Does | Stops for you |
|---|---|---|
| `$refine` | Writes and orders stories | Gate 1: backlog |
| `$plan-sprint 1` | Plans and designs the sprint | Gate 2: design |
| `$build-story STORY-001` | Develop, review, test | Only if stuck |
| `$sprint-review` | Demo and results | Gate 3: merge |
| `$retro` | Improves the prompts | Each change |
| `$fix-bug ...` | Reproduce, fix, verify | Before merge |
| `$spike ...` | Research a choice | Your decision |

## Get started
1. Install the Codex CLI, a current Java JDK (21 or newer LTS), Maven, Node.js and Git.
2. Copy this folder out of the repository into a new project folder. The `.codex` and `.agents` folders are hidden by default (on a Mac press Cmd+Shift+. to see it).
3. In a terminal, inside the folder: `git init -b main`, `git add -A`, `git commit -m "Starter kit"`, then `codex`. Trust the folder when asked, so the project agents load.
4. Check that `/skills` lists the seven prompts.
5. Run `$refine`, then `$plan-sprint 1`, `$build-story STORY-001`, `$sprint-review`, `$retro`.

## What to watch in your first sprint
- Did the developers follow the API contract?
- Did the reviewer and QA find real problems, or only agree?
- How often did you have to step in, and why?
- How much of your usage allowance did one story take?

Change one prompt at a time, through `$retro`, so you can tell what helped.

## Tuning
Each agent uses your session's model by default. Add a `model` or `model_reasoning_effort` line to an agent's `.toml` file to trade cost against depth.

Subagents inherit the permissions of your session, so the reviewer's "never edit files" rule is an instruction, not an enforced limit.

## Market data
Start with `sample`. When you reach the API story, run `$spike` to choose a free provider. You create the account and key yourself, and set the key as an environment variable.
