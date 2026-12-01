# Changelog — why the doctrine changed

> One entry per merged doctrine PR: date, what was decided, why. This is the steward's memory and the only place the playbook's history lives. Newest at the top. `PLAYBOOK.md` says what the rule is; this file says why it became the rule.

## 2026-12-01 — Renamed to coding-playbook

**Decided by:** Nathan, Dec 1. The rules every agent follows now live in renaissance-agents `RULES.md`, so this repo holds only the coding doctrine, and its name says so. GitHub redirects the old `agent-playbook` URLs, and the local folder is `~/Developer/coding-playbook`. Dated records (`FRICTION.md` entry headers, the Nov 30 review, older CHANGELOG entries) keep the old name, because that was the repo's name then.

## 2026-12-01 — Universal rules move to renaissance-agents; coding parts of the draft constitution merge in; lanes recalibrated

**Decided by:** Nathan, Dec 1. The draft constitution (`CONSTITUTION.draft.md`, never merged) stretched coding rules over every agent. Seven rules that apply to every agent, coding or not, now live in renaissance-agents `RULES.md`. This playbook keeps only what is specific to code and links to them instead of restating them. The repo becomes `coding-playbook` after this PR merges.

- **Review levels** (Step / PR / Demo / Result / Paused) join principle 2. Each autonomy tier names the level its work starts at: Production at PR, Internal at Demo, Experiment at Result.
- **The trust ledger** moves a level per agent and kind of work. New work starts in shadow. Promotion is the human's call, and demotion is automatic and one level, on a revert, an escaped bug, a contradicted claim or a guard violation. A second strike pauses that kind of work.
- **Risk floors for code** replace the old edge list in *The edges*. Floors need a human at any level, and the reviewer may raise a change's risk but never lower it. Sending, spending, publishing and a collaborator's work are `RULES.md` rule 3.
- **Merges** (principle 6): the merge script is the only path to `main`, a GitHub Action reverts any push that skipped it, and agents act through a bot identity whose approvals never count as a human's.
- **Evidence** (principle 4): "done" adds what was not verified, and a run that failed its own checks is recorded as a failure.
- **Loadouts** (principle 5): tools join a role's loadout only after a Lab trial, and a skill is retired when the model passes its evals without it.
- **Lanes (review §3, adopted):** Deep only for work that's expensive to reverse after merge. `strong` tier is no longer a Deep trigger, so hard but reversible work is Standard with a strong builder. "When unsure, go one lane deeper" is retired. Outside Deep, plan approval is async at the PR. The `/spec` template's Deep trigger line matches.
- **Dropped as universal:** the 24-hour friction rule and the outward-action list are now links to `RULES.md` rules 7 and 3. Charters, cards, roles (Medici, Integrity, the Bench) and the attention dials stayed out: they aren't coding rules.
- **Planned, not built:** the trust ledger, merge script, revert Action, bot identity and risk-floor file are each marked "(planned, not built yet)", so the doctrine doesn't claim machinery that doesn't exist. Until the merge script exists, Nathan merges.
- **Not longer:** `PLAYBOOK.md` went from 8,395 to 8,394 words. Wordy passages were tightened to make room, and no rule was removed.

## 2026-11-30 — Re-evaluation against the Renaissance OS: autonomy tiers, rules in code, review budget, 24-hour friction loop

**Decided by:** Nathan, Nov 29 (the OS design). The playbook assumed one human approving each step in each repo. The OS gives agents outcomes, sorts projects into autonomy tiers, and names Nathan's review capacity as the real limit. The full review, with a keep / move to code / tier-specific / retire verdict for every principle and major rule, is `docs/reviews/2026-11-os-re-evaluation.md`. This entry covers only what the PR adopts.

- **Autonomy tiers** (principle 2): **Production** (the human reviews every PR), **Internal** (the coordinator merges to its own integration branch; the human reviews a demo and merges to `main`), **Experiment** (the coordinator merges its own green PRs; the human judges the result). Tiers have names, never numbers, because NOVA's portfolio "Tier 2" already exists.
- **Experiment joins the maturity ladder** between below the line and on the playbook: an outcome statement, CI with a real smoke test, and guard hooks. It never deploys to real users, spends, sends, or touches another repo, and a SmartSport variant is its own repo. Merge-on-green has to be a script, because GitHub Free doesn't enforce rulesets on private repos.
- **Principle 8: rules that matter live in code, and outside judges grade the work.** It is scoped to the few rules that are expensive to break, so it doesn't contradict "guidance, not bans".
- **WIP becomes a review budget** in coordinator-run repos, set by Nathan in `docs/coordinator.md`. Human-driven repos keep one build at a time. Experiments are bounded by time and spend caps instead.
- **Coordinators own outcomes.** Whether they merge is set by the tier, never by the coordinator. Production-tier coordinators keep every existing restriction.
- **Friction gets a fix PR within 24 hours from its owner.** The biweekly review is retired. The last `FRICTION.md` entry (Nov 14) went straight to a fix PR (#23); this makes that the norm.
- **Doctrine ownership is marked under review.** The README and `docs/surfaces.md` said a Claude Code agent was the steward. The Steward is a Grok Bot that monitors, and nobody had owned doctrine. Interim: Nathan owns it, a Claude Code session here authors changes, and the Steward monitors. "Chief of Staff" is dropped from the direction line until Medici exists.
- **Not adopted here (proposals in the review):** lane recalibration (24 of 27 labelled NOVA issues are Deep, and every one is `strong`), the coordinator brief for an always-on agent, and the future steward folder agent. Templates and `sync.sh` are untouched. Their follow-ups are listed in the review's §8.

## 2026-11-14 — `/build` is now `/build-unit`

**Decided by:** Nathan, Nov 14. On NOVA, Cursor never loaded a skill named `build`: not in Customize → Skills, not in the `/` menu. An identical copy named `build-test` loaded. Claude Code ran `/build` fine. Same lesson as `/plan` → `/spec` (Sept 30), from the other tool.

- **`/build-unit`** replaces `/build` everywhere: the skill folder and name, templates, README, PLAYBOOK, coordinator brief, model policy's `@Cursor` delegation example. It also pairs with `/start-unit` and `/close-unit`. Old `/build NV-…` mentions in ventures' history (`DECISIONS.md`, `docs/status.md`) stay.
- **`templates/gitignore` drops `!/.agents/skills/build/`.** The folder is `build-unit/`, which `build/` no longer matches.
- **`sync.sh`** replaces `.agents/skills` wholesale, so a venture's old `build/` folder goes on its next sync. `sync-stale-patterns.txt` flags leftover `` `/build` ``, `` `/build < ``, `@Cursor /build ` and the old exception in venture-owned docs.
- **`docs/surfaces.md`:** naming a new skill means checking both tools (Claude Code's command reference, and that Cursor lists it).

## 2026-11-08 — Commit guard uses git toplevel; real playbook CI; template CI fails until customized; ritual doc fixes

**Decided by:** Nathan, Nov 8. Three gaps blocked trustworthy commits and CI, and four doc contradictions were confusing agents and humans.

- **Commit guard:** `templates/.cursor/hooks/commit-guard.sh` now resolves the repo with `git -C … rev-parse --show-toplevel`, matching `.githooks/pre-commit`. `ci/test-commit-guard.sh` proves the guard finds `secret-scan.sh` and returns deny JSON on a staged fake secret.
- **Playbook CI:** this repo runs shellcheck on hook/bootstrap scripts, `ci/test-commit-guard.sh`, and a `bootstrap.sh` smoke test into a temp dir.
- **Template CI:** the copied workflow job is named and fails loudly until the venture replaces it with stack-specific lint/test steps — no more green echo placeholder.
- **`[MANUAL]` gates:** `/close-unit` aligns with `/build` — list unchecked boxes in the PR, do not claim them; human confirms before merge; `[CI]`/`[ARTIFACT]` failures still block opening the PR.
- **Fast lane:** `/start-unit` no longer treats a missing `lane` label as thin when the issue is Fast lane (`tier: fast`).
- **SETUP cloud checklist:** commit guard is verified with a staged fake secret; `main` is protected by branch rules, not the hook.
- **Loop trials:** reverted trials are undone with `git revert`, not `git reset`.

## 2026-11-04 — `sync.sh` warns on missing `AGENTS.md` sections and stale venture-owned references

**Decided by:** Nathan, Nov 4, 2026. After five venture syncs, hand merges to constitution and repo-owned docs were easy to forget. FRICTION (Sept 30) proposed warnings only — sync still succeeds.

- **Missing sections:** compare each `##` heading in `templates/AGENTS.md` to the venture's `AGENTS.md` (emoji-prefixed headings match after normalization). Print each missing section name.
- **Stale references:** grep venture-owned paths (`AGENTS.md`, `CLAUDE.md`, `VISION.md`, `DECISIONS.md`, `SETUP.md`, `docs/coordinator.md`, `docs/git-workflow.md`, `docs/status.md`, `plans/README.md`) for fixed strings in `templates/sync-stale-patterns.txt` (retired rituals like `/plan-phase`, legacy paths, known retired wording). Print `file:line:…` for each hit. Steward adds a line when templates retire a name or change wording agents must merge by hand.
- **`ci/test-sync-warnings.sh`** exercises a dirty fixture (missing section + stale string) and a bootstrapped clean fixture (quiet).

## 2026-10-01 — `/spec` writes a Deep issue's plan in the same run, and folds answered questions

**Decided by:** Nathan, Oct 1. Under #16/#17, a thin issue that specced out Deep took two strong-model sessions and two reviews: `/spec` → issue spec → promote → a new session, `/spec` again → build plan → review → `/build`. The second session re-read the same code the first had just read. Separately, answered `## Needs human` items needed a separate fold step (Linear agent or human) before `/spec` would proceed (FRICTION, Sept 30).

- **A Deep issue spec continues straight into the build plan** when it has no open `## Needs human`. One review covers both; promoting to Todo approves both.
- **Open questions still stop the run after the spec,** because the plan depends on the answers.
- **Every `/spec <issue-id>` run starts by folding:** if every `## Needs human` item has a human reply, it writes `## Decided`, updates what the answers change, resolves the threads, and continues. It stops on anything unanswered and never infers an answer from silence or a recommendation.
- Also: `/spec` won't write a second plan when the issue's plan branch already exists. It links the existing plan and revises it only on request.

## 2026-09-30 — `/plan` renamed `/spec`

**Decided by:** Nathan, Sept 30. NOVA's first `/plan NV-2` landed in Claude Code's native plan mode: read-only, proposing to write the plan file instead of writing it, with an extra approval that added nothing. Cause: Claude Code has a built-in `/plan [description]` that enters plan mode, and Cursor has a Plan mode too. The skill's name collided with a built-in.

- **The ritual is `/spec`** (skill folder `.agents/skills/spec/`). It names its three outputs by what they produce: a **breakdown** (project → issues), an **issue spec** (thin issue → criteria, gate, lane, tier), a **build plan** (Deep-lane issue → plan file on its branch). "Spec mode / project mode / issue mode" are gone, so "`/spec` in spec mode" can't be ambiguous. "Plan" survives only as the Deep-lane *document*, which no tool mistakes for a command.
- The skill says to run in a normal session, never in a read-only plan mode. Principle 3 and `docs/surfaces.md` record the collision.
- `sync.sh` replaces `.agents/skills` wholesale, so ventures lose the old `plan` folder on their next sync. Their `AGENTS.md` and `plans/README.md` references are hand-edited in the sync PR.

## 2026-09-30 — Thin issues stay unlabeled until spec mode; lane labels are standard/deep

**Decided by:** Nathan, Sept 30. The first lane backfill on NOVA marked 18 of 23 issues Deep, almost all of them *provisional* labels on thin issues. "When unsure, go one lane deeper" meets a one-liner and always goes deeper. Lane and tier are judgments about a spec; a thin issue has none. The planning agent had also flagged the deeper gap: the doctrine said thin issues "get their criteria when they approach Todo," but no ritual did it.

- **Thin issues carry no `lane` or `tier` label.** "No lane" is the signal that an issue needs a spec, and a *Backlog with no lane* view is the ready-to-spec list.
- **`/plan <issue-id>` gains spec mode.** On a thin issue whose blockers have merged, it writes criteria, gate, protected checks, lane and tier against the code as it is then, puts product calls under `## Needs human`, and stops. **Promotion to Todo is the approval**, and Todo now explicitly requires a spec. A `deep` result gets its plan from a second `/plan <id>`. Re-running `/plan <project>` specs the next one or two unblocked thin issues. `/close-unit` names the thin issues each PR unblocks. `/start-unit` refuses an issue with no lane.
- **Lane labels are `standard` and `deep` only.** Linear label names are workspace-unique, and `fast` already belongs to the tier group. A Fast-lane issue is filed while it's being fixed, so a label that decides "plan first?" has nothing to decide. The doctrine now calls the model group `tier`, matching the workspace.

## 2026-09-30 — Deep-lane plans live on the issue branch; `/build` un-ignored

Two gaps found while syncing #12 and answering "how does `/build` work with a Deep-lane issue?"

- **Deep-lane plans had no home a builder could reach.** `/plan <issue-id>` wrote `plans/features/…` into the working tree and never said to commit it. Since #10, `/start-unit` refuses a dirty tree and branches from `origin/main`, so a local plan file blocked the build, and a cloud agent could never have seen it. Now `/plan <issue-id>` cuts `<issue-id>-<slug>` from `origin/main`, commits and pushes the plan there (no PR), and links it on the issue. `/start-unit`/`/build` resume that branch, and `/close-unit` deletes the plan in the unit's PR, so it never touches `main`. **Approval is the human starting the build** (`/build`, `/start-unit`, or `@Cursor /build`). Plan revisions are requested as issue comments and made on the same branch.
- **`templates/gitignore`'s `build/` rule swallowed `.agents/skills/build/`**, so `/build` would never have been committed in any bootstrapped repo. The template gains `!/.agents/skills/build/`. `sync.sh` now warns when any synced file is gitignored in the target. NOVA and SmartSport got the negation by hand in their `/build` sync PRs (nova#5, smartSportApp#32).
## 2026-09-30 — Lane recorded on the issue; a Deep-lane plan can lower the build's tier

**Decided by:** Nathan, Sept 30.

- **Lane is explicit.** Nathan couldn't tell whether an issue was Deep-lane except by reading its `strong` model tier, and the steward's own shorthand ("strong basically means Deep") encouraged that. Lane (does it need a plan first?) and model (who builds it?) are separate questions that happen to share triggers. `/plan` now writes a `Lane:` line and a `lane` label (`fast` / `standard` / `deep`) on every issue it files, provisional on thin issues. `bootstrap.sh` lists the label group.
- **The plan re-rates the build.** "Schema/auth/prompts/safety → `strong` regardless" meant a Deep-lane plan never made its build cheaper, which undercut the premise of one strong plan amortized over cheaper execution. Now the plan's Model line may say `mid` when it leaves the builder no judgment calls, even for schema or data-model work. **Auth, safety behavior, and user-facing prompts stay `strong`** for the build. A `mid` build that escalates reruns on `strong`, as before.

## 2026-09-30 — Starting a build moves the issue to In Progress

**Decided by:** Nathan, Sept 30. The status rule protects the human's *approvals*: accept out of Triage, promote into Todo. But Linear's GitHub integration moves status only on PR events (verified against Linear's docs), so an issue being built by `/build` read "Todo" until the PR opened. That misstated the work and hid the WIP limit. Now, when a human runs `/build` or `/start-unit` on a Todo issue, the agent moves that issue Todo → In Progress as its first write. This is the third exception, after undoing your own mistake and the Fast lane. Typing the command was the approval; the status move just records it. No agent ever moves an issue into Todo, Backlog, or Done. The steward's own standing rule, "never move a tracker issue's status", is unchanged: the steward doesn't build units.

## 2026-09-30 — `/build`: build mode beside pair mode

**Decided by:** Nathan, Sept 30.

`/start-unit` and `/close-unit` were split on purpose. On SmartSport, agents that built all the way to a PR produced user-facing work that passed its tests but didn't do what Nathan wanted, and he needed to refine it with the agent before a PR existed. That need is real and stays (**pair mode**). But since *Autonomy inside the box* (#7), most units don't need the pause. Cloud agents, the coordinator, and strongly gated issues should run straight to a PR, and NOVA's browser evaluator will put recordings on UI PRs. So a new **`/build`** runs `/start-unit` then `/close-unit` without stopping (**build mode**); the human iterates by commenting on the PR.

- `/build` holds no steps of its own. It executes the two unit rituals' files, so a fix like #10 reaches all three.
- It keeps every approval: Todo only, the Deep-lane plan approved first, escalations stop the run, never merges. `[MANUAL]` items go to the PR as unchecked boxes.
- Considered and rejected: making `/start-unit` auto-close when its gate passes (the steward's first proposal). That removes the pause pair mode exists for.
- Standard/Deep lanes, `AGENTS.md` rhythm, README, coordinator dispatch, and Linear delegation examples now name `/build`.

## 2026-09-30 — Branch from `origin/main`, merge it before the PR

NOVA's first unit (NV-1) was cut from a local `main` still at the scaffold commit, after nova#1 had merged on GitHub. The branch missed #1's design notes and landing-pad lines, and its `AGENTS.md` looked like it had reverted. SmartSport had hit the same thing. Cause: `/start-unit` ran `git checkout -b` from whatever was checked out. Merges happen on GitHub's servers (web, mobile, Linear Reviews, `gh pr merge`), so local `main` is almost always behind in this workflow, laptop included.

Fix, in the ritual rather than in anyone's memory:
- `/start-unit` refuses a dirty tree, fetches, and cuts the branch from `origin/main` (`--no-track`). A resumed branch merges `origin/main`.
- `/close-unit` fetches and merges `origin/main` before pushing, re-runs `[CI]` items if that brought changes, resolves only in-scope conflicts, and never force-pushes. Its `allowed-tools` gain `git fetch`/`git merge`, plus the `git rm` its own step 4 already needed.
- `docs/git-workflow.md` explains why.

Not adopted: auto-pulling local `main`. Branching from `origin/main` makes local `main`'s staleness irrelevant, and it can't fail on local changes. A NOVA-only patch to the skill was also declined: `sync.sh` replaces skills wholesale, so it would have been overwritten and SmartSport would never have received it.

## 2026-09-29 — Bootstrap friction from NOVA: root commit, retired stubs, VISION header

NOVA was bootstrapped on Sept 28–29 and surfaced three small gaps; Nathan decided each.
- **Root-commit exception** (principle 6, `bootstrap.sh` next steps). "Never commit to `main`" had no answer for a brand-new repo, where there's nothing to branch from. The scaffold's root commit goes on `main`, made by the human or on the human's explicit say-so. Nothing else is exempt.
- **`/plan-phase` and `/plan-feature` stubs removed from templates.** They were kept for one sync cycle so muscle memory wouldn't fail silently (PR #4). SmartSport has had its cycle, and a new repo has no muscle memory to protect, so shipping them into NOVA was pure noise. `sync.sh` replaces `.agents/skills` wholesale, so they drop out of a venture on its next sync.
- **`templates/VISION.md` header** said day-to-day "how" lives in `plans/`, which contradicts the one-mode doctrine (PR #3). It now says what's next lives in the declared tracker, and `plans/` holds Deep-lane specs only.

## 2026-09-28 — `.claude/settings.json`: deny list for protected checks

Follow-up to PR #7, approved by Nathan: "go on settings.json, with a deny list that includes the verifier and CI paths." The template now ships `.claude/settings.json`.
- **deny:** CI config, git and Cursor hooks, `evals/`, force-push, pushing to `main`, `--no-verify`, `git config core.hooksPath`, `gh pr merge`.
- **allow:** routine git/`gh`/project-check/Playwright commands.
- **Verifier paths:** protected material goes under `evals/` by convention. A verifier elsewhere (e.g. the kernel spike's `spike/bench/`) gets its own deny line, added by the issue that builds it. Because `.claude/` is a protected path, that edit is human-approved.

**Changed from what was proposed in #7.** The proposal said "`acceptEdits` + allow rules." Claude Code's docs now say the built-in starting mode is **auto**, and a project-level `defaultMode` of anything else overrides it. `acceptEdits` would therefore have *reduced* agent latitude, so the template sets no `defaultMode`. Deny rules apply in every mode.

**Stated limit.** Edit-deny covers file tools, `sed`/`tee`, and redirects, but not a script that writes the file itself. The deny list is a tripwire; the reviewer's `BLOCK` stays the gate. `sync.sh` seeds the file if missing and never overwrites it, because each repo's deny list grows over time.

## 2026-09-28 — Autonomy inside the box: in-task autonomy, loop bounds, loop issues, evaluator

**Decided by:** Nathan + Chief of Staff, Sept 28. **Doctrine-freeze exception:** this is foundational, and NOVA's first issue is days away. Changing it after NOVA has run a dozen units costs more than changing it now.

**Why.** Nathan asked whether "earned machinery" had become too conservative. The two references were Karpathy's `autoresearch` (March 2026) and DHH's Rails World keynote (Sept 23). In `autoresearch`, an agent edits a training script, runs a 5-minute experiment, checks one metric, and keeps or reverts the change. It ran about 700 trials in two days with no human in the loop. That works because of a cheap verifier the agent can't edit, plus a written loop spec (`program.md`). In the keynote, 37signals is "pencils down" on hand-written code: engineers hand an agent an outcome and review what comes back, and hand-writing code is a signal that the agent workflow needs repair. The model the two share: **total autonomy inside a box, with a human who owns the edges of the box.** Neither builds sprawling toolkits, and both give agents far more in-task latitude than the playbook stated. The old "earned machinery" rule mixed two separate things, overhead and autonomy. This change separates them.

**What changed.**
- New *Autonomy inside the box* section. Inside an approved issue, an agent edits, runs, iterates to a green gate, calls subagents, commits, and opens the PR without asking. The box is the gate, the protected checks, one branch, and the loop bounds. The edges stay human: what's next, merge, anything irreversible or external.
- **Protected checks:** gate tests existing at branch start, eval sets, fixtures, scorers, rubrics, and CI config. The spec protected "the test files named as the gate," but executors usually *write* the gate's tests. So tests the agent adds are reviewed, not protected. Weakening, skipping, or deleting an existing test is forbidden. The reviewer `BLOCK`s a PR that touches a protected check unless changing that check is the issue's purpose.
- **Loop bounds** table and a four-part escalation note.
- **Principle 5 reconciled.** "Escalate on first failure" contradicted "up to 3 correction rounds." A correction round is now normal work inside a run. A *run* fails when it hits a loop bound or its PR is `BLOCK`ed, and the next run goes to the strong tier.
- **Loop issues** with a `## Loop spec` modeled on `program.md`, plus the NOVA geometry-kernel spike as the worked example. Added requirements: the verifier ships first as its own issue (a loop can't build its own judge), and the loop yields evidence, while the decision it informs goes to `DECISIONS.md`.
- **Evaluator** role and `templates/.claude/agents/evaluator.md`. A fresh-context agent drives the running app with Playwright against the acceptance criteria, strict by instruction. Pattern from `affaan-m/ecc`'s generator/evaluator pair, taken as reference only; the repo is not a dependency. `sync.sh` now copies every subagent.
- **Earned machinery unchanged in substance.** It now says outright that the trigger guards against overhead, not risk, and that in-task autonomy is never earned.

## 2026-09-22 — Stacked doctrine restored to `main`; steward handoff

PRs #3, #4 and #5 were stacked. #3 merged to `main`; #4 then merged into #3's branch and #5 into #4's, so `main` never received `/plan` or the roles/surfaces rewrite, and the CHANGELOG entries below for #4 and #5 were not on `main` either. Nothing retargeted them because `delete_branch_on_merge` is off in this repo — with it on, GitHub retargets a stacked PR to `main` when its base branch is deleted on merge. SmartSport's sync (smartSportApp#30) was taken from the top of the stack, so for a while the sandbox carried doctrine the playbook's own `main` did not. This PR carries #4 and #5's content to `main` unchanged. No doctrine was rewritten in the process.

Also: the stewardship moved from the Cursor playbook thread to a Claude Code agent. The one addition made on handoff: a Cursor-mechanics PR adds its own `CHANGELOG.md` entry, and the steward never reverts one without asking Nathan.

## 2026-09-22 — Roles, not products (PR #5)

The orchestration section named Cursor Projects, Automations, Remote Control, the Cursor iOS app, Grok Bot, and Claude Code desktop inside doctrine, so every vendor change produced a doctrine error. Case in point: the doctrine claimed a Cursor Remote Control session inherits the chat's project-scoped `.cursor/mcp.json`; Cursor's docs say the worker's MCP comes from the Cloud Agents configuration routed by transport (stdio on the Mac, HTTP on Cursor's backend), and that a named `worker=` machine can be targeted from Linear/Slack/GitHub. Rewrote the section as roles (tracker / human / coordinator / executor / reviewer / supervisor / thinking agent) with does / never does / owes, plus two evidence lanes chosen by where the executor runs. Product facts moved to a new, dated `docs/surfaces.md`, including the Remote Control correction, the Claude Code desktop simulator pane's Xcode 26.x requirement, and the Codex line (overflow + review only; repo is source of truth; confirm hooks fire before trusting a commit). `README.md` rewritten as the onboarding doc for the steward and anyone else landing here — no history of the old system except in this file.

**Amended the same day, on Nathan's review:** (1) "human, on a phone" → the human; phone-reviewability is the design bar, not a rule about where review happens. (2) Supervisor's *never does* dropped "write code" — the agent in that role may code elsewhere; in the role it verifies. (3) Steward scope: Cursor threads may open narrow PRs for verified Cursor-mechanics corrections (Nathan overrode the CoS's stricter "FRICTION.md only"). (4) SmartSport is the sandbox regardless of whether its feature work is paused; the pause itself is a portfolio call, not doctrine.

## 2026-09-22 — One planning ritual: `/plan` (PR #4)

`/plan-phase` and `/plan-feature` were the same act at two sizes; the split existed because the phase folder predated the tracker. Merged into `/plan <arg>`: an issue id → issue mode (Deep-lane spec into `plans/features/`), anything else → project mode (decompose into thin issues in the tracker). Done now rather than later because the blast radius was near zero — SmartSport paused, NOVA not yet bootstrapped — and it never gets cheaper. The old names ship as one-line deprecation stubs for one sync cycle so muscle memory doesn't fail silently, then get deleted from templates.

## 2026-09-22 — One mode, per-repo tracker, organizing work, WIP limit, earned machinery (PR #3)

**Decided by:** Nathan + Chief of Staff (Renaissance HQ), Sept 19–22; reviewed and executed by the Cursor playbook thread as its last doctrine change before the steward took over.

- **Removed "phase mode vs continuous mode."** The split was a transition artifact from when the phase folder predated Linear. It produced two queues, two branch conventions, two rituals, and hid pre-v1 work from non-technical co-founders (who can see Linear, not `plans/`). A phase is now a tracker project; all work is issues from the first commit; the branch is always `<issue-id>-<slug>`.
- **`/plan-phase` files issues, not files** — and fully specifies only the first one or two. A greenfield decomposition is wrong by the fourth unit; over-specified issues are worse than over-specified plan files because agents treat issue text as the spec. Thin issues get criteria as they approach Todo.
- **Tracker declared per repo; GitHub Issues sanctioned for the solo tier.** The rule "Issues are Linear issues, GitHub Issues are unused" was written to stop one SmartSport agent from wandering and was too strong as portfolio doctrine. Linear is for work with stakeholders beyond Nathan (ventures); GitHub Issues for solo tools, MCP servers, open source — same playbook, same rituals. Also the practical reason: Linear free tier allows two teams and SmartSport + NOVA use both. A **below-the-line** tier (throwaway scripts: `AGENTS.md` only, no loop) was named explicitly.
- **Object definitions and graduation path** (Weekly Goal / Project / Milestone / Issue / labels; Notion → Triage → Backlog → project → Todo). An issue is a session of work, not a change: in-scope tweaks are commits, out-of-scope finds are new issues, polish is captured into one Backlog issue per project and worked as a single session.
- **Status ownership stated precisely** so nobody guts `docs/status.md`: tracker owns delivery state, Notion links, repo keeps code-side history. Whether `status.md` survives long-term is a friction-log item.
- **WIP limit:** one issue being built per repo; open PRs awaiting review don't count (the tracker holds them In Progress by automation); parallel cloud-delegated units only when a coordinator exists.
- **Earned machinery replaces the stage ladder** for coordinator / automations / bot reviewer: each turns on by a trigger (Todo outgrows your head; a ritual repeated ~5×; reviews being skimmed), all off by default. The repo-hardening ladder (CI, branch protection, secret scanning, staging) stays stage-based. "Maybe direct commits to `main`" was removed from every tier that has a tracker.
- **Bug intake:** found-while-coding → Fast lane, the coding agent files and fixes; found-while-using → one-line Triage capture, tracker agent shapes product side only, code-aware agent investigates read-only first. No meaningful change merges without an issue.
- **Model policy routes by tier, not tool loyalty:** `fast`/`mid` → Cursor; `strong` → Claude Code on Opus 5.5 starting at medium effort; Codex → overflow and second-opinion review only. Planning happens where the budget resets often. Account-level billing facts stay out of templates — for the record: the reason Codex is "not structural" is that the ChatGPT student promo it runs on ends around January 2027.
- **SmartSport paused (Sept 19) and made the sandbox; NOVA becomes the reference implementation** once it has code. Experiments test workflow, never features.
- **Playbook steward** defined: one Claude Code agent is the only writer of doctrine and templates; direction from Nathan + Chief of Staff; memory in `PLAYBOOK.md` / `CHANGELOG.md` / `FRICTION.md`. Cursor threads log corrections in `FRICTION.md` rather than opening PRs — one writer, no exceptions, to avoid recreating the two-writer problem.
- **New files:** `FRICTION.md`, `CHANGELOG.md`.

## 2026-09-21 — Proportional rigor: fast / standard / deep lanes (PR #2)

Every change went through Triage → plan file → `/start-unit` → `/close-unit`, which was all ceremony for bugs already diagnosed in a coding session. Lanes scale approval and planning with risk; the issue, PR, and evidence never shrink. Fast lane: human "go" in chat → agent files the issue straight into In Progress → fix + evidence → PR. Standard: Todo issue is the spec. Deep: `/plan-feature` → human review. Also: who shapes an issue depends on code access (tracker agent = product side, code agent = technical side).

## 2026-09-20 — Claude Code as a first-class surface (PR #1)

Claude Code desktop gained an embedded iOS Simulator panel, a browser pane, and its own Remote Control, so the one-line "debugging surface" entry undersold it. Added a project `.mcp.json` to the iOS overlay (parity with Cursor), a tier → Claude model mapping in the model policy, and an `AGENTS.md` rule that scoped `.cursor/rules/*.mdc` bind non-Cursor agents too. Known limitation recorded later: the simulator pane requires Xcode 26.x via `xcode-select` and does not work with Xcode 27's Device Hub.
