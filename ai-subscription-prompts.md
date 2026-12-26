# AI Subscription Utilization Prompts

Saved: 2026-12-26

High-leverage, autonomous prompts for turning spare or expiring AI coding-agent subscription capacity into lasting codebase, performance, and workflow improvements.

> **General rule:** Prefer ambitious, well-defined prompts with measurable targets over `/goal` (`18:36`). When running before a quota reset, append the [Usage Reset Addendum](#usage-reset-addendum).

---

## Quick-Start Combo

To turn expiring usage into permanently more productive coding agents:

1. **Run simultaneously across active repos:** `#1` (AI usage audit), `#2` (AI slop audit), `#7` (compute bottlenecks), `#8` (10x faster tools), `#11` (backlog cleanup), and `#17` (best autonomous prompts).
2. **Feed the findings into:** `#3` (turn failures into evals) and `#13` (reduce future token consumption).

---

## Quick Reference

| # | Prompt | Category | Highlight |
|---:|---|---|---|
| 1 | [Audit your AI usage history](#1-audit-your-ai-usage-history-) | Agent & Workflow | ⭐ Enormous value |
| 3 | [Turn agent failures into automated evaluations](#3-turn-agent-failures-into-automated-evaluations-) | Agent & Workflow | ⭐ Compounding gains |
| 7 | [Find compute bottlenecks](#7-find-compute-bottlenecks-) | Agent & Workflow | ⭐ Favorite structure |
| 8 | [Make agent tools 10x faster](#8-make-agent-tools-10x-faster) | Agent & Workflow | Tool latency |
| 13 | [Reduce future token consumption](#13-reduce-future-token-consumption) | Agent & Workflow | Context trimming |
| 14 | [Determine when cheaper reasoning is sufficient](#14-determine-when-cheaper-reasoning-is-sufficient-) | Agent & Workflow | ⭐ Reasoning calibration |
| 17 | [Find your most successful autonomous prompts](#17-find-your-most-successful-autonomous-prompts) | Agent & Workflow | Prompt mining |
| 18 | [Preserve agent history](#18-preserve-agent-history) | Agent & Workflow | Retention config |
| 2 | [Deep AI slop audit](#2-deep-ai-slop-audit-) | Codebase & Quality | ⭐ Deleted 324k LOC |
| 10 | [Find and fix overlooked bugs in parallel](#10-find-and-fix-overlooked-bugs-in-parallel) | Codebase & Quality | Parallel bug hunting |
| 12 | [Find unnecessary unit tests](#12-find-unnecessary-unit-tests) | Codebase & Quality | Test suite pruning |
| 15 | [Multi-model code review](#15-multi-model-code-review) | Codebase & Quality | Adversarial review |
| 4 | [Reduce network traffic by 50%](#4-reduce-network-traffic-by-50) | Performance & Infra | 3-hour swarm run |
| 5 | [Reduce application loading data by 80%](#5-reduce-application-loading-data-by-80) | Performance & Infra | Target < 300 KB |
| 6 | [Reduce database storage by 80%](#6-reduce-database-storage-by-80) | Performance & Infra | Snapshot-validated |
| 9 | [Make CI significantly faster](#9-make-ci-significantly-faster) | Performance & Infra | Get steps < 5 min |
| 16 | [Make development environments parallelizable](#16-make-development-environments-parallelizable) | Performance & Infra | Concurrent agents |
| 21 | [The generic ambitious optimization prompt](#21-the-generic-ambitious-optimization-prompt) | Performance & Infra | Reusable template |
| 11 | [Clean up your entire backlog](#11-clean-up-your-entire-backlog) | Backlog & WIP | Closed 385 / 1,000 |
| 20 | [Catch up and finish abandoned work](#20-catch-up-and-finish-abandoned-work) | Backlog & WIP | Revive stale threads |
| 19 | [Port the entire project to Rust](#19-port-the-entire-project-to-rust) | Experimental | Benchmark & evaluate |

---

## Usage Reset Addendum

*Timestamps: `32:58`, `35:13`*

Append this to any prompt when burning remaining quota before a reset:

```text
My subscription usage resets at [DATE, TIME, TIMEZONE]. Use the remaining time productively. Parallelize heavily across independent subagents where beneficial. Set a timer if supported. Stop immediately before the reset, including outstanding subagents, and summarize completed work, verified results and remaining opportunities. Use only my existing subscription and available resources. Do not incur additional charges.
```

> **Note:** A prompt alone isn't a guaranteed hard cutoff—use an actual execution deadline if your tooling supports one.

---

## Agent & Workflow Optimization

### 1. Audit your AI usage history ⭐
*Timestamp: `33:45` — Reportedly delivers enormous value.*

```text
Go through my entire history of using coding agents over the last 30 days. Find places where things were inefficient or blocked for silly reasons. Dig deep into cases where agents took longer than expected. Identify recurring problems and recommend concrete improvements to our tooling, skills, configuration and development workflow.
```

### 3. Turn agent failures into automated evaluations ⭐
*Timestamp: `34:23`*

```text
Go through my entire agent history across all available machines. Identify recurring failure cases and turn them into reproducible evaluations. Recreate the original environment, including skills, tools, system prompts, CLAUDE.md and AGENTS.md. Confirm that each evaluation reproduces the original failure. Then systematically improve our instructions, skills and tools until the evaluation scores are as high as possible. Parallelize heavily.
```

### 7. Find compute bottlenecks ⭐
*Timestamp: `24:12` — One of the author's favorite prompt structures.*

```text
Audit my agent history and find places where we were bottlenecked by compute. How can we use less compute? How can I give you more compute to accomplish more work? Identify specific bottlenecks and prioritize improvements by their expected impact.
```

### 8. Make agent tools 10x faster
*Timestamp: `24:19`*

```text
Audit my history and identify slow tool calls. Calculate how much time agents spend waiting on different operations. Which operations could we make 10x faster? Investigate the underlying causes and propose measurable improvements.
```

### 13. Reduce future token consumption
*Timestamp: `35:57`*

```text
Now that our evaluations achieve a perfect score, systematically reduce the amount of context required to achieve that score. Trim unnecessary instructions, skills, documentation and tool output without compromising quality. Measure token savings and commit the evaluations so we can detect future regressions.
```

### 14. Determine when cheaper reasoning is sufficient ⭐
*Timestamp: `36:31`*

```text
Review my history of tasks performed using High, XHigh and Max reasoning. Turn at least 10 representative tasks into reproducible evaluations. Run them with Low and Medium reasoning and determine which tasks could have been completed without a meaningful regression in quality. Help me develop practical guidelines for choosing reasoning levels.
```

### 17. Find your most successful autonomous prompts
*Timestamp: `16:22`*

```text
Search my agent history for threads where I sent a single prompt, the agent worked autonomously for a long time, and the resulting PR was ultimately merged. Extract the original prompts and identify what made them successful.
```

### 18. Preserve agent history
*Timestamp: `24:49`*

```text
Review all coding-agent configurations across my machines, including Claude Code and Codex. Identify history retention settings and configure them to preserve at least six months of history where supported.
```

---

## Codebase Quality & Review

### 2. Deep AI slop audit ⭐
*Timestamp: `37:26` — Helped delete 324,000 lines of code.*

```text
Perform a comprehensive slop audit of this entire codebase. Research common patterns of useless AI-generated code, then search our repository for them. Use extensive parallel subagents and leave no stone unturned. Return a detailed inventory of each type of slop, where it exists, how much could be deleted, and any additional improvement opportunities.
```

### 10. Find and fix overlooked bugs in parallel
*Timestamps: `10:31`, `11:16`*

**Step 1 — Discover:**

```text
Investigate this application comprehensively for bugs, missing functionality and implementation gaps. Return a numbered list of findings with supporting evidence.
```

**Step 2 — Fix in parallel:**

```text
Address findings [numbers]. First confirm each issue still exists against the latest code and is worth fixing. Start an independent thread for each confirmed problem and create separate PRs. Have each implementation verified by two independent reviewers, with a maximum of three review rounds. Report back when each fix is verified, worthwhile and low-risk to merge.
```

### 12. Find unnecessary unit tests
*Timestamp: `38:05`*

```text
Hunt through the entire codebase and Git history for unit tests that have never prevented a regression, duplicate existing coverage or provide little meaningful protection. Identify candidates for removal and explain the risk of removing each one.
```

> **Caveat:** Review candidates before deleting—a test can still be valuable even if it has never failed.

### 15. Multi-model code review
*Timestamp: `26:34`*

```text
Have two other independent models review this implementation. Verify that it is correct, sound and as simple as reasonably possible. Have them run the implementation, inspect the history and challenge each other's assumptions. Iterate until everyone agrees the implementation is good, with a maximum of five review rounds.
```

---

## Performance & Infrastructure

### 4. Reduce network traffic by 50%
*Timestamp: `19:16` — Example ran for three hours.*

```text
Use a swarm of agents to minimize the total number of bytes sent and received by this application over the network. Aim for a 50% reduction. Measure improvements, verify correctness and create separate PRs as you go. Give every PR a common title prefix so they are easy to identify and revert.
```

### 5. Reduce application loading data by 80%
*Timestamp: `20:33`*

```text
Reduce the amount of data required to open the application and load individual views by approximately 80%, particularly on mobile. Iterate until you reach the target or exhaust reasonable opportunities. Consult independent reviewers throughout, investigate existing related PRs and verify every optimization. Aim for an initial data load below 300 KB.
```

### 6. Reduce database storage by 80%
*Timestamp: `22:38`*

```text
Investigate how we can reduce the amount of data stored by our application by 80%. Use representative database snapshots to validate your findings. Distribute investigations across available machines without overloading them. Measure each improvement and verify that no required data or functionality is lost.
```

### 9. Make CI significantly faster
*Timestamps: `2:47`, `12:39`*

```text
Review our pull requests, releases and CI history. Identify where we spend the most time waiting. Hunt for operations taking longer than five minutes and get them below five minutes. Investigate caching, parallelization, unnecessary work and opportunities to simplify the pipeline. Verify improvements with actual measurements.
```

> **Tip:** Check T3 Code's GitHub repository for CI optimization patterns.

### 16. Make development environments parallelizable
*Timestamps: `21:25`, `23:15`*

```text
Investigate everything preventing multiple agents from independently running, testing and verifying this application simultaneously. Improve our development environment so that multiple worktrees, servers, databases and test instances can run concurrently without interfering with one another.
```

### 21. The generic ambitious optimization prompt
*Timestamp: `23:46` — Reusable template for aggressive, measurable targets.*

```text
Make [component] [X]% faster or smaller. Explore every reasonable opportunity, parallelize independent investigations, establish a baseline, verify improvements and keep iterating until you reach the target or exhaust viable approaches. Produce independently reviewable changes with before-and-after measurements.
```

---

## Backlog & Abandoned Work

### 11. Clean up your entire backlog
*Timestamps: `29:00`, `31:54` — Scaled from 100 → 1,000 → everything; closed 385 of the oldest 1,000.*

```text
Individually review every open issue and pull request. Give each one an independent, thorough investigation against the current codebase and Git history. Identify anything already fixed, obsolete, redundant or no longer worthwhile. Parallelize heavily using subagents. Return a categorized list of closure recommendations with evidence.
```

> **Also works for:** Linear, Jira, Obsidian, and personal to-do lists.

### 20. Catch up and finish abandoned work
*Timestamps: `9:53`, `13:44`, `14:05`*

```text
Catch up on this thread and investigate the current state of the work against the latest codebase. Determine whether it is still useful. Have independent reviewers verify your findings. Continue until the PR is confirmed worthwhile and low-risk to merge, or you've established that the work is no longer necessary.
```

---

## Experimental

### 19. Port the entire project to Rust
*Timestamp: `33:22` — Experimental.*

```text
Port this entire project to Rust so I can evaluate the potential benefits. Start by porting the unit tests so we can validate behavioral compatibility once the implementation is complete. Benchmark the result against the original.
```
