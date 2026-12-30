# Portfolio Analyser: agent scrum team starter kit

A lean Scrum team for Claude Code. You approve three things: the backlog, the design and the finished work.

## The team
| Role | Where it lives |
|---|---|
| You: sponsor and approver | |
| Delivery lead (Scrum Master) | the main Claude Code session, via `CLAUDE.md` |
| Product Owner, Architect, UX Designer | `.claude/agents/` |
| Back-end and front-end developers | `.claude/agents/` |
| Code Reviewer and QA Engineer | `.claude/agents/` |

## The prompts (type these in Claude Code)
| Command | Does | Stops for you |
|---|---|---|
| `/refine` | Writes and orders stories | Gate 1: backlog |
| `/plan-sprint 1` | Plans and designs the sprint | Gate 2: design |
| `/build-story STORY-001` | Develop, review, test | Only if stuck |
| `/sprint-review` | Demo and results | Gate 3: merge |
| `/retro` | Improves the prompts | Each change |
| `/fix-bug ...` | Reproduce, fix, verify | Before merge |
| `/spike ...` | Research a choice | Your decision |

## Get started
1. Install Claude Code, a current Java JDK (21 or newer LTS), Maven, Node.js and Git.
2. Copy this folder out of the repository into a new project folder. The `.claude` folder is hidden by default (on a Mac press Cmd+Shift+. to see it).
3. In a terminal, inside the folder: `git init -b main`, `git add -A`, `git commit -m "Starter kit"`, then `claude`.
4. Check that typing `@agent-` suggests the team and that `/refine` appears in the `/` menu.
5. Run `/refine`, then `/plan-sprint 1`, `/build-story STORY-001`, `/sprint-review`, `/retro`.

## What to watch in your first sprint
- Did the developers follow the API contract?
- Did the reviewer and QA find real problems, or only agree?
- How often did you have to step in, and why?
- How much of your usage allowance did one story take?

Change one prompt at a time, through `/retro`, so you can tell what helped.

## Tuning
Each agent uses your session's model by default. Add `model: sonnet`, `opus` or `haiku` to an agent's header to trade cost against depth.

## Market data
Start with `sample`. When you reach the API story, run `/spike` to choose a free provider. You create the account and key yourself, and set the key as an environment variable.
