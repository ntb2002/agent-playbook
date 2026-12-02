# coding-playbook

The operating standard for building software with AI coding agents across Nathan's ventures and tools. One loop, applied the same way in every repo, designed for a founder who orchestrates several agents and needs to be able to review from anywhere, phone included.

If you are new here — human or agent — read the seven rules every agent follows, coding or not (renaissance-agents [`RULES.md`](https://github.com/ntb2002/renaissance-agents/blob/main/RULES.md)), then this file, then [`PLAYBOOK.md`](PLAYBOOK.md), then [`FRICTION.md`](FRICTION.md). That is the whole onboarding.

## The idea in one paragraph

Work is **issues** in a **tracker** (Linear for ventures, GitHub Issues for solo tools). An issue is a **session-sized** unit with acceptance criteria and an evidence-tagged **gate**. A human approves what enters the build queue; an agent builds exactly one issue on a branch named for it, gathers evidence, and opens a PR; the human reviews the evidence and merges (laptop or phone); the tracker closes the issue. Ceremony scales with risk (**Fast / Standard / Deep** lanes) but the proof never shrinks. Heavy machinery — a coordinator, automations, a bot reviewer — stays off until a trigger says you need it. The repo holds *how it works*; the tracker holds *what's next*; the thinking layer (Notion) holds *why*, and execution agents never read it.

## What's in this repo

| Path | What |
|---|---|
| [`PLAYBOOK.md`](PLAYBOOK.md) | The coding doctrine: eight principles, autonomy tiers and review levels, the trust ledger, risk floors, merges, organizing work, tracker rules, lanes, automation primitives, orchestration roles. |
| [`docs/surfaces.md`](docs/surfaces.md) | Which product fills which role *this quarter*, with verified facts and gotchas. Dated and expected to rot. |
| [`docs/reviews/`](docs/reviews/) | Dated, point-in-time reviews of the doctrine. Proposals in them change nothing until a later PR adopts them. |
| [`CHANGELOG.md`](CHANGELOG.md) | Why each doctrine change was made. One entry per merged doctrine PR. The playbook's memory. |
| [`FRICTION.md`](FRICTION.md) | Append-only log of what was clunky or wrong in practice, each entry pointing at its fix PR (due within 24 hours). |
| [`templates/`](templates/) | Copy-ready files for a repo: `AGENTS.md` constitution, `VISION.md`, `DECISIONS.md`, `docs/`, `plans/`, CI, hooks, rules, skills, subagent, PR template, coordinator brief, automation prompts. |
| [`templates/SETUP.md`](templates/SETUP.md) | Per-project checklist: venture cell, tracker at bootstrap, GitHub hardening, cloud agents, earned machinery, phone orchestration, iOS. |
| [`overlays/`](overlays/) | Platform overlays layered by `bootstrap.sh` flags (`--ios`: Xcode MCP + iOS agent conventions). |
| [`bootstrap.sh`](bootstrap.sh) | Scaffold a new repo from the templates. |
| [`sync.sh`](sync.sh) | Push the ritual layer (skills, subagent, model policy, guard hooks) into an existing repo as a reviewable diff. |

## Tiers of repo

- **Below the line** — throwaway scripts, one-evening experiments. `AGENTS.md` only. No tracker, no PRs. Outside the rituals.
- **Experiment** — one bet a coordinator builds end to end, unattended (a product variant, a prototype). Outcome statement, CI with a smoke test, guard hooks. The coordinator merges its own green PRs in that repo; Nathan judges the result.
- **On the playbook** — anything you'll come back to. `VISION.md`, `AGENTS.md`, a **declared tracker**, the rituals, branch → PR, pre-commit hook, `DECISIONS.md`. The loop from the first commit. **Linear** when the work has stakeholders beyond you (ventures); **GitHub Issues** when you're the only one (tools, MCP servers, open source). Same playbook either way.
- **Hardened** — when the codebase can break: + CI, branch protection, secret scanning; with real users: + staging, platform CI.

Coordinator, automations, and bot reviewer are not tiers. Each turns on when its trigger fires (`PLAYBOOK.md` → *Earned machinery*). A repo with a coordinator also declares an **autonomy tier** — **Production** (Nathan reviews every PR), **Internal** (the coordinator merges to its own branch, Nathan reviews the demo), or **Experiment** — which sets who merges (`PLAYBOOK.md` → *Autonomy tiers*).

## Quick start

```bash
# A venture (Linear is the default tracker)
./bootstrap.sh ~/Developer/my-new-app "My New App" "one-line product thesis"

# A solo tool / MCP server / open-source repo (GitHub Issues as the tracker)
./bootstrap.sh ~/Developer/my-tool "My Tool" "one-liner" --tracker github

# iOS? add --ios for the Xcode MCP config + iOS agent conventions
./bootstrap.sh ~/Developer/my-ios-app "My iOS App" "one-liner" --ios
```

The bootstrap copies the templates, fills `{{PLACEHOLDERS}}` (including the tracker), inits git with the pre-commit hook enabled, and prints the human steps for the chosen tracker. Then: create a tracker project, `/spec <project>`, accept and promote, `/start-unit <issue-id>`.

## The rituals

Agent Skills in `.agents/skills/<name>/SKILL.md` (Claude Code follows the `.claude/skills` symlink). Each runs only when you type `/<name>`. The folders are the menu.

| Skill | When | What it does |
|---|---|---|
| `/spec <project \| issue>` | A project goes active, a thin issue is unblocked, or a Deep-lane issue is next | **Project:** decomposes it into issues (first one or two specified, the rest thin and unlabeled); re-run later, it specs the next unblocked thin ones. **Thin issue → issue spec:** writes criteria, gate, lane and tier against the current code; when it comes out Deep with no open questions, writes the build plan in the same run. You review and promote to Todo. **Answered questions:** folded into `## Decided` automatically. **Specified Deep issue → build plan** on the issue branch. **Standard issue:** "just `/build-unit` it." Never moves status. |
| `/build-unit <issue-id>` | Build mode: hand off one Todo issue | Runs `/start-unit` then `/close-unit` without stopping and delivers an open PR with gate evidence. You iterate by commenting on the PR. Default for cloud agents, the coordinator, and strong gates. |
| `/start-unit <issue-id>` | Pair mode: begin one unit | Fetches the issue from the declared tracker (stops if it can't), checks Todo + entry dependency + WIP limit, restates the gate as definition of done, branches `<issue-id>-<slug>`, builds only that. |
| `/close-unit <issue-id>` | Pair mode: gate is met | Verifies every gate item has evidence the reviewer can open, updates `docs/status.md` + landing pad, deletes the plan file if any, commits → pushes → opens the PR. Stops there; the human merges. |
| `/context-sync` | After any session | Reconciles `docs/status.md`, landing pad, conventions, decisions with what actually changed. No feature code. |

**Subagent:** `.claude/agents/code-review.md` — read-only reviewer against the repo's actual conventions and the issue's gate; returns `BLOCK` / `APPROVE-WITH-FIXES` / `APPROVE`. The same review unattended on every PR is the `pr-review` automation (earned). **`.claude/agents/evaluator.md`** *(browser products)* drives the running app against the acceptance criteria and returns `PASS` or the failed criterion with evidence. Executors call both without asking: agents are autonomous inside the box (`PLAYBOOK.md` → *Autonomy inside the box*).

**Coordinator:** `templates/docs/coordinator.md` — the one-page brief for a Cursor Project, off by default. Owns an outcome: pulls from Todo, plans Deep-lane issues, dispatches, watches PRs to green, verifies evidence, reports. Never writes code. Whether it merges is set by the repo's autonomy tier.

## Non-negotiables (every lane, every repo on the playbook)

- A tracker issue as the record. Issues live in the declared tracker and nowhere else.
- One issue = one branch `<issue-id>-<slug>` = one PR. `main` is sacred.
- Gate evidence on the PR, tiered `[CI]` / `[ARTIFACT]` / `[MANUAL]`, judgeable in ~30 seconds on a small screen (so it's fast on a laptop too). Only tag what a tool the agent actually has can produce.
- Production tier: agents never move issue status by hand, with three exceptions: undoing their own mistake, the Fast lane, and Todo → In Progress when a human starts `/build-unit` or `/start-unit` on that issue. Humans click every approval. (Internal and Experiment: the coordinator moves status in its own repo.)
- Rules that matter are enforced in code (hooks, required checks, deny lists, the merge script, smoke tests). No agent grades its own work. Risk floors need a human at any review level.
- Review capacity is the limit: one issue being built at a time in a human-driven repo; in a coordinator-run repo, a review budget Nathan sets.
- Execution agents never read the thinking layer.

## Reference implementation and sandbox

**NOVA** is the reference implementation once it has code. **SmartSport** (`~/Developer/smartSportApp`) is the **sandbox**: workflow experiments run there first, and they test workflow, never features. SmartSport's own feature work is a portfolio call, not a doctrine one.

## How this repo changes

**Doctrine ownership is under review** (`docs/reviews/2026-11-os-re-evaluation.md` §6). Until Nathan decides: Nathan owns doctrine and merges every doctrine PR; a Claude Code session launched in this repo authors changes; the Steward Grok Bot monitors and does not edit doctrine. A Cursor thread that has verified how a Cursor feature actually behaves may open a narrow PR fixing that fact, with its own `CHANGELOG.md` entry. Friction follows `RULES.md` rule 7: a fix PR from whoever owns the thing that rubbed, linked from its `FRICTION.md` entry. Doctrine first (`PLAYBOOK.md`), then templates, then `sync.sh` into a venture as a separate reviewed step. Doctrine PRs never sync into a venture.

Doctrine is written in **roles** (tracker, coordinator, executor, reviewer, supervisor). Product names live in `docs/surfaces.md` so a vendor shipping a feature changes one dated file, not the rules.
