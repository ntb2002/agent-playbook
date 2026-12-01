# The Agent Playbook

> A portfolio-wide standard for building software with AI coding agents (Cursor, Claude Code, their cloud agents, and the coordinators that run them) — designed for a founder who orchestrates multiple agents across multiple ventures and must be able to review from anywhere, phone included.
>
> This is the **coding doctrine**. The seven rules every agent follows, coding or not, are in renaissance-agents [`RULES.md`](https://github.com/ntb2002/renaissance-agents/blob/main/RULES.md); this playbook adds what is specific to code and never restates them. The [`templates/`](templates/) are the copy-ready files; [`bootstrap.sh`](bootstrap.sh) scaffolds a new project from them. NOVA is the reference implementation once it has code; SmartSport (`~/Developer/smartSportApp`) is the sandbox where workflow experiments run first. Rationale for every doctrine change is in [`CHANGELOG.md`](CHANGELOG.md); open problems are in [`FRICTION.md`](FRICTION.md).

---

## Why this exists

Running several agents across several projects breaks down without a shared standard. Three failure modes this prevents:

1. **Context rot** — critical rules buried under transient status; stale docs that actively mislead agents.
2. **Plans that don't travel** — work plans stuck in one tool on one machine, invisible to cloud agents and other devices.
3. **Unreviewable output** — agents producing changes you can't verify quickly or confidently, especially from a phone.

The fix is a small set of principles applied consistently, with the heavy machinery (coordinator, automations, bot reviewer) turned on by trigger when a project actually needs it — never by default.

---

## The eight principles

### 1. Separate context by volatility

Don't put slow-changing rules and fast-changing status in one file. Layer them so each doc changes at one rate:

| Doc | Holds | Changes |
|---|---|---|
| `VISION.md` | product thesis (what/why/who) | rarely |
| `AGENTS.md` | conventions + antipatterns + landing pad + roadmap index | slowly |
| `docs/architecture.md` | feature specs, data flows, contracts | slowly |
| `docs/git-workflow.md` | git/CI/review process | rarely |
| `plans/` | Deep-lane unit specs (open ones only) + optional project design notes | per Deep-lane unit |
| `docs/status.md` | changelog / what shipped, open technical threads | every session |
| `DECISIONS.md` | decisions expensive to reverse | when one is made |

What's next does not live in the repo at all — it lives in the tracker (see *Organizing work*).

`AGENTS.md` is the **constitution** and stays lean (target < 250 lines). It opens with a **landing pad** — a 30-second "where am I / what next" — because the #1 thing an agent (or you) needs is current state and the next action.

### 2. Match ceremony to maturity

Never impose the full apparatus on a throwaway. But the *loop* — issue → branch → PR with evidence → merge — is not the heavy part; it is the playbook. What gets earned is the repo hardening and the machinery around the loop. **In-task autonomy is not earned at all:** inside an approved issue, agents are autonomous from the first commit (*Autonomy inside the box*).

| Tier | What it gets |
|---|---|
| **Below the line** — throwaway scripts, one-evening experiments, things you won't come back to | `AGENTS.md` only. No tracker, no PRs, commits to `main`. Conventions, not a loop. Outside the rituals. |
| **Experiment** — one bet an agent builds end to end, unattended (a product variant, a prototype) | `AGENTS.md`, an **outcome statement** (*Done when* + how the human will judge it), CI with a real **smoke test**, the guard hooks. A coordinator builds and **merges its own green PRs** in that repo; the human judges the result, not each step. Tracker optional. See *Autonomy tiers*. |
| **On the playbook** — anything you will return to, from day one | `VISION.md`, `AGENTS.md`, a **declared tracker** (Linear or GitHub Issues — see *Organizing work*), the rituals, branch → PR, pre-commit hook, `DECISIONS.md`. The loop, from the first commit. |
| **Can break** — real codebase, other people can pull it | + **CI**, branch protection, secret scanning / push protection, `plans/` Deep-lane specs. |
| **Real users / prod deploys** | + staging environment, dedicated secret scanning in CI, platform CI. |

Coordinator, automations, and bot reviewer are **not** on this ladder (Experiment aside: that tier is defined by its coordinator). They turn on by trigger, not by stage — see *Earned machinery* under *Automation primitives*. The full template ships everything; you enable hardening as the project earns it and machinery when a trigger fires.

#### Autonomy tiers and review levels — who decides

The ladder says what a repo *has*. Its **autonomy tier** says who decides what merges, by setting the **review level** its work starts at. Every repo with a coordinator declares its tier in the `AGENTS.md` landing pad. Tiers have names, never numbers, so they don't collide with portfolio priority tiers. Levels are named by what the human reviews: **Step** (each step as it happens: pair mode, new or sensitive work), **PR** (each PR before merge), **Demo** (the working result; the agent merges), **Result** (the outcome, after the fact), **Paused** (nothing runs).

| Tier | For | Starts at | The coordinator | The human |
|---|---|---|---|---|
| **Production** | Anything real users touch (NOVA to testers) | PR | Specs, dispatches, watches PRs to green, shapes Triage. Never merges, moves status, or resolves product questions. | Accepts and promotes issues, reviews **every** PR, merges. |
| **Internal** | The OS itself and internal tools | Demo | Merges green unit PRs into **its own integration branch**, moves status in its own repo. | Reviews a **demo** of the integration branch, then merges it to `main`. |
| **Experiment** | One bet built end to end, usually overnight | Result | Builds end to end, logs product calls in `DECISIONS.md`, **merges its own PRs to `main` when every required check is green**. Never touches another repo (a SmartSport variant is its own repo, never the sandbox). | **Judges the result** from a demo link or recording plus a short result note, then promotes, parks, or archives it. |

**The trust ledger** (planned, not built yet) moves the level per agent and kind of work ("Frontend on NOVA, UI changes"): one record holding the current level, the track record behind it, and every promotion and demotion with its reason. A new agent or kind of work starts in **shadow**: it says what it would do and a human acts, until there's a record to judge. **Promotion** is the human's one-tap call, with the record in front of them; the system never promotes itself. **Demotion** is automatic and immediate, one level, on a revert, a bug that escaped review, a judge contradicting the agent's claim, or a guard violation. A second strike in the same kind of work pauses it until the human looks. **Risk floors** (*The edges*) override every level.

What doesn't vary by tier or level: one issue or unit = one branch = one PR, gate evidence on the PR, protected checks, loop bounds, and *Outside judges* (principle 8). A promoted Experiment moves onto the playbook and picks Production or Internal.

### 3. Plans live in-repo and are reviewed deliverables

- The **issue is the spec** for Standard- and Fast-lane work: acceptance criteria and an evidence-tagged gate live in the tracker issue's description. Only **Deep-lane** units get a repo plan file, `plans/features/<issue-id>-<slug>.md`, written by `/spec <issue-id>` **on the issue's branch** (never on `main`) and deleted by `/close-unit` in the PR that ships it. The human approves it by starting the build (`/build-unit` or `/start-unit`). Plan files live **in the repo** so they travel to every clone, device, and cloud VM. Tool-native plan modes and todos are **ephemeral scratch**, and read-only, so `/spec` runs in a normal session (it isn't named `/plan` because Claude Code's built-in `/plan` enters that mode).
- When a body of work becomes active, a **strong model decomposes it into session-sized issues and stops**. `/spec <project>` is that decomposition: one strong-model plan amortized across many cheap-model units. Its output is issues in the tracker project, not a folder. A human accepts and promotes them before any execution agent builds. That review gate is where your judgment adds the most value.
- **Fully specify only the next unit or two.** A greenfield decomposition is wrong by the fourth unit. `/spec <project>` writes full acceptance criteria and a gate for the first one or two issues and leaves the rest **thin**: title, one-line intent, milestone, `blocked by` links, and **no lane or tier label** (those judge a spec, and there isn't one). A thin issue gets its spec when its blockers have merged: `/spec <issue-id>` writes criteria, gate, lane and tier against the code as it is then, and the human promotes it. `/close-unit` names the thin issues each PR unblocks; *Backlog with no lane label* is the ready-to-spec list. Over-specified issues are worse than over-specified plan files, because agents treat issue text as the spec.
- **One organizing unit: the issue.** A phase is a tracker project; a feature is an issue until it needs several. The tracker owns *what's next*; the repo owns *how it works*. `plans/` is never a work queue — see *Organizing work*.

### 4. Verification gates must be mechanically checkable from a phone

Every plan unit ends with a gate. Each gate item is tagged by evidence tier so review is fast and confident, not a deep read:

- **`[CI]`** — a green check proves it (lint, tests, build). Best tier; aim for this. Only tag `[CI]` if the check actually exists.
- **`[ARTIFACT]`** — a screenshot, recording, log, preview link, or command output the reviewer can open from the PR or tracker issue proves it: build/test output, simulator screenshots from a driven flow, debugger output via local tools (e.g. Xcode 27 MCP), browser recordings from a cloud agent's VM. Only tag `[ARTIFACT]` if a tool the agent actually has can produce it — check, don't assume. Placement matters as much as capture (on a private repo, images embedded in a PR body don't render): `templates/plans/README.md` has the table.
- **`[MANUAL]`** — hands-on verification an agent genuinely can't do (physical-device-only behavior, real payments/push, subjective feel); spell out the exact steps + expected result.

A unit is done only when every gate item is checked with evidence attached to the PR, **plus a line on what was not verified**. A run that failed its own checks is recorded as a failure, never shown as a result. This binds every agent, coordinators and supervisors included: "done" without the evidence fails the gate. It is how the coding loop meets *Claims get checked* (`RULES.md` rule 6).

### 5. One model/tool policy, not per-task improvisation

- **Planning / architecture / expensive-to-reverse decisions** → strongest model, high reasoning.
- **Ambiguous or cross-cutting execution** (schema, auth, multi-system refactors) and **gnarly debugging** → strongest model too — decision quality during execution matters more than spec quality there.
- **A Deep-lane plan can lower the build's tier.** The plan re-rates the build in its own **Model:** line. If the plan leaves the builder no judgment calls (exact changes, approach decided, gate concrete), the build may be `mid` even for schema or data-model work: the strong model's judgment went into the plan. **Auth, safety behavior, and prompts that ship to users stay `strong`** for the build regardless. A cheap build that escalates goes back to strong, per the next bullet.
- **Executing a well-specified unit** → fast/mid model. The spec quality sets the model floor: a tight issue is what makes cheap execution safe (this is the economic function of `/spec <project>` — one strong-model decomposition amortized across many cheap-model units).
- **Mechanical edits** → fast model.
- **Cheap classification / in-session helpers** → smallest model.
- **Escalate tiers after a failed run, not a failed attempt.** Red tests and correction rounds inside a run are normal work, bounded by *Loop bounds*. A run **fails** when it hits a loop bound and escalates, or when its PR gets a `BLOCK`. The next run on that unit goes to the strong model — don't re-run the same cheap tier. Two failed cheap runs plus review time cost more than one strong run.
- **Parallelize only independent units** (neither's dependency includes the other), and only within the WIP limit (*Organizing work*). Dependent units run serially: build → verify gate → update status + landing pad → PR → next.
- **Route by tier, not by tool loyalty.** `fast` / `mid` → Cursor (execution, phone remote, tracker → cloud-agent delegation). `strong` → Claude Code on the strongest Claude model, starting at medium effort and raising it only when medium visibly falls short. Codex → overflow execution and second-opinion review only. **Planning tokens are the expensive ones**: plan where the budget resets often (Claude Code session limits), not on monthly-capped credits. Concrete model names live in `templates/.cursor/rules/model-policy.mdc`, date-stamped, because they rot.
- **Tools come by loadout.** A worker's skills and tools are its **loadout**: the set proven for its role or kind of work. A tool from the Tech Hub joins a loadout only after the Lab trials it on real work, never every agent at once. Swapping a skill is a one-line loadout change, tested first, and a skill is retired when the model passes its evals without it.

### 6. `main` is sacred; everything flows through a reviewed, CI-green PR

One issue = one branch (`<issue-id>-<slug>`) = one PR. Never commit to `main` (it's what deploys). The one exception is a new repo's **root commit**, the bootstrap scaffold, made by the human or on their explicit say-so. Two gate layers: a **local pre-commit hook** (fast, bypassable courtesy) and **CI on the PR** (authoritative, server-side, can be *required*). Trust CI, not the hook. Full model in the `docs/git-workflow.md` template.

**Merges are enforced in code**, because GitHub Free doesn't enforce rulesets on private repos (`docs/surfaces.md`):

- **The merge script (planned, not built yet) is the only path to `main`.** It merges by review level and risk floors, only after the required checks pass on the exact commit. A GitHub Action (planned, not built yet) reverts and alerts on any push to `main` that skipped it.
- **Agents act through a bot identity** (planned, not built yet), never a person's account. A bot's approval never counts as a human's, and an approval covers one commit.

### 7. One source of truth across tools

`AGENTS.md` is the single source of truth for conventions. Cursor reads it natively; Claude Code imports it via `CLAUDE.md` (`@AGENTS.md` as the first line). Don't keep agent-private state in one tool's config that another can't see. **One fact, one home.**

A coordinator's accumulated "shared context" is working memory, not the record: anything durable it learns goes to the repo file that owns it (`DECISIONS.md`, `AGENTS.md`, `docs/status.md`).

### 8. Rules that matter live in code; outside judges grade the work

A rule written only in prose is a reminder. If breaking it is expensive (pushing to `main`, editing a protected check, leaking a secret, merging red), enforce it with a hook, a required CI check, a deny list, the merge script, or a smoke test, and keep the prose as the explanation. Everything else stays judgment: agents get guidance, not a wall of bans. A smoke test runs the whole pipeline at no cost before any paid run after a code change.

**No agent grades its own work.** Proof comes from something the builder doesn't control: required CI checks, a protected scorer, a reviewer or evaluator with fresh context that runs on PR open rather than at the builder's discretion, and, at the end, the human. An executor's "done" is a claim. The judge's verdict is the evidence.

---

## Organizing work

All work is organized by issue from the first commit. There is one mode. A pre-v1 build and a live product's backlog run the same loop; what differs is how much is in Triage.

**A phase is a project.** A large body of work converging on an outcome ("NOVA MVP") is a **tracker project**, optionally with milestones. `/spec <project>` decomposes it into session-sized issues filed into that project (the first one or two fully specified, the rest thin — *principle 3*), never moves status, and stops. `plans/<project>/README.md` may hold phase-level design that doesn't fit an issue — an architecture sketch, sequencing rationale. It is optional and it is not a queue.

### The tracker is declared per repo

Every repo on the playbook names its tracker in the `AGENTS.md` landing pad. Two are sanctioned:

| Tracker | Use when | What it gives you |
|---|---|---|
| **Linear** | The work has stakeholders beyond you: a co-founder who needs to see and file work, a Notion thinking layer that needs a seam into code, projects and milestones on a timeline, tracker-driven agent delegation. In practice: ventures. | Triage / Backlog / Todo as real states, projects, milestones, timeline, Linear Agent, `@Cursor` delegation from an issue, Linear MCP in every coding surface. One team per venture, **subject to plan limits** — the free tier is two teams, so a third venture means upgrading or using the GitHub tier. |
| **GitHub Issues** | Solo repos, tools, MCP servers, open source — anything where you are the only stakeholder. | Same playbook, same rituals, lanes, gates, and PR flow; GitHub mobile is already the review surface; `Closes #12` closes the issue on merge; agents read issues with `gh issue view`, no MCP required. State mapping: open + unlabeled = Triage, `accepted` label = Backlog, `ready` label = Todo. Milestones stay reserved for user-visible checkpoints. |

**Issues live in the repo's declared tracker.** Agents never search anywhere else for work — not the other tracker, not Notion, not `plans/` — and an issue never exists in two places. `/start-unit` fails loudly if it cannot fetch the issue; it does not guess from a plan file. Below the line (*principle 2*) there is no tracker and no loop.

### What each thing is

| Object | Lives in | Is |
|---|---|---|
| **Weekly Goal** | Notion (thinking layer) | An outcome for the week, with a *why* if it slips. Never in the tracker. |
| **Project** | Tracker | A body of work toward an outcome ("NOVA MVP"). A phase is a project. |
| **Milestone** | Tracker (optional) | A user-visible capability checkpoint inside a project ("viewport renders a model") — not a technical layer. |
| **Issue** | Tracker | **A session-sized unit of work.** The only thing agents build. One issue = one branch = one PR. |
| **Feature / Bug / Improvement** | Tracker labels | Labels on an issue, not separate objects: new capability / broken existing behavior / better existing behavior. |

- **An issue is a session of work, not a change.** Work *in scope* of the issue you are building is a commit inside its PR, never a new issue. Work *out of scope* is a Fast-lane issue if you are fixing it now, or a one-line Triage capture if you are not. This is the same sentence as the Fast lane's boundary.
- **Polish is captured, not accumulated.** One "polish" issue per project collects bullets in Backlog. When it is picked, it is worked as a normal single-session issue — one branch, one PR — and closed. A polish issue is never open across multiple PRs.
- **Sub-issues only when each child is itself session-sized.** Otherwise it is one issue.
- **A feature starts as one Triage issue.** It becomes a project only when it needs several issues, milestones, or a timeline.

### Where ideas live (the graduation path)

| State of the idea | Home |
|---|---|
| Could be valuable someday; vision, research, rationale | Notion |
| We might build this | Tracker **Triage** (plain English is fine; co-founders write here) |
| We intend to build it, not now | Tracker **Backlog** |
| We're organizing toward this outcome | Tracker **project** + timeline |
| We're building it next | Tracker **Todo** (+ a repo plan file only if Deep lane) |

Links, never copies: a tracker project links its Notion hub; a Notion hub links the active project and never restates delivery status.

**Status ownership, precisely:** the tracker owns scheduling and delivery state — what's next, what's in progress, what's done, who's on it. Notion links to it and never restates it. The repo keeps the **code-side history**: `docs/status.md` records what shipped and open *technical* threads; the `AGENTS.md` landing pad says where the code is and points at the active project. `/context-sync` maintains both. Neither repo doc is a queue.

### WIP limit — review capacity is the limit

- **Human-driven repo** (no coordinator): **one issue being built at a time** — one branch with active work on it — plus at most one read-only investigation. The switching cost lands on the human, so keep it visible.
- **Coordinator-run repo:** no hard build limit. Independent units run in parallel; the cap is a **review budget** — how many PRs (or Internal-tier demos) may wait on the human at once — set by the human in the repo's `docs/coordinator.md`. When the budget is full, the coordinator works on review fixes, Triage shaping, and specs, not new builds. Dependent units still run serially.
- **Experiment tier:** no review budget; the human judges the result, not each PR. The run's time and spend caps bound it instead.
- PRs open and awaiting review count against the review budget, not against "being built". The tracker holds them In Progress until merge.
- Todo stays small. It is what is genuinely next, not a second backlog.

**Three layers, one approval gate:**

| Layer | Answers | Lives in | Who writes / who reads |
|---|---|---|---|
| **Thinking** | What should exist, and why? | Knowledge layer: Notion hubs, Claude projects, chats | Humans and thinking agents write. **Execution agents never read it.** |
| **Seam** | What do we build next, and how do we know it's done? | The tracker (Linear, or GitHub Issues on the solo tier): issues with acceptance criteria | Anyone writes — humans, thinking agents, coordinators, execution agents. **A human approves what enters the build queue.** |
| **Code** | How does it work, and how is each unit proven? | The repo: `VISION.md`, `AGENTS.md`, `plans/`, gates | Agents and humans |

The thinking layer is deliberately sprawling, which makes it useless as *execution* input: a coding agent reading a hub page treats six months of prose as spec. Ideas reach code through the tracker as issues with acceptance criteria, and **drafting those is agent work**. What stays human is the approval: a person accepts an issue out of Triage, promotes it into Todo, and approves a Deep-lane plan. Two deliberate crossings from thinking to code: `VISION.md`, a one-page distillation of the thesis that a human curates; and the acceptance criteria, which may be drafted anywhere (a Claude project with the Linear connector, a Grok Bot from a voice note, the coordinator from a one-line capture) but are approved in the tracker.

**Tracker rules (seam rot prevention):**

- The tracker owns *what's next and who's on it*. The repo owns *how it works, conventions, plans, gates*. The knowledge layer owns *strategy and decisions-and-why*. One fact, one home — a venture hub page must **not** duplicate engineering status; it points at the tracker.
- **Issues live in the declared tracker.** `/start-unit SP-7` means fetch `SP-7` from the tracker the landing pad names — not search the other tracker, Notion, or `plans/` for a ticket. `plans/features/` is the Deep-lane execution spec written *after* `/spec <issue-id>` for an already-accepted issue — it is not where agents look to discover work.
- **No meaningful code change merges without an issue.** The only exceptions are disposable experiments that will not be merged, and pure mechanical fixes (typos, copy) — and the second still gets a Fast-lane issue if it gets a PR.
- Capture is cheap: any idea goes into tracker triage as one line, from anyone (including non-technical co-founders writing plain English). Filtering against `VISION.md`'s scope fence happens at prioritization, not at capture.
- **Titles name the work.** The identifier (`SP-21`), project, labels, priority, and estimate are structured fields — do not copy them into the title. No plan-file codes (`TR-00 ·`), no gate numbers, no team prefix. If a mapping from a planning doc is useful, it lives in the description or a table in the plan file.
- **Agents work the tracker.** Expand one-line captures into draft acceptance criteria (marked as draft), decompose projects into issues, dedupe/label/estimate/link, file follow-ups and bugs found mid-unit, post progress and PR links. What an agent never does is change an issue's status by hand. Status moves by human click or by PR automation (In Progress on open, Done on merge). **This includes agents in a chat with the human:** "you approved the plan this came from" or "you said it sounds good" is not the click. An agent that thinks issues are ready to leave Triage lists them; the human presses the key. Three exceptions: undoing an agent's own mistake (put things back, then stop); the **fast lane** below, where the human approved the specific work in the conversation, so the agent files the issue straight into In Progress as the record; and **starting a build**, where `/build-unit` or `/start-unit` moves *that issue* Todo → In Progress as its first write, recording an approval the human gave by starting it. No agent ever moves an issue into Todo, Backlog, or Done. *(Production tier. On Internal- and Experiment-tier repos the coordinator moves status in its own repo.)*
- **Three states, two human clicks.** *Triage* is the inbox — everything agents, integrations, and non-team members create lands there, and it should trend toward empty. *Backlog* is "approved in principle, not scheduled." *Todo* is the build queue: approved *and* specified (acceptance criteria, gate, `lane` and `tier` labels; a thin issue can't be promoted), the only place execution agents and coordinators pull from. A human **accepts** an issue out of Triage (into Backlog, or straight to Todo if it's ready and next) and **promotes** it into Todo. Triage is not a backlog; if it fills up, the human has stopped reviewing, not the agents.
- **Product questions live in `## Needs human`, answers land as a comment, then get folded into the description.** Agents drafting an issue put open product calls under that heading (numbered, with a recommendation). A human replies in a *comment* — one line per item is enough; do not rewrite the issue by hand, and do not put the decision only in a `/spec <issue-id>` prompt (that dies with the chat). An issue may sit in Backlog with `## Needs human` open; before it enters Todo, the answers are folded: `## Needs human` becomes `## Decided`, the answers go into the spec, and a comment records the fold. **`/spec <issue-id>` does this itself** when every item has a human reply, then continues. It stops only on a question that is genuinely unanswered, and never infers an answer. The comment is the audit trail; the description is what execution reads.
- **Proportional rigor — three lanes.** Ceremony scales with risk; the proof never does. Every lane keeps the non-negotiables: a tracker issue as the record, a branch, a PR titled with the issue id, and gate evidence (test + artifact) on the PR. What varies is how much approval and planning sits in front of the build:

  | Lane | When | Path |
  |---|---|---|
  | **Fast** | Cause already understood, small diff, no schema / auth / user-facing prompts / `DECISIONS.md` call — typically a bug found and diagnosed while pairing with a code agent, and **out of scope** of the issue currently being built (in-scope work is a commit, not an issue) | Human says "go" in chat → agent files the issue (into In Progress, with repro + cause + gate) → branch → fix + test + evidence → PR. No Triage round-trip, no plan file. |
  | **Standard** | A clear, specified issue in Todo | `/build-unit`, or pair: `/start-unit` → refine → `/close-unit`. The issue *is* the spec; no plan file. |
  | **Deep** | **Expensive to reverse after merge:** a migration of persisted user data, auth, safety behavior, user-facing prompts in a Production repo, a new `DECISIONS.md` call, or a gate that needs the human to choose between approaches. Touching schema or prompts is not enough on its own. | `/spec <issue-id>` writes the issue spec **and its build plan in one run** (unless `## Needs human` is open: answer in comments, re-run `/spec`, which folds the answers and writes the plan) → human reviews both, promotes to Todo → `/build-unit` or pair (`/start-unit` → `/close-unit`). |

  **Deep means a human decision before the build, not "hard".** Hard but reversible work is **Standard with a strong builder**: `strong` tier is not a Deep trigger. Outside Deep, **plan approval is async**: a builder's plan is the PR's first commit, and the human reviews plan and code together at the PR. A rejected plan closes the PR and the branch is revised.

  **The lane is recorded on the issue**, never inferred: a `Lane:` line in the description plus a `lane` label (`standard` / `deep`), set by whoever specifies the issue (`/spec`, or the Fast-lane agent filing it). **Lane and model are separate questions:** the lane asks whether a human decides before the build, the model asks who builds it, and neither is read off the other. Fast-lane issues carry no `lane` label (they're filed while already being fixed); thin issues carry none until issue spec.

  If a fast-lane fix grows (the diff spreads, or a product question appears), stop and move it to Standard or Deep.
- **Who shapes an issue depends on what they can see.** A tracker agent without code access (e.g. Linear Agent) shapes the *product* side — problem, impact, acceptance criteria, `## Needs human` — and never guesses root causes or implementation. A code-aware agent shapes the *technical* side: investigates, posts findings on the issue, and writes the plan when the Deep lane needs one. Two bug intake paths follow from this:
  - **Found while coding** (pairing with Claude Code or Cursor): the Fast lane. The coding agent already has the repro and the cause, so it files the issue itself and fixes it. Don't route it through a tracker agent.
  - **Found while using the app** (phone, away from the laptop): capture a one-line issue in Triage. A tracker agent may shape the product side only. A code-aware agent investigates **read-only** and posts findings on the issue before anyone plans a fix.
- Only big or ambiguous issues get a thinking doc.
- **Coordinators never resolve product questions.** An underspecified issue gets *draft* criteria plus a question back to the human — not the coordinator's own decision about what the product should do. Feasibility questions may flow the other way (ask the coordinator read-only, carry the answer back to the thinking layer). If implementation starts driving product definition, the seam has rotted.
- **Gates are written against the code, not against the idea.** A checklist drafted in the knowledge layer without reading the codebase is a proposal, not a gate. The gate is what an agent with the repo open turns it into — grounded in what the code does today and sized to the actual release (a one-user shakeout needs a different bar than a cohort launch).

---

## Autonomy inside the box

Agents get **total autonomy inside a box, and a human owns the edges of the box.** A human decides what "good" means (the acceptance criteria and gate), what ships (the merge), and anything irreversible. Inside that, the agent doesn't ask.

### Inside the box — autonomous by default, from day one

Within an approved issue, on that issue's branch, an agent may, without asking:

- edit files and accept its own edits;
- run tests, linters, builds, and the app itself;
- **iterate until the issue's gate passes**, within the loop bounds below;
- call subagents (reviewer, test writer, build-error fixer, live-app evaluator);
- commit to the issue branch, push it, and open the PR.

### The box

- The issue's **acceptance criteria and gate**.
- **Protected checks.** The agent may not change a check to make itself pass. Protected: the tests that exist when the branch is cut and that the gate names, eval sets, fixtures, scorers, rubrics, and CI config. Tests the agent *adds* are part of its diff and get reviewed like any code, so they are not protected. But the agent may not weaken, skip, or delete an existing test to get to green. Changing a protected check is its own issue. The reviewer `BLOCK`s any other PR that touches one. Where the agent's tool supports it, protected paths are also on a **deny list** in agent config: CI config, hooks, `evals/`, plus each verifier path. The deny list is a tripwire, not the gate, because a script the agent runs can still write the file. The reviewer's `BLOCK` is the gate.
- **One branch per issue**, and the WIP limit.
- The **loop bounds** below.

### The edges — human-owned

- What gets built next: accept out of Triage, promote into Todo.
- Merging to `main`, except where the review level lets the agent merge (*Autonomy tiers and review levels*).
- Everything in *Never on its own* (`RULES.md` rule 3): sending, publishing, deploying where real users are, spending, a collaborator's work.
- **Risk floors.** These always need a human (Nathan, or the collaborator who owns the area) at any review level:
  - guardrail files: hooks, permission settings, CI workflows, agent soul files, the risk-floor list, the trust ledger's rules;
  - auth, sessions, secrets and environment config;
  - data migrations, schema changes to persisted user data, and deleting data;
  - prompts and AI behavior in shipped products;
  - new dependencies, and anything that downloads and runs code.

  The floor list lives in a file that code reads (planned, not built yet): the merge script, the hooks and the reviewer. The reviewer may raise a change's risk; nothing may lower it.

Machinery (coordinator, automations, bot reviewer, any fleet of agents) is still earned by trigger (*Earned machinery*), for **overhead, not safety**. One agent looping hard inside a well-drawn box is not machinery.

### Two ways to run a unit: pair mode and build mode

The box is the same in both; what differs is **when the human iterates**.

- **Pair mode:** `/start-unit` → refine together → `/close-unit`. The human iterates *before* the PR, at the laptop, trying the thing as it takes shape. Use it for user-facing work where passing tests and "does what I wanted" can come apart: UI, feel, flows. This is why the unit rituals were split in the first place.
- **Build mode:** `/build-unit`. The agent runs `/start-unit` and `/close-unit` back to back and delivers an open PR with gate evidence. The human iterates *after* the PR, by commenting on it; the agent fixes on the same branch. It's the default for cloud delegation, the coordinator's dispatch, and any issue whose gate is all `[CI]` / `[ARTIFACT]`, including UI units once a live-app evaluator's recordings land on the PR.

The human picks per issue; neither mode is the rule. Build mode doesn't skip approvals: only a Todo issue, a Deep-lane plan approved first, escalations still stop the run, and nothing merges without the human. `/build-unit` holds no steps of its own. It executes the two unit rituals' files, so a fix to either reaches all three.

### Loop bounds

Every in-task loop runs under these defaults. An issue may override any of them explicitly.

| Situation | Rule |
|---|---|
| Transient tool or network failure | Retry twice |
| Output fails schema or format | Repair once |
| Gate still failing | Up to 3 correction rounds, then escalate |
| No progress across two consecutive checkpoints | Escalate |
| Same failure (identical error or stack trace) twice | Escalate |
| Conflicting evidence or ambiguous requirement | Stop and ask: add `## Needs human` to the issue |
| Cost or time budget reached | Stop and escalate |
| Wants to change a protected check | Stop; propose it as a separate issue |

**Escalation** means: stop, push the branch, and post on the issue (1) what was tried, (2) the last failure, (3) the best hypothesis, (4) the smallest decision needed from the human. It never means continuing silently in a different direction. An escalated run counts as a failed run for tier routing (*principle 5*).

### Loop issues

Some work has a machine-checkable score where the goal is to **improve a number**, not to pass once: kernel benchmarks, export fidelity, prompt evals. That work is a **loop issue**. Its description carries a `## Loop spec`: mutable files, protected verifier, one metric with a direction, the run command, a budget, a keep/revert rule, a trial log, and a stop condition. The agent then runs trial → score → keep or revert → repeat, unattended, until the stop condition. The template and a worked example are in `templates/plans/README.md`.

- **The verifier comes first.** The protected scorer and fixtures are built and merged in an earlier, ordinary issue. A loop issue whose verifier doesn't exist yet is not ready for Todo.
- **The loop produces evidence, not decisions.** Its output is a trial log and a recommendation. A choice that follows from it (a kernel, a dependency, an architecture) is a human call recorded in `DECISIONS.md`.
- **Not everything is loopable.** Taste, design quality, and "does this feel right" stay `[MANUAL]`.

### Live-app evaluator

For products with a UI that runs in a browser, the builder does not grade its own UI. An **evaluator** does: a separate agent with fresh context that drives the *running* app against the issue's acceptance criteria. It returns `PASS`, or the exact criterion that failed plus the evidence. It is told to be strict, because its default is to be generous. It may produce `[ARTIFACT]` evidence (screenshots, recordings). It never edits product code. It is optional per repo and, where adopted, the default `[ARTIFACT]` path for UI units. Template: `templates/.claude/agents/evaluator.md`.

---

## Automation primitives (and when to use each)

| Primitive | What it is | Use for |
|---|---|---|
| **Rules / memory** | Always-on context (`AGENTS.md`, `.cursor/rules/*.mdc`, `CLAUDE.md` with `@AGENTS.md`) | Conventions every agent must always follow |
| **Skills** | Parameterized, repeatable prompts (`.agents/skills/*/SKILL.md`) | Rituals: `/spec`, `/build-unit`, `/start-unit`, `/close-unit`, `/context-sync` |
| **Subagents** | Specialized workers with restricted tools (`.claude/agents/*`, Cursor Task) | Scoped jobs: read-only `code-review`, live-app `evaluator`. Executors call them without asking (*Autonomy inside the box*). |
| **Hooks** | Deterministic shell on lifecycle events (`.githooks/`, `.cursor/hooks.json`) | Guarantees: secret-scan, lint/test on commit |
| **MCP** | Project-scoped tool servers (`.cursor/mcp.json`) | External integrations (DB, deploy, monitoring) — same in-repo, one-source-of-truth principle |
| **Automations** | Event- or schedule-triggered cloud agents (Cursor Automations; prompts kept in `.cursor/automations/`) | Unattended jobs: PR review on open, CI-failure triage, autofix review comments, staleness checks |
| **Coordinator** | A persistent agent that plans and delegates but never writes code (Cursor Project) | A body of work that outlives one chat: a tracker backlog, a migration, ongoing "gardening" of a repo |
| **Supervisor** | An agent that reads other agents' output and pushes back (Grok Bot, or you) | Verifying `[ARTIFACT]` evidence is real, nudging stalled work, escalating to a human |

The table's last column is the rule of thumb. A stale automation is worse than none — refresh or delete.

**Coordinators — the two rules that matter:**

1. **One coordinator per repo.** Two agents that both believe they own a repo's backlog is seam rot with extra steps. A personal ops agent (Grok Bot) never dispatches coding agents to a coordinated repo; it files a tracker issue and the coordinator picks it up.
2. **Coordinators read the playbook; they don't replace it.** Point every coordinator at `AGENTS.md`, this doctrine, and the repo's `docs/coordinator.md` brief on creation. It owns an **outcome** ("keep NOVA moving to the tester build"), not a ticket. Whether it merges is set by the repo's tier and review level, never by the coordinator.

**Earned machinery.** A new project starts with all three of these **off**. Each turns on when its trigger fires — not when the product launches, not because the template ships it. The trigger guards against **overhead, not risk**. In-task autonomy (iterating, self-review, subagents) is not machinery and is never earned (*Autonomy inside the box*).

| Machinery | Turn on when |
|---|---|
| **Coordinator** (Cursor Project) | Todo regularly holds more ready issues than you can hold in your head, or you're delegating several issues a week to cloud agents. |
| **Automations** | A manual ritual has run the same way ~5 times and you're re-typing the same prompt. |
| **Bot reviewer** (Bugbot / Grok Bot) | PR volume means you're skimming reviews instead of reading them. |

Until then: tracker + rituals + you. That is the whole system for most of a project's life, and it is enough.

**Cloud environment:** put anything that can be prepared ahead (deps, hook enable) in `.cursor/environment.json`'s `install` step, which Cursor's *Builds* pre-bake. `.cursor/hooks.json` fires in cloud agents too, so the commit guard travels.

---

## Orchestration model — roles, not products

The loop is described in **roles**. Which product fills a role this quarter is in [`docs/surfaces.md`](docs/surfaces.md), which is dated and expected to rot; this section is not. When a product changes, the surface map changes and the doctrine doesn't.

```
   thinking layer ──── issues drafted by anyone ────┐   (execution agents never read it)
                                  human approves ───┤
                                                    ▼
      (tracker)              (coordinator)              (executor)
   what's next,        ──►  pulls a Todo issue,   ──►  builds one issue on a
   acceptance criteria,     /spec if Deep lane,        branch, gathers evidence,
   triage (anyone files)    dispatches, watches PR     opens PR
        ▲                          │                          │
        │                          │                 CI runs (+ hook ran)
   issue closes on merge           │                          │
        ▲                          ▼                          ▼
   (human) ◄─ merge ◄─ review evidence ◄─ reviewer ◄─ PR open ◄─┘
                                       ▲
                          supervisor checks [ARTIFACT] is real, pings the human
```

The thinking layer is above the loop, not in it: execution agents never read it. Issues can be drafted from it by anyone — you, a co-founder, a thinking agent — but the arrow into the build queue is a human approval. Before the coordinator trigger fires, the middle column is you: you pick the Todo issue, an agent builds it, you review the PR. The tracker column is there from the first commit.

| Role | Does | Never does | Owes |
|---|---|---|---|
| **Tracker** | Holds what's next and who's on it: Triage → Backlog → Todo → In Progress → Done. Where issues are drafted, shaped, approved, and delegated from. | Hold *how it works* (repo) or *why* (thinking layer). | One issue per unit of work; status moved only by human click, PR automation, or the three agent exceptions in *Tracker rules*. |
| **Human** | Accepts and promotes issues; approves Deep-lane plans; reviews evidence; merges — from a laptop or a phone, whichever is at hand. Answers `## Needs human`. | Rewrite issues by hand; resolve product questions inside an agent's plan. | Two clicks per issue, one merge per PR, answers as comments. |
| **Coordinator** *(earned; built in for Internal and Experiment)* | Owns an outcome. Pulls the next Todo issue, runs `/spec` when the lane needs it, dispatches one executor per issue within the review budget, watches the PR to green, verifies the gate, reports. Merges only as its tier and review level allow. | Write code. Merge anything red. Production tier: merge, resolve product questions, pull from Triage or Backlog, change status. | A PR link plus the gate checklist with evidence, or a clear "blocked on X." |
| **Executor** | **Autonomous inside the box.** Builds exactly one issue on its branch `<issue-id>-<slug>`, iterating until the gate passes within the loop bounds; calls subagents freely; gathers evidence per gate item as it goes; opens the PR; stops. | Widen scope silently; touch `main`; edit a protected check to make itself pass; continue past a loop bound; claim `[ARTIFACT]` or `[MANUAL]` it didn't produce; read the knowledge layer. | Evidence on the PR for every gate item, or an honest gap. On a loop bound, an escalation note on the issue. |
| **Reviewer** *(bot reviewer earned; `code-review` subagent always available)* | Reads the diff against `AGENTS.md`, the gate against the PR's evidence, and scope against the issue. Posts one verdict. | Edit, push, approve, or merge. Comment on style the linter enforces. | `BLOCK` / `APPROVE-WITH-FIXES` / `APPROVE` with file:line findings, readable on a phone. |
| **Evaluator** *(optional, browser products)* | Drives the running app against the issue's acceptance criteria with fresh context; strict by instruction. | Edit product code. Grade the diff instead of the running app. Pass a criterion it couldn't exercise. | `PASS`, or the failed criterion plus evidence. |
| **Supervisor** *(optional)* | Watches PRs and agent runs; confirms every `[ARTIFACT]` has a real attachment; nudges stalled work; escalates to the human. | Merge. Change issue status. Dispatch coding agents at a coordinated repo (it files a tracker issue). | A ping when a PR is ready or when the evidence doesn't match the claim. |
| **Thinking agent** | Drafts issues from strategy, shapes the product side (impact, criteria, `## Needs human`), dedupes and labels Triage. | Touch code. Guess root causes. Change status. | Issues a human can accept in one read. |

**Two evidence lanes, chosen by where the executor runs:**

- **Local lane** — the executor runs on your own machine (laptop session, or a phone-steered session whose tool calls run on your Mac). It has local tools: simulators, Xcode MCP, project MCPs, secrets. Use it for units whose gate needs local evidence (simulator taps, device runs). Evidence is committed under `plans/artifacts/` and *linked* from the PR by SHA-pinned URL, plus attached to the tracker issue.
- **Cloud lane** — the executor runs on a hosted VM (tracker → cloud agent, chat-launched cloud agent). It has whatever the cloud environment and cloud MCP configuration provide — never local-only tools. Use it for everything CI can prove. Evidence rides the cloud agent's artifact pipeline.

The gate picks the lane: an item that needs a local-only tool puts the whole unit in the local lane. `[ARTIFACT]` counts only for a tool **in the executor's live catalog**, not descriptors cached from another session or another repo's workspace. A playbook or ops agent stays in its own repo.

**Reviewable from a phone is the design bar, not a rule about where you sit.** Every role's output must be judgeable in ~30 seconds on a small screen: a gate checklist with evidence, a verdict line, a ping with a link. That bar makes review fast everywhere, laptop included.

Per-project setup checklist (including the *venture cell* — everything a new venture needs beyond the repo) lives in `templates/SETUP.md`.

---

## How to use this playbook

1. **New project:** run `./bootstrap.sh <path> "<Project Name>" "<one-liner>" [--tracker linear|github] [--ios]`. It scaffolds the docs + automation, parameterizes placeholders, and prints the human steps for the chosen tracker. The tracker is set up at bootstrap, not later.
2. **Existing project:** copy the relevant `templates/` files in, fill placeholders, declare the tracker in the landing pad, and adopt incrementally (add CI + branch protection when it can break). `./sync.sh <repo>` refreshes the ritual layer later.
3. **Earning the machinery:** turn on the coordinator, automations, and bot reviewer one at a time, each when its trigger fires (*Earned machinery*). `templates/SETUP.md` has the steps; they are optional sections, not a launch checklist.
4. **Evolving the standard.** **NOVA is the reference implementation** once it has code — the trial for this doctrine. **SmartSport is the sandbox**: workflow experiments run there before they reach NOVA, and experiments test workflow, never features — if the output of an experiment is a SmartSport feature, it wasn't an experiment. Whether SmartSport's own feature work continues alongside is a portfolio call made in the thinking layer, not doctrine; the sandbox role holds either way. When a practice proves out, generalize it into this doctrine first, then the templates.

### Doctrine ownership and the friction loop

- **Ownership is under review** (`docs/reviews/2026-11-os-re-evaluation.md` §6). Until Nathan decides: Nathan owns doctrine; a Claude Code session launched in this repo authors changes; the Steward Grok Bot monitors (friction age, CI, open PRs) and does not edit doctrine. Venture agents do not edit doctrine either.
- **One exception: Cursor mechanics.** A Cursor thread that verifies how a Cursor feature actually behaves (Remote Control, Projects, Automations, MCP loading, the IDE) may open a narrow PR fixing that fact in `docs/surfaces.md` or the sentence in doctrine that depends on it — Nathan reviews it like any other PR, and the PR adds its own `CHANGELOG.md` entry. A merged Cursor-mechanics PR is doctrine, not drift, and is never reverted without asking Nathan.
- **Friction gets fixed** (`RULES.md` rule 7). In code, the fix is a PR from the owner of what rubbed: in a venture's files, that repo's coordinator (or, with none, the agent that hit it); here, the doctrine author. The `FRICTION.md` entry carries the fix PR's link, or one line on why it can't land in a day and the issue that tracks it. Fixes to guardrail files still need Nathan.
- **Direction comes from Nathan.** The author turns decisions into doctrine text and templates and pushes back when a decision has an implementation problem. It does not set strategy.
- **Memory lives in the repo, not in chat.** Doctrine in `PLAYBOOK.md`; rationale in `CHANGELOG.md` (date + decision + why, one entry per merged doctrine change); friction in `FRICTION.md` (append-only, each entry pointing at its fix).
- **Doctrine changes are PRs, and Nathan merges them** — even though the OS is otherwise Internal tier, because one bad doctrine merge reaches every venture. Doctrine PRs never sync into a venture; `sync.sh` is a separate, reviewed step in the venture's own repo.
