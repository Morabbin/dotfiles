# The plan doc

The plan doc is a readable document the owner signs off (in a Claude project, a Claude Doc). The graph is derived from it.

## Sections

1. **Summary.** The goal in two or three sentences, and what "done" means for the whole project.
2. **Asks.** Every owner ask, quoted with its source, and the tasks that deliver it (from the asks ledger, `asks-ledger.md`).
3. **Narrowings for your decision.** Each ask the tasks deliver less of: what is left out, why, and a recommendation. Empty is a valid answer; a missing section is not. Sign-off does not approve a narrowing that is not listed here.
4. **Scope.** In scope, non-goals, and a "dropped, parked or reframed" list for anything the owner cut, with the reason and the owner's decision. Threads read this to avoid reviving cut work.
5. **Current state.** What exists, with numbers you can check later (tests, theorems, modules).
6. **Proposed architecture.** The layers or components, enough for task prompts to point at a section instead of repeating it.
7. **Milestones.** M0 to Mn, each with a one-line outcome. M0 is always foundation: toolchain, the single check command, README, cleanup.
8. **Tasks.** A table per milestone (below).
9. **Review gates.** Which gate sits after which milestone, what it waits for, what it blocks, and its carve-outs.
10. **Open questions for the owner.** Numbered, each with a recommendation. Resolve them before sign-off and record the answers here.
11. **Standing rules.** The rules every prompt repeats.

## Task row

| Field | Notes |
|---|---|
| id | `T<milestone>.<n>`; follow-ups get the next free number in the same milestone |
| outcome | one line, phrased as the result ("Verified JSON parser replacing the trusted one") |
| asks | the owner asks (`A<n>`) this task serves |
| deps | ids that must be **merged** first |
| gate | true if the task's outward step is irreversible and needs the owner |
| status | todo, running, review, done, deferred |

Keep tasks to one PR each. If a task needs two PRs, it is two tasks.

## Model

Every task runs on Fusion; tasks and gates name no model. Fusion orchestrates several models per turn and escalates hard steps itself, so the planner doesn't pick a model per task. Where the runtime doesn't offer Fusion, every task runs on its default model; record that in the plan. Gate reviewers, skeptics and advisors are picked at gate time from non-author models and never run on Fusion (`review-gate.md`, "Author exclusion").

## Graph data

Each task becomes one entry in `tasks.json` (see `assets/tasks.example.json`). Gates are tasks too, with `"kind": "gate"` and deps on the milestone's tasks minus carve-outs; the tasks they block list the gate as a dep. `scripts/graph.mjs` checks the data and prints waves, the critical path and what is startable.
