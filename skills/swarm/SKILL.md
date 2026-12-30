---
name: swarm
description: "Run a multi-stage agent swarm: optional pre-scout, parallel cheap workers, one strong synthesis pass, and optional post-review spikes."
---

# Swarm

Spend cheap parallel compute for breadth across **disjoint** angles, then one strong lossless pass for truth. Run each worker as its own agent, using the execution mode below, so intermediate worker dumps stay on disk instead of bloating the main session.

## Execution mode

Before anything else, check which environment you are running in. Use the first match for every worker, including the strong pass:

- **T3 Code:** the `delegate_task` and `orchestrator_capabilities` tools are callable. They may carry a prefix (`mcp__t3-code__delegate_task`) or load late, so search by name before deciding they are absent. Call `orchestrator_capabilities` once, then start one async `delegate_task` per worker. Always set the model and effort in `target`; otherwise the worker inherits yours. Keep the default `isolation: "shared"`, except `"worktree"` for Stage 3 spikes that edit code.
- **Orca:** `ORCA_TERMINAL_HANDLE` or `ORCA_STRUCTURED_SESSION` is non-empty; an installed `orca` binary proves nothing. Load the `orchestration` skill, or run `"${ORCA_CLI_COMMAND:-orca}" skills get orchestration`, and follow it to start Orca workers with `orca orchestration worker-start` (same executable for every `orca` command), about 4 at a time. Always pass `--agent`, `--model` (an id from `orca agent models`), and `--effort`; this skill needs them even where the guide calls them optional. Use `--worktree current`, except `new-child` for Stage 3 spikes that edit code.
- **Neither:** use your harness's own subagent tool, or work through the lenses one after another yourself if there is none.

Workers do not see this conversation. Give each one a self-contained task: the goal, its lens, a unique absolute report path, and instructions to edit nothing else (unless it is a spike), start no agents of its own, and reply with only the path and headline. New worktrees lack your uncommitted changes, and Orca's start from the default branch unless you pass `--base-branch`.

In T3 Code and Orca, end your turn once the current workers are launched; do not poll them. You are woken as workers finish, often one at a time, so start the next stage only when all of them have finished or failed.

### Default agents

| Role | Agent | Effort |
| --- | --- | --- |
| Workers (scouts, Stage 1, Stage 3) | Latest Claude Opus and latest Gemini Neon (Antigravity), split evenly | medium |
| Judge (the Stage 2 strong pass) | One from the same list, first available in that order | high |

"Latest" is the newest version in your environment's model list; look it up instead of guessing an id. If only one of the two is available, use it for every role. If neither is, use the closest models you have. Either way, tell the user which models ran.

**The prompt can override any of this.** If it names models, effort levels, or judges, follow it, and keep these defaults for whatever it leaves out.

### Parallelism

Light work (reading, searching, reasoning) runs in parallel. CPU- or memory-heavy work starts in series, even where a stage below says parallel: creating worktrees, installing dependencies, seeding data, builds, full test suites, benchmarks.

- **Start with one:** Launch one heavy worker, and the next only when its heavy step is done. If you can't tell, wait for the worker to finish. Tell light workers not to run heavy commands.
- **Scale up on evidence:** If CPU and memory stayed stable through a heavy step, allow one more heavy worker at a time, rechecking after each increase.
- **Keep monitoring:** While heavy work runs, track load average against core count, free memory, and swap. Check before every launch and every time you are woken, and keep a background watch running in between if your harness can wake you from one. This watches the machine, not the workers, so it is not polling.
- **Slow down when overloaded:** If load stays above the core count, free memory runs low, or swap keeps growing, launch nothing new, light workers included, until it recovers. Then go back to one heavy worker at a time.

## Pipeline (Stage 0 and Stage 3 are optional; **never skip Stage 2**)

1. **Stage 0 — Optional pre-scout (walking in cold):** When you don't yet know what the real tracks are, run 3–5 quick read-only scouts on the default worker agents to map the terrain, then use their reports to produce the concrete, structured list of disjoint tracks for Stage 1.
2. **Stage 1 — Parallel deep swarm (`0`–`30` workers):** Scale worker count to real unknowns (skip the swarm when a few files or one query settle it). Launch parallel read-only workers on the default worker agents across non-overlapping lenses: prior art & postmortems, primary source & specs, correctness & edge cases, simplify / delete half, API & boundaries, adversarial / negative search, live data & economics, physical floor, hot-path perf & UX torture, or 1–2 wildcards. Write every raw report to disk (`artifacts/.../worker-<name>.md`).
3. **Stage 2 — One lossless strong pass:** Feed all raw worker reports straight into **one strong model** (the judge) without summarizing or pre-filtering them: give it every report path and have it read each file in full. Have it spot-check high-impact fast-worker claims against real files/numbers and emit the synthesis (plus, when relevant, a structured list of open hypotheses or spikes to test).
4. **Stage 3 — Optional post-review verification / prototype / profile swarm:** When Stage 2 surfaces load-bearing guesses, risky fixes, or performance claims, fan out another parallel swarm to run cheap spikes, prototypes, benchmarks, or profiles against the real system. If measurements contradict the synthesis, feed the results back to the strong model once to revise. Stop as soon as nothing real turns up.

## Rules

- **Keep worker outputs compact:** Concrete numbers, `file:line` or URLs, and contradictions up front; leave raw dumps on disk.
- **Respect the environment's limits:** Launch in batches where it limits concurrent workers. One failure never drops the batch: continue with the rest and tell the strong pass which workers failed or left no report.
- **Never pre-filter for the strong pass:** Pass the complete worker outputs so the synthesis catches contradictions.
- **Never report unverified fast-worker claims:** Even for a 1-worker lookup or scorecard, never echo a fast worker's numbers, quotes, or comparisons straight to the user without gating them through the strong pass or verifying the raw source files yourself.
