# AgenticOS

A self-hosted dashboard that measures the AI work that built it. Every page of
[agenticos.sethsendom.com](https://agenticos.sethsendom.com) was written by AI coding agents
pulling one kanban card at a time, directed by a product manager who writes no code by hand. The
numbers on the site are that same work: tokens, projects, the agents and skills in operation, and
a running subscription total, all parsed from real `~/.claude/` run logs rather than typed in.

**400M+ metered tokens · 160+ one-hour sprints · 300+ stories shipped.**
Counts as of December 2026; the site itself is the current version.

![The public dashboard: all-time tokens, subscription total, agents, projects, skills, MCP servers and who did the work](assets/home-overview.png)

## The problem it solves

Claude Max bills through a `modelUsage` meter, and the meter misleads. An agent's self-reported
tokens count only what is billed, while real compute is dominated by `cache_read` volume running
4–6× higher. The weekly quota shows a percentage dial with no token ceiling, so you cannot tell
when the window closes until it already has.

So the dashboard tracks spend across all four API dimensions (`input`, `output`,
`cache_creation`, `cache_read`) and reads it through three lenses: `modelUsage` velocity, real
cost in euros, and a quota-delta estimate of remaining capacity.

## What the dashboard shows

- **Who did the work.** The share of tokens typed by hand against the share spent by agents,
  skills and MCP tools, over 7 days, 30 days or all time.
- **When the work happens.** A daily heatmap, the weekday split (over 90% on weekdays) and an
  hour-of-day profile, plus cache leverage: how many tokens are re-read from cache for every
  billable one.
- **Which models do it.** Daily billable tokens stacked by model family, and a weekly adoption
  chart that marks the first day each new model version was used.
- **What shipped and what it cost.** Stories done, sprints closed, minutes per story, and tokens
  per story for each milestone of this build.
- **Where it goes.** The split between work and personal projects, with names anonymized.

![Activity rhythm and daily usage by model family](assets/home-activity.png)

![Projects, what shipped with cost per story by milestone, and model adoption over time](assets/home-delivery.png)

## Site map

| Route | Access | What is there |
|---|---|---|
| `/` | public | The dashboard above |
| `/how-it-was-built` | public | The build receipt: milestone kanban, every epic and story, sourced from the sister repo |
| `/research/sprint-tokens` | public | What one sprint costs: the same work counted three ways, each sprint's share of the weekly limit, and a ledger of every sprint |
| `/research/explorer` | public | Every hypothesis, faceted by theme, state and weight of evidence |
| `/research/tracker` | public | What was adopted, what is under observation, what is queued, and what got rejected |
| `/research/garden` | public | The findings as a skill tree, where validating one unlocks its dependents |
| `/v1` | public | The original terminal design, kept for comparison |
| `/ops` | private | Behind Cloudflare Access: real project names, weekly-limit window, per-project cost |

The dashboard, the build receipt and the sprint-tokens page moved to a new card-based design in
late 2026. The other research pages still carry the original terminal look.

![Sprint tokens: one sprint's work counted three ways, with the breakdown by token type](assets/sprint-tokens.png)

## How it is built

One orchestrator runs the work a story at a time: it pulls a kanban card, sends an implementer
sub-agent to write the code, then a separate verifier sub-agent to check the acceptance bullets
against a cold rebuild and a browser test run. Planning and method live in the sister repo.

## Stack

Astro with server-side rendering on Bun, served from a Proxmox LXC through a Cloudflare Tunnel,
with Cloudflare Access (Google SSO) gating `/ops`. A Mac-side pipeline scans `~/.claude/projects/`
every fifteen minutes, writes snapshots, and rsyncs them across. Unit tests cover the pipeline
and API; Playwright covers the pages on a desktop and a mobile viewport.

## Code

The implementation sits in a private repo. This public one carries the write-up, the live URL and
the screens. Sister repo: [agentic-os-pmo](https://github.com/SethMK/agentic-os-pmo), the planning
workspace that drove the build.

Built by [Marcin Kokott](https://linkedin.com/in/marcinkokott).
