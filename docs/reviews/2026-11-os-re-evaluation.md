# Playbook re-evaluation against the Renaissance OS design

> **Point-in-time review, Nov 30, 2026.** Measures every principle and major rule in the playbook against the OS design of Nov 29. The decisions Nathan stated outright (autonomy tiers, rules in code, no hard WIP limit, the 24-hour friction loop) are written into `PLAYBOOK.md` in the same PR. Everything marked **proposal** below waits for Nathan's call and changes nothing yet. Templates and `sync.sh` are untouched; the follow-ups they need are listed at the end.

**The OS design in six lines** (Nov 29):

1. Agents own **outcomes**, not tasks ("keep NOVA moving", not "build NV-42").
2. Projects sit in **autonomy tiers**: **Production** (NOVA to testers: issues, specs, PRs, Nathan reviews every PR), **Internal** (the OS and internal tools: the coordinator merges to its own branch, Nathan reviews the demo), **Experiment** (built end to end overnight, Nathan judges the result).
3. Rules that matter live **in code** (guard, hooks, CI, smoke tests), not prose. **Outside judges** grade work, never the agent itself.
4. **No hard WIP limits.** Nathan's review capacity is the real limit.
5. Friction gets **fixed within 24 hours**, not logged for a biweekly review.
6. Nobody really owns doctrine today. The Steward is a Grok Bot, not the Claude Code agent the README describes.

---

## 1. Verdict table

**Keep** = right as written. **Move to code** = the rule stays, but prose stops being its enforcement. **Tier-specific** = right for Production, wrong for Internal or Experiment. **Retire** = remove or replace.

### Principles

| # | Principle | Verdict | Why |
|---|---|---|---|
| 1 | Separate context by volatility | **Keep** | It's how an always-on coordinator reloads its state on every wake. It matters more now. |
| 2 | Match ceremony to maturity | **Keep, extended** | Autonomy tiers are this principle applied to *who decides*, so they extend it rather than replace it. Experiment joins the ladder (§2). |
| 3 | Plans in-repo, reviewed deliverables | **Tier-specific** | In-repo plans stay. Plan approval *before* the build is what turns nearly everything into a wait on Nathan (§3). |
| 4 | Gates checkable from a phone | **Keep + move to code** | The evidence tiers are the outside judge. `[CI]` should be *required* checks, not a box the agent ticks on itself. |
| 5 | One model/tool policy | **Keep** | Routing by tier is unaffected. Overnight runs add a spend cap, which belongs in run config (code). |
| 6 | `main` is sacred | **Tier-specific** | Production: unchanged. Internal: the coordinator merges to its own branch, and Nathan merges that branch after the demo. Experiment: the coordinator merges its own green PRs. |
| 7 | One source of truth across tools | **Keep, extended** | Add the Brain: agent memory and decisions go there, code facts stay in the repo. "One fact, one home" still holds. |
| 8 *(new)* | Rules that matter live in code; outside judges grade | **New** | From the OS design. Prose rules become reminders. Enforcement is a hook, a CI check, a deny list, or a smoke test. |

### Major rules

| Rule (where) | Verdict | Why |
|---|---|---|
| Tracker issue as the record (*Non-negotiables*) | **Tier-specific** | Production and Internal: yes. Experiment: one outcome statement plus the PR trail is enough, and per-unit issues are overhead nobody reads. |
| One issue = one branch = one PR | **Keep** | It keeps work reviewable and revertible in every tier, and merging on green depends on it. |
| Gate evidence tagged `[CI]`/`[ARTIFACT]`/`[MANUAL]` | **Keep** | This is how an outside judge reads the work. |
| Only tag evidence a live tool can produce | **Keep** | Overnight agents claiming evidence they can't produce is the main way the system fails. |
| Agents never move issue status (*Tracker rules*) | **Tier-specific** | Production: unchanged, because Nathan's clicks are the approvals. Internal and Experiment: the coordinator moves status in its own repo. |
| Human accepts out of Triage, promotes into Todo | **Tier-specific** | Production keeps both clicks. An outcome-owning coordinator may shape Triage and post an accept list, but Nathan still presses the key on NOVA (13 sit in Triage). |
| WIP: one issue built per repo (*Organizing work*) | **Retire for coordinator-run repos** | Replaced by a **review budget** Nathan sets per repo. A single human driver keeps one, because switching cost is real. |
| Lanes: Fast / Standard / Deep | **Keep, recalibrate** | The lanes are sound but the Deep trigger is miscalibrated: 24 of 27 labelled NOVA issues are Deep (§3, proposal). |
| "When unsure, go one lane deeper" | **Retire** | With a cheap spec it costs nothing to ask, but with plan approval as a blocking human step it means everything waits. Replace it with "when unsure, Standard with a strong builder". |
| `## Needs human` → comment → fold | **Keep** | It's the async channel an always-on coordinator needs. |
| Fully specify only the next one or two (thin issues) | **Keep** | It works. NOVA's specs held up because they were written against code that existed. |
| Coordinators never resolve product questions | **Tier-specific** | Production: unchanged. Experiment: the coordinator makes product calls and logs them in `DECISIONS.md`, since waiting overnight defeats the tier. |
| Coordinator never writes code, never merges (*Roles*) | **Tier-specific** | "Never writes code" stays: it dispatches executors. "Never merges" holds only for Production. |
| One coordinator per repo | **Keep** | It matters more with Star (Grok Bot) already acting as NOVA's PM lead (§9). |
| Coordinators read the playbook; they don't replace it | **Keep** | Unchanged. |
| Earned machinery: coordinator off until trigger | **Tier-specific** | Production: trigger-based (NOVA's has fired). Internal and Experiment: a coordinator from day one, because those tiers are defined by one. |
| Earned machinery: automations after ~5 repeats | **Keep** | Still the right bar. |
| Earned machinery: bot reviewer when skimming | **Keep, likely fired for NOVA** | With review capacity as the real limit, a bot verdict before Nathan reads is cheap leverage. |
| Autonomy inside the box (what an executor does freely) | **Keep** | This already *is* "less hand-holding" at the executor level. |
| Protected checks; the agent may not edit its own judge | **Move to code** | The deny list exists. Add a CI step that fails any PR touching protected paths unless it carries a `protected-change` label, and have it write the PR's *Protected paths changed* section. |
| Executor calls `code-review` / `evaluator` itself | **Move to code** | When the builder decides whether its own reviewer runs, it is grading itself. Run both on PR open (automation), not at the builder's discretion. |
| Loop bounds and escalation format | **Keep** | They make overnight runs safe. Add a per-run spend/time cap in run config. |
| Loop issues | **Keep** | Already "outside judge, in code" (a protected scorer). |
| Live-app evaluator | **Keep** | It is an outside judge. Make it required for UI PRs in coordinator-run repos. |
| Pair mode vs build mode | **Tier-specific** | Experiment and Internal are build mode only. Pair mode stays available for Production UI work. |
| Two evidence lanes (local / cloud) | **Keep** | An always-on coordinator has to know which lane a unit needs before it dispatches. |
| Phone-reviewable as the design bar | **Keep** | Internal-tier demos and Experiment results must meet it too: a link plus a 30-second recording. |
| Execution agents never read the thinking layer | **Keep** | Executors stay blind to it. Whether a **coordinator** may recall the Brain is a separate question (§9, proposal). |
| Titles name the work | **Keep** | Cheap and good. |
| Polish issue, sub-issues, feature starts as one issue | **Keep** | Unaffected. |
| `docs/surfaces.md` dated and expected to rot | **Keep** | Unaffected. Two facts in it were stale and are corrected in this PR. |
| `FRICTION.md` append-only log | **Keep** | The log stays as the record of each fix. |
| Friction reviewed every two weeks | **Retire** | Replaced by the 24-hour fix loop (§5). The last entry is Nov 14 and the review never caught up. |
| Steward = a Claude Code agent (README, PLAYBOOK, surfaces) | **Retire** | It's false. Who owns doctrine is §6 (proposal). |
| Cursor-mechanics PR exception | **Keep** | Same idea as the friction loop: whoever verified the fact fixes it. |
| Doctrine changes are PRs Nathan merges | **Keep** | Doctrine reaches every venture, so it stays human-merged even though the OS itself is Internal tier (§6). |
| Doctrine PRs never sync into a venture | **Keep** | Unaffected. |
| `CHANGELOG.md` one entry per doctrine PR | **Keep** | Unaffected. |
| `docs/status.md` (Watch since Sept 22) | **Keep (open)** | Out of scope here. With a coordinator writing it daily, the Watch item can finally be judged. |

---

## 2. Experiment tier *(written into `PLAYBOOK.md` → principle 2)*

A repo built around one bet: a SmartSport variant, an Ink & Steel prototype, a closet app. It sits on the ladder **between below the line and on the playbook**. Unlike below the line, it has a loop, because an agent builds it unattended. Unlike on the playbook, it has no approval gates, because Nathan judges the result rather than each step.

| | Experiment |
|---|---|
| **Starts with** | `AGENTS.md`; an **outcome statement** with a *Done when* and *how Nathan will judge it* (in the README or a single tracking issue); CI with a **smoke test** that actually exercises the app; the guard hooks. |
| **The coordinator may** | Build end to end, from spec through executors to PRs. **Merge its own PRs into that repo's `main` when every required check is green.** Make product calls and log each one in `DECISIONS.md`. Move status in its own tracker, if there is one. |
| **The coordinator never** | Merges a red or pending PR. Deploys anywhere real users reach. Spends money or sends anything external. Touches another repo, **including the live SmartSport repo**: a variant is a new repo or a fork. Uses production secrets. |
| **Outside judges** | CI and the smoke test (required to merge); the evaluator for UI; **Nathan judges the result** from a demo link or 30-second recording plus a one-paragraph result note. |
| **Ends** | **Promote** (it moves onto the playbook: declare a tracker, re-baseline `AGENTS.md`, Production or Internal tier), **park**, or **archive**. Nathan picks. |
| **Budget** | A per-night time and spend cap in the run config. When the cap is reached, the coordinator stops and writes the result note. |

**Merge-on-green must itself be in code.** GitHub Free doesn't enforce rulesets on private repos (`docs/surfaces.md`), so "only merge green" can't rest on branch protection there. The coordinator merges through a script that checks `gh pr checks` first, or the repo is public or on Pro. The template deny list currently blocks `gh pr merge` for every agent, so Experiment repos need a variant of it (template follow-up).

---

## 3. Lane calibration *(adopted Dec 1, written into `PLAYBOOK.md` → *Proportional rigor* and the `/spec` template)*

**Finding.** In NOVA's Linear, 24 labelled issues are `deep` and 3 are `standard`. **Every Deep issue is also `strong` tier.** No Deep issue builds on `mid`, so the "a Deep plan can lower the build's tier" rule has never fired.

**Why nearly everything lands in Deep:**

1. **NOVA's core is in the trigger list.** Deep fires on "schema, prompts, safety, auth". NOVA *is* a typed design document (schema) driven by an AI (prompts). Kernel, export and editing work all touch the document, so by definition they're Deep.
2. **"`strong` tier" is itself a Deep trigger.** Lane and tier were declared separate questions (Sept 30), but the trigger list still makes one imply the other. Anything hard gets `strong`, and `strong` drags it into Deep.
3. **"When unsure, go one lane deeper"** meets a spec writer who is always a little unsure.
4. **Deep is cheap to declare and costs only Nathan.** Since Oct 1, `/spec` writes the spec and plan in one run, so the agent pays nothing extra for Deep. The cost is Nathan's blocking plan review, which the agent doesn't see.

**Proposed fix: Deep means "a human decision before the build", not "hard".**

- **Deep is only for work where a wrong approach is expensive to reverse after merge.** That covers migrations of persisted user data, auth, safety behavior, user-facing prompts *in a Production repo*, a new `DECISIONS.md` call, or a gate that needs Nathan to choose between approaches. Touching the schema or prompts is not enough on its own.
- **Remove `strong` tier from the Deep triggers.** Hard but reversible work is **Standard with a strong builder**.
- **Async plan approval in coordinator-run repos.** The coordinator specs and builds in one run: the plan is the first commit on the PR and the build follows it. Nathan reviews plan and code together at the PR, and a rejected plan means the PR is closed and the branch revised. Plan-before-build approval stays only for the expensive-to-reverse list above.
- **Expected effect on NOVA's history:** NV-4 (document model), NV-5 (provider proxy), NV-14 (AI tools + system prompt), NV-78 (hosted proxy) and NV-8 (never lose work) stay Deep. Most editing, geometry and export work (NV-11, -16, -49, -50, -51, -56, -59, -60, -38, -9) becomes Standard with a strong builder.

Recommendation: adopt both parts. The narrower trigger list helps every repo, and async approval only applies where a coordinator runs.

---

## 4. Coordinator activation for NOVA *(proposal; `templates/docs/coordinator.md` is untouched in this PR)*

NOVA's trigger has fired: Todo holds more than Nathan can keep in his head, and the 13-item Triage shows approvals queuing behind him. `coordinator.md` is written for a Cursor Project that pulls one Todo issue at a time. Changes it needs for an always-on agent:

| Change | Today | Proposed |
|---|---|---|
| **Surface** | "a Cursor Project" | Any persistent agent: Cursor Project, Claude Code folder agent on a schedule or Remote Control, cloud routine. The surface goes in `docs/surfaces.md`. |
| **Mandate** | "Pull the next Todo issue" | An **outcome** line at the top ("Keep NOVA moving to the tester build"), with the loop as the means. |
| **Autonomy tier** | none | A `Tier:` line (NOVA: **Production**) and what that tier allows, linked to `PLAYBOOK.md`. |
| **Each wake** | implicit | An idempotent wake order: (1) open PRs: CI, review comments, conflicts; (2) escalations awaiting answers and folds; (3) Triage shaping; (4) dispatch within the review budget; (5) write the report. State is re-read from the tracker and GitHub on every wake, never trusted from memory. |
| **Triage** | "never pull from Triage" | It may dedupe, label, shape the product side and draft specs in Triage, and post an **accept list** for Nathan. It still never accepts or promotes on a Production repo. |
| **WIP** | "never more than the human said they can review" | An explicit **Review budget: N** (start NOVA at 3 open PRs awaiting Nathan). Builds in flight are limited only by independence and that budget. |
| **Memory** | "shared context is working memory" | Durable facts go to repo files as now. Decisions and the "why" come from Brain recall (if §9 is approved). It writes nothing to the Brain except its own status. |
| **Reporting** | "report, then stop" | One daily digest (shipped / in review / blocked / Triage accept list) to the venture channel, plus an immediate ping only when it is blocked on Nathan. |
| **Budgets** | none | A per-day spend and time cap. When it's reached, the coordinator stops and reports. |
| **Off switch** | none | `Coordinator: paused` in the landing pad. On wake it reads that line first and exits. |
| **Neighbours** | "Grok Bot doesn't dispatch" | Name them: **Star** (NOVA PM lead) shapes and files issues and never dispatches; the coordinator owns engineering. |
| **Deep plans** | "get approval before building" | Async approval per §3 once that's adopted. Until then, unchanged. |
| **Friction** | not mentioned | It fixes friction in NOVA's own files within 24 hours, and sends playbook friction to the doctrine owner. |

**Recommended surface:** a Claude Code folder agent, launched in the NOVA repo and run on a schedule. This follows the Brain decision that custom Claude Code agents hold core judgment while hosted agents are the hands. It also keeps the coordinator on the account routing already decided (heavy jobs on the school account).

---

## 5. WIP and the friction loop *(written into `PLAYBOOK.md`)*

- **WIP.** In a **coordinator-run repo** the hard limit goes. Builds run in parallel when they're independent, capped by a **review budget**: the number of PRs waiting on Nathan, set by Nathan in the repo's `docs/coordinator.md`. When the budget is full, the coordinator works on review fixes, Triage shaping and specs instead of new builds. A **human-driven** repo keeps one build at a time, because there the switching cost lands on the human. **Experiment** repos have no review budget, since Nathan judges the result rather than each PR.
- **Friction.** Whoever **owns the thing that rubbed** opens a fix PR within 24 hours. In a venture's own files that's its coordinator, or the agent that hit it where there's none. In this repo it's the doctrine owner. The `FRICTION.md` entry is written with the fix PR's link or with one line on why it can't be fixed in a day, which then gets its own issue. The biweekly review is retired. A scheduled check that lists entries older than 24 hours with no `→` line is the code half (follow-up).

---

## 6. Doctrine ownership *(recommendation only)*

**Today:** nobody owns it. The README says a Claude Code steward does, but the Steward is a Grok Bot whose real job is monitoring, and Brain hygiene moved from it to Chief on Nov 23. Doctrine PRs happen when Nathan opens a Claude Code session here.

**Now:** Nathan owns doctrine, with two roles under him:

- **Author:** any Claude Code session Nathan launches in `agent-playbook` (as now). It owns the friction loop for this repo: a fix PR within 24 hours of an entry.
- **Monitor:** the Steward Grok Bot. It watches `FRICTION.md` age, this repo's CI and open PRs, and posts in `#agent-relay` when an entry passes 24 hours without a fix. It never edits doctrine.

**Later, a steward folder agent** (when friction arrives faster than Nathan opens sessions):

- **Home:** a Claude Code agent launched in `agent-playbook`, with a soul `CLAUDE.md`. Its identity and instructions live here, not in `renaissance-agents`, because the doctrine it edits is here.
- **Triggers:** a new `FRICTION.md` entry or a friction-labelled issue in any venture (fix PR within 24 hours); a weekly drift check (`sync.sh` dry-run against each venture, reporting stale patterns and missing sections); a vendor change logged in `docs/surfaces.md`.
- **May:** open doctrine and template PRs with `CHANGELOG.md` entries, open sync PRs in ventures, recall the Brain, and write its own status to the Brain.
- **Never:** merge doctrine (it stays human-merged even though the OS is Internal tier, because one bad merge reaches every venture), or set direction.
- **Judged by:** median friction-to-merged-fix time, and the number of hand edits per sync.

---

## 7. Other conflicts in the playbook *(flagged; the ones marked ✅ are fixed in this PR)*

| Where | Conflict with the OS design | Suggested change |
|---|---|---|
| ✅ README / PLAYBOOK / surfaces: "the steward is a Claude Code agent" | False today | Say ownership is under review and point at §6. |
| ✅ `FRICTION.md` header: "reviewed every two weeks" | 24-hour loop | Rewritten. |
| ✅ PLAYBOOK *WIP limit* and README non-negotiable | No hard WIP limits | Review budget for coordinator repos. |
| ✅ PLAYBOOK *Roles → Coordinator*: "Never merges. Pull from Triage" | Tier-specific merging; outcome ownership | The role table now says it per tier. |
| PLAYBOOK *Sandbox*: "experiments test workflow, never features; if the output is a SmartSport feature it wasn't an experiment" | A SmartSport **variant** in the Experiment tier is a product experiment | Keep the sandbox rule for the SmartSport *repo*. Variants are separate Experiment-tier repos, and the sandbox rule doesn't apply to them. Needs Nathan's call on wording. |
| PLAYBOOK *Earned machinery*: "Coordinator (Cursor Project)" | Product name in doctrine; always-on agents | Say "Coordinator" and leave the surface to `docs/surfaces.md` (follow-up with §4). |
| `templates/.claude/settings.json` denies `gh pr merge` for every agent | Experiment coordinators merge | Template variant per tier (template follow-up). |
| `templates/AGENTS.md` landing pad: "WIP limit: one issue" | New WIP rule | Template and sync follow-up. |
| `templates/docs/coordinator.md` (whole brief) | §4 | Template follow-up after §4 is approved. |
| Non-negotiable: "Agents never move issue status" | Tier-specific | Fixed in doctrine for Internal and Experiment. Production unchanged. |
| *Autonomy inside the box*: subagents called at the executor's discretion | Outside judges, never self | Reviewer and evaluator on PR open (automation), §1. |
| `docs/surfaces.md` dated "As of September 2026" | Stale | Re-verify the Cursor/Claude Code rows when a coordinator surface is chosen. |

---

## 8. Follow-ups this PR does not do

1. **Templates:** a tier line in the `AGENTS.md` landing pad, the WIP line, `coordinator.md` per §4, a per-tier deny list, and an Experiment outcome section.
2. **`sync.sh`:** stale patterns for "WIP limit: one issue" and "steward is a Claude Code agent".
3. **Playbook CI:** a protected-paths check that writes the PR section and requires a label; a FRICTION-age check.
4. The **coordinator brief** (§4), once Nathan decides. Lane recalibration (§3) was adopted Dec 1.

---

## 9. Brain check: recorded decisions that conflict with or bear on this

Read-only recall from the Renaissance Brain, Nov 30. Nothing was written.

| Brain memory | Bears on | Conflict? | Suggested resolution |
|---|---|---|---|
| "Agents get soft guidance, not hard rules or blanket bans; they are trusted to use judgment." | Principle 8 (rules in code) | **Tension** | Reconcile, don't reverse. Code enforces only the few rules where being wrong is expensive (protected checks, merge-on-green, secrets, `main`). Everything else stays guidance. If Nathan agrees, supersede the memory with that scoping. |
| Nov 4: "needs Nathan" builds are capped at 3 active at once; agent-buildable ideas queue freely. | WIP (§5) | **Overlaps** | The cap is a review-capacity budget under another name. Either supersede it with "review budget per repo", or keep it as the portfolio cap the per-repo budgets must sum under. Nathan's call. |
| NOVA work runs through Linear with **Star (Grok Bot) as PM lead**; "no custom NOVA coding agents exist yet". | Coordinator activation (§4); one coordinator per repo | **Risk** | Two owners of NOVA's backlog would be the seam rot the playbook warns about. Star shapes and files issues; the coordinator owns dispatch. Write it in both Star's brief and `coordinator.md`. |
| NOVA was moved to **Tier 2** on Nov 4 (behind ODY and Fyra). | Autonomy tiers | **Naming collision** | Portfolio tiers are numbered and autonomy tiers are named. Never call an autonomy tier by a number. NOVA is portfolio Tier 2 and autonomy tier Production, with no contradiction. |
| Medici is the persistent **Chief of Staff** (planned, after the Brain); "Chief" is also the primary Grok Bot. | README: "direction comes from Nathan and the Chief of Staff" | **Ambiguous** | Name Medici in doctrine once it exists. This PR already changes "Nathan and the Chief of Staff" to "Nathan" in README and PLAYBOOK. |
| Nov 23: Grok-side Brain hygiene moved from **Steward to Chief**. | Doctrine ownership (§6) | Consistent | Supports making the Steward Grok Bot a monitor, not an author. |
| Hosted agents (Grok Bot, Muse) are the hands; custom Claude Code agents hold the core judgment. | §4 surface, §6 steward | Consistent | Supports a Claude Code folder agent for both the NOVA coordinator and the future steward. |
| AI Lab bench mode: tools tested overnight in a disposable `smartsport-lab` copy; the lab recommends and never installs into live repos. | Experiment tier | Consistent | The lab is an existing Experiment-tier pattern. It confirms that variants live outside the live SmartSport repo. |
| "Systems should be lean and actually used … expand the OS only when a real need shows up." | Steward folder agent, new principle | Consistent | That's why the steward agent is "later, on a trigger", and why the review budget is one number, not a framework. |
| Execution agents never read the thinking layer (doctrine) vs the Brain as shared agent memory (Nov 22). | Coordinator memory (§4) | **Open** | Proposal: coordinators may **recall** decisions from the Brain, and executors still never read it. The Brain holds meaning, not specs, so a coordinator turns what it recalls into issue text before any executor sees it. |
