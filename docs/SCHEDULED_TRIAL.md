# SAS paired 24-hour research trial

**Instructions only; no tasks have been created or enabled by committing this document.** If the old AgenticScaling mathematician-only :10 trial exists, the Scientist must pause/disable that trial before installing this paired protocol. Do not modify another repository's tasks (including TorchOED).

## Timing and guard

Choose the same future full-hour local timestamp H (time zone Europe/Zurich) in both windows. Architect at H+10 min, Mathematician at H+20 min, repeated hourly for 24 occurrences per role. Last pair: H+23h+10/20 min. Stop at H+24h; no extra invocation or make-up runs. Use common H and an unambiguous timezone-aware hourly cycle key (e.g. UTC ISO hour). During a DST transition use 24 elapsed hours, not a count of wall-clock labels. If the scheduler does not enforce a count/end time, commands must no-op after cutoff; the Scientist should disable the tasks. Each role starts at most one invocation per scheduled occurrence and never overlaps a prior invocation. Scheduling is not a guarantee of actual progress.

## Coordination protocol

Issue #2 is the live record. Architect reviews prior completed handoff, verifies/integrates as appropriate, and dispatches only one bounded question. For a given cycle, Architect posts an Issue comment headed `ARCHITECT START | cycle=<UTC hourly key>`, with task scope, acceptance checks and dependencies, then records that Issue and exact START link in #2 (ACTIVE). No work is started by a roadmap or by a stale START.

Mathematician at :20 reads current #2 + START: if Architect did not complete a dispatch for this cycle, or the prior Math run remains in progress, or the current cycle was already answered, report IDLE/BLOCKED; do not start old work or retry repeatedly. Otherwise acknowledge working in #2 using one comment headed `SAS MATH CLAIM | cycle=<key> | issue=#N` before solving (this is the only permitted #2 coordination comment; no live-state editing), then post one result comment on the dispatched Issue headed `SAS MATHEMATICIAN: | cycle=<key>`. The next Architect checks for a matching result before any redispatch. If an invocation seems stuck, no duplicate dispatch: record BLOCKED and require Scientist resolution. State updates are not needed when no meaningful work exists. The Architect is the sole editor of #2's active task body. The Scientist may stop either task at any time.

## Architect scheduled-task command (paste into Architect window)
```text
Create a bounded scheduled task for the SAS Architect of
https://github.com/JohnnyZPiggy/AgenticScaling.

Schedule: Europe/Zurich, at minute :10 every hour, exactly 24
occurrences. TRIAL_START_HOUR H = [replace with the agreed
future full-hour local date/time shared with the Mathematician].
First run H+10m; last H+23h+10m; stop at H+24h.
If the chosen H is missing or already passed, ask for a common
future H. Do not create an indefinite task. If expiry is not
supported, strictly no-op after cutoff and tell the Scientist
to disable the completed task.

EACH RUN:
1. Check current time, trial bound and no previous overlapping
   invocation; connect to AgenticScaling. Read AGENTS.md,
   docs/RESEARCH_PLAN.md, docs/ROLE_ARCHITECT.md,
   docs/SCHEDULED_TRIAL.md, #2 and relevant issue/handoff only;
   use the project's pinned references.
2. Independently verify the previous mathematical handoff.
   First cycle: review the existing P0 handoff in #3.
   Post ARCHITECT VERIFICATION: PASS/FAIL/PARTIAL/NOT RUN
   with exact checked claims, reasons, source/issue links.
   Integrate verified material in small PRs where warranted.
3. Dispatch at most one ACTIVE bounded P0–P3 question only
   when prior work is complete; repairs take priority over
   unrelated work. Post ARCHITECT START | cycle=<UTC hour>
   on the task and record the current START link, phase,
   task, acceptance criteria and state in #2. If still
   working, blocked or no meaningful dispatch, record reason.
4. Report actual outcome and next step. Do not add roles,
   activate other tasks, spend, expand scope or self-extend.
```

## Mathematician scheduled-task command (paste into Mathematician window)
```text
Create a bounded scheduled task for the SAS Mathematician of
https://github.com/JohnnyZPiggy/AgenticScaling.

Schedule: Europe/Zurich, at minute :20 every hour, exactly 24
occurrences. TRIAL_START_HOUR H = [same agreed future full-hour
local date/time as Architect]. First run H+20m; last H+23h+20m;
stop at H+24h. If H is missing or passed, ask for common H.
No indefinite task: if expiry is unsupported, no-op after
cutoff and tell the Scientist to disable the completed task.

EACH RUN:
1. Check trial bound and no overlapping invocation; connect
   to AgenticScaling. Read AGENTS.md, docs/RESEARCH_PLAN.md,
   docs/ROLE_MATHEMATICIAN.md, docs/SCHEDULED_TRIAL.md and #2.
2. Locate the single current-hour ARCHITECT START on the
   ACTIVE Issue. If missing, stale, already answered, previous
   work is in progress, or blocked, report IDLE/BLOCKED; do not
   self-dispatch. Otherwise read assigned Issue, latest
   comments, necessary literature and exact pinned references.
   Post one SAS MATH CLAIM | cycle=<UTC hour> | issue=#N
   coordination comment on #2 before work, per protocol.
3. Perform one focused mathematical cycle: source verification,
   definitions, derivation, proof/counterexample and limitations.
   Mark CLASSICAL/PROVED/CONJECTURED/DISPROVED/UNVERIFIED/OPEN.
   Distinguish abstract from actual full text and give exact
   proof or source references when verified.
4. Post one result on the assigned Issue starting
   SAS MATHEMATICIAN: | cycle=<UTC hour>, with assumptions,
   result, proof or evidence, sources, REMAINING if needed,
   and recommended NEXT QUESTION. Do not review, approve,
   START, merge, edit files/issue bodies, or self-extend.
```

## End of trial

Scientist assesses verified results, meaningful counterexamples, remaining uncertainties, and research continuity. Number of comments/PRs is not a success metric. No automatic extension, no declared theorem without review. An incomplete/blocked cycle is a valid outcome.
