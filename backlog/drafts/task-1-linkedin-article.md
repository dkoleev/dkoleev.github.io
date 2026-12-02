# Why two-axis agent code review was not enough for our Unity CI pipeline

> **Publishing note:** Attach `assets/images/orchestrating-parallel-coding-agents/linkedin-three-axis-review.png` as the single diagram for this LinkedIn article.

When you run coding agents in parallel across separate Git worktrees, review becomes the bottleneck. Early in my Unity mobile game template (`unity-mobile-game-template`), I wired my task orchestrator ([`implement-tasks`](https://github.com/dkoleev/skills)) to Matt Pocock's `code-review` skill from [`mattpocock/skills`](https://github.com/mattpocock/skills). That skill checks two axes: **Spec** (did the diff satisfy the acceptance criteria?) and **Standards** (does it follow the repo's rules and Fowler's smell baseline?).

Two axes worked well for routine features, then broke down on higher-risk work. A diff can obey every coding rule and match every line of the ticket while still shipping a subtle bug, a race over shared resources, or an untested branch. At the same time, every task paid the same review cost regardless of risk, and stylistic smell findings could trigger extra back-and-forth rounds.

To solve both problems, I built a first-party [`task-review`](https://github.com/dkoleev/skills) skill paired with risk-based cross-harness routing.

## The design decision: three independent axes plus Review Depth

`task-review` splits review into three separate axes where a pass on one never hides a failure on another:

1. **Spec** (from `mattpocock/skills`): verifies every acceptance criterion and flags scope creep.
2. **Standards** (from `mattpocock/skills` + repo rules): checks `AGENTS.md`, ADRs, and domain glossary terms, while keeping Fowler's smell baseline strictly as `note` findings so judgment calls never open correction loops.
3. **Correctness** (adapting the concrete-case rule from [`ponytail-review`](https://github.com/DietrichGebert/ponytail)): checks for bugs, security or data-loss risks, missing tests on risky branches, and scale/speed issues. Every blocking finding must name a concrete, reachable production scenario.

Instead of running the same review on every diff, each routing rule in `implement-tasks` sets a **Review Depth** (`none`, `light`, `standard`, or `deep`), and the Runner automatically raises depth to `deep` whenever a diff touches sensitive paths, public interfaces, or concurrency logic.

## How it worked on a real task: TASK-35 (Android Device Smoke)

*[Insert diagram: `linkedin-three-axis-review.png`]*

While building an on-demand Android **Device Smoke** GitHub Actions workflow (`TASK-35`, `PR #32`), a second agent was running concurrently on a `QualitySettings` `vSyncCount` fix (`TASK-33`, `PR #31`) in its own worktree.

Because `TASK-35` added a CI workflow sharing a single physical phone queue (`android-device`) and modified self-hosted runner setup scripts, the router matched the top rule (`High-risk / architectural`):

- **Worker:** `codex` (`gpt-6.2-sol`, medium effort)
- **Independent Reviewer:** `claude` (`opus`, medium effort, different harness and model family)
- **Review Depth:** `deep` (tracing the full workflow and shared runner workspace)

In Round 0 (`69642ef`), the `claude` Reviewer passed all three axes with `0 blocking` findings (`verdict: pass`, `approval=human`), yet its four `note` findings caught two practical issues before merge:

- Under **Standards**, it noticed `actions/checkout` used the default `clean: true`. On our self-hosted Windows runner, `git clean -ffdx` would wipe Unity's shared `Library/` cache, adding roughly 5 minutes of cold asset import to every Device Smoke run and to the next `PR Tests` run.
- Under **Correctness**, it noticed the job summary was written only after the 2D/3D mode loop finished. If a run hit the 90-minute timeout or was cancelled mid-run, the GitHub job summary would stay completely empty.

Because `TASK-35` touched sensitive CI paths and had a post-merge manual phone check (AC #6), the Approval Gate paused and showed me those notes in the Summary Pane. Neither issue had triggered a noisy automated retry loop, but seeing them clearly in `summary.md` made the fix obvious. I requested both changes in Round 1 (`c372efd`), the Reviewer ran a delta-only re-review (`69642ef..c372efd`) with zero findings, `PR Tests` passed on the self-hosted runner, and `PR #32` merged cleanly.

## Read the full case study

The full engineering case study walks through the entire pipeline: deep-module assembly boundaries in Unity, `grill-with-docs` / `to-spec` / `to-tickets` planning in `Backlog.md`, parallel Herdr worktree dispatch, the local routing editor, `SHIP_PR` handoff, GitHub Actions failure loops, and where automation intentionally stops.

- Full case study: [Orchestrating parallel coding agents on a Unity project](https://dkoleev.github.io/2026/12/02/orchestrating-parallel-coding-agents.html)
- Open-source skills repository: [github.com/dkoleev/skills](https://github.com/dkoleev/skills)
