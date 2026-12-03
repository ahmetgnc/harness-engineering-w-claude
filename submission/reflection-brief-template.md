# Reflection Brief: Harness Engineering Capstone

**Name:** Ahmet Genç
**Date:** 2026-12-02

All paths below are relative to this zip. Evidence lives in `system1/` to `system4/`.

**Environment**

- Model(s): `claude-haiku-4-5-20251001` for Systems 1 and 2 (live API through the Vocareum proxy). System 4 ran offline with `--recorded-response`, so no model was called there. System 3's validator needs no model.
- OS / Python: macOS (Darwin 25.6), Python 3.12.1, one `.venv` per system.
- Approx. API spend: about $0.30. System 1 reported $0.1381 in `summary.md`. System 2 is my own estimate from its token usage (two compression calls at roughly 24k input tokens total, then 8 eval calls at roughly 16.7k input tokens each). Systems 3 and 4 cost nothing.

---

## Part 1: Per-system

### System 1: Agentic loop

1. **Loop control.**
   → In `system1/run_20261202_154510/traces/claim_03_water_damage.jsonl` the sequence is `tool_use → tool_use → tool_use → tool_use → tool_use → tool_use → tool_use → end_turn`: eight turns, with two `request_clarification` calls along the way. The decision is made in `claims_intake/loop.py`, function `run()`, inside a `while True:`. After every response it checks `response.stop_reason`. On `"end_turn"` it appends the assistant message and returns a `FinalState`. On `"tool_use"` it runs every tool block, appends the `tool_result`s and `continue`s. Anything else raises `UnexpectedStopReason`. Nothing else decides when the loop ends: there is no parsing of the model's text and no counter. `budget.check()` at the top of each turn is only a safety net.

2. **Anti-pattern.**
   → `test_antipatterns.py::test_no_integer_literal_iteration_cap_in_loop` fails the build if `loop.py` contains something like `for _ in range(5)` or `while turn < 5`. If my loop had a cap of 5, claim_03 would have been cut off at turn 5 of 8. That is right after the clarification questions and before `classify_claim` and `route_to_adjuster`, so the claim would never reach the `property_damage` queue, where it actually landed with `severity=high, confidence=0.95`. Claims 04 and 08 finished in exactly 5 turns, so a cap of 5 would have been just enough for them. That is the problem with a hard cap: it happens to work on most claims and silently breaks the long ones. Instead, the real limit is a `Budget` (500,000 input tokens, 180 s wall clock by default in `run.py`). It raises `BudgetExceeded` instead of quietly truncating.

3. **Tool design.**
   → `route_to_adjuster` and `escalate_to_human` take the same claim and are both marked `TERMINAL TOOL`. Their descriptions separate them with one number: route when confidence is "at least 0.6 and severity has been assessed", escalate when it is "below 0.6 even after clarification". `classify_claim` and `request_clarification` also overlap, since both deal with claim types. But `request_clarification` requires an `ambiguity_between` list with `minItems: 2`, so the model can only ask when it can name the two types it is torn between. In claim_03 it asked "Do you know what caused the basement to flood — for example, a burst pipe … or heavy rain/groundwater seeping in", which is exactly that situation. On errors, `tools.py::_err()` returns JSON with `is_error`, `error_category` (`transient`/`permanent`) and `is_retryable`, instead of a bare string like "error". That tells the model whether retrying makes sense. For example, a second terminal call after `session.terminal_called` comes back as a permanent, non-retryable error, so the model stops instead of trying again. To be honest, my traces only log the tool calls and not their results, so I can't point to a structured error that fired during this run.

4. **Your numbers.**
   → claim_03_water_damage took 8 turns, 2 clarifications, 29,966 input / 1,367 output tokens and $0.0368 (from `system1/run_20261202_154510/summary.md`). It was the most expensive claim because every turn re-sends the whole growing message history. The exercise README expects "7 routed, 1 escalated" and "≈ $0.05" in total. My run came out **4 routed / 4 escalated at $0.1381**. The total is higher because my token counts were larger than the README's sample run, even though the price per token is the normal Haiku 4.5 rate (claim_01: 6,381 in × $1/M + 480 out × $5/M = $0.0088). The routing difference is more interesting. claim_01, claim_02 and claim_07 each ended with `tool_use → end_turn` after only 2 turns, without calling any terminal tool. Every one of the four escalations in `escalations.jsonl` has the reason "model ended its turn without a terminal action (deterministic backstop)". So none of them came from the model calling `escalate_to_human` itself, not even claim_06, the one that was supposed to escalate. Haiku collected facts and then stopped with a text reply, and the harness, not the model, closed the claim.

### System 2: Context strategy

5. **The reduction.**
   → From `system2/run_20261202-154642/budget.json`: `baseline_tokens: 38708`, `assembled_tokens: 16830`, `reduction_pct: 56.52`. These are counted with the `messages.count_tokens` endpoint, not estimated. The active payment-method section dominates at 15,789 tokens, which is 93.8% of the assembled context. We keep it word-for-word because the issue is still open: the next user message will refer to it, and the exact details (card last-4 `7782`, failure code `AVS_MISMATCH`) matter. A summary could paraphrase them or drop one, and the agent would then give a confidently wrong answer about a card the customer is still trying to add.

6. **Summarize vs preserve.**
   → The rule in `retail_context/compressor.py` is simple: resolved issues get summarized, the active issue stays byte-exact. In my run the refund thread went from 12,334 input tokens to a 379-token section, and the subscription thread from 11,475 to 476. Both fit under the ≤500 limit per section set in `assemble.py`. The active section stays at 15,789. Facts that must survive word-for-word are pulled into a separate 204-token Case Facts block at the top (`refund_amount_usd: $22.14`, `payment_update_status: in_progress`, and so on). That way, even the resolved issues keep their key values exact while their story gets compressed. The layout uses position too: facts at the top, the live issue at the bottom next to the new message, and the summaries in the middle, where the model pays the least attention.

7. **Facts block.**
   → `eval.jsonl` passed 6/6. In `eval_control.jsonl` (same context, Case Facts removed), Q1 still passed but **Q6 regressed**. Asked for "the exact status token" of the payment update, the control answered "unknown — The context provided does not include an exact status token or structured case record", even though the full run returned `in_progress`. Q1 survived because $22.14 also appears in the refund summary. `in_progress` is an enum value that only exists in the structured facts. In the raw conversation people describe the status in plain words, never with the token itself. So the facts block isn't just repeating the summaries: it is the only place where machine-readable values like status codes survive.

### System 3: Claude Code config

8. **Path-scoped rules.**
   → From `system3/.claude/rules/tests.md`:
   ```yaml
   ---
   description: Conventions for test files (co-located *.test.ts and *.test.tsx)
   paths:
     - "**/*.test.tsx"
     - "**/*.test.ts"
   ---
   ```
   Test files are co-located, so they sit inside `src/components/`, `src/api/`, `src/db/` and anywhere else. A directory-level CLAUDE.md applies to one subtree, so I would have to copy the same test conventions into every folder and keep the copies in sync. One glob catches every test file wherever it lives, and it only loads when Claude is actually editing a matching file, so it doesn't add tokens to unrelated work. The root `CLAUDE.md` says the same thing: "We prefer `.claude/rules/` with glob `paths:` instead, so cross-cutting conventions (e.g. test files everywhere) work cleanly."

9. **Forked skill.**
   → From `system3/.claude/skills/deploy-check/SKILL.md`:
   ```yaml
   context: fork
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash(git status:*)
     - Bash(git diff:*)
     - Bash(git log:*)
     - Bash(git rev-parse:*)
     - Bash(git ls-files:*)
   ```
   Forking means the deploy check runs in its own sub-agent context. All the files it greps and the diffs it reads stay there, and the main session only gets back one pass/fail summary. Read-only means a pre-deploy check physically cannot `git push`, edit a file or run a migration. The allowlist enforces that, not a sentence in the prompt saying "please don't". Without the fork, a large repo scan would fill the developer's main context with logs they will never read again. Without the allowlist, a check that was only supposed to look could end up changing things right before a deploy.

10. **Scope.**
    → `system3/validator.log` prints `OK` with exit 0. That means the hierarchy, the three path-scoped rules, `/review` and `/deploy-check` all passed. Project-level example: `.claude/commands/review.md`, the team's `/review` checklist. It lives in git, so every teammate gets the same command. User-level example: the scope table in this config's `CLAUDE.md` describes a personal `/morning` summary command under `~/.claude/commands/`. It lives on one person's laptop and should never be committed. My rule of thumb: if the rest of the team should be held to it, it goes in the repo. If only I care about it, it goes in `~/.claude/`.

### System 4: Orchestration

11. **Push work down.**
    → `system4/shift_run.log` shows `shift C: 17 new defects` from a warm tier of 40 rows (`hot_state_size_and_counts.txt`). The query is `WarmStore.defects_since()` in `shift_monitor/warm.py`: `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`. My `EXPLAIN` in `system4/fork_demo.log` confirms it uses `SEARCH defects USING INDEX idx_defects_ts (ts>?)` instead of scanning the whole table. The model only gets the 17 rows that are new since `2026-04-01T00:00:00Z`, never all 40. With 40 rows that difference is small. But this job runs every shift, forever, so the warm table grows without limit, while the slice for one shift stays about the same size. The filtering happens in SQLite, so the history can grow as much as it wants without the prompt growing with it.

12. **Crash recovery.**
    → `recovery.py` sets `STALE_RESUME_THRESHOLD_MINUTES = 30`. `decide()` returns `"fresh"` if the manifest is empty or already complete. It returns `"resume"` only if the last step is no older than 30 minutes. Anything older gets `"fresh"`, with the findings already saved in the manifest added to the new prompt as a summary. The docstring explains the number: 30 minutes is about 1/16 of an 8-hour shift, so a quick resume is still working on the same shift's data. A stale partial run is risky to resume because new defects may have arrived in the meantime. The half-finished reasoning would continue as if nothing changed, while a fresh start reads current data and only takes over the conclusions. My run didn't crash, so the shift completed and `shift_scratchpad.jsonl` has one entry (`"hypothesis_id":"shift-C"`). The resume path is covered by `test_recovery_decide_truth_table` and `test_threshold_constant_is_30_minutes`, both passing in `system4/pytest.log`.

    **Fork isolation.** Forking is how the system looks into competing explanations without contaminating the main state. `fork.py::fork_for_hypothesis(base_hot_state_path, hypothesis_id, forks_root)` creates its own directory per hypothesis (`forks_root/<hypothesis_id>/`) and uses `shutil.copyfile` to copy the base `hot_state.json` into it. From that point the fork works only on its copy and writes its findings to its own `scratchpad.jsonl` inside that directory. It never gets a path to the main `data/hot_state.json` or `data/shift_scratchpad.jsonl`, so nothing it writes can reach them. Both forks start from the same baseline, but their state is not shared. Findings only reach the main stream through an explicit `merge_findings()` call, which appends fork entries to the main scratchpad and doesn't rewrite what is already there. `test_fork_for_hypothesis_copies_state_without_mutating_base` (PASSED, `system4/pytest.log` line 43) checks that the fork's copy is byte-identical to the base and that the base bytes are unchanged afterwards. `test_two_forks_produce_independent_scratchpads` (line 44) checks that H1's conclusions never appear in H2's scratchpad or the other way round. I also ran this path myself on my shift C state (`system4/fork_demo.log`). I forked two competing hypotheses about the capacitor-bank-C-7 cluster: `H1-lot-2026-0430-B` (supplier lot defect) and `H2-night-shift-process` (night-shift handling). Each wrote one entry to its own `system4/forks/<id>/scratchpad.jsonl`. Afterwards the main `hot_state.json` still had sha `110086f286fa379d` and the main scratchpad still had sha `4ca098c2c1a3577c` with 1 line, exactly as before (`main state untouched by forks: True`).

13. **Small state.**
    → My `data/hot_state.json` is **965 bytes** (`wc -c` in `system4/hot_state_size_and_counts.txt`), against the `HOT_STATE_BYTE_BUDGET = 5_120` in `state.py`, which raises an error if exceeded. It holds 17 recent defect IDs, a one-line shift summary, three active alerts and three threshold statuses (`defect_rate_per_shift: ALARM`, `critical_count_24h: OK`, `lot_defect_concentration: ALARM`). This file is loaded into every shift's fresh session, three times a day with no end date. If it grew even a little each shift, it would become the biggest part of the prompt within a few months and push out the data that actually matters. A hard byte budget forces the system to move old information down to warm and cold storage instead of letting it pile up.

---

## Part 2: Synthesis

14. **Three layers.**
    → Model: `claims_intake/client.py` sets `DEFAULT_MODEL = "claude-haiku-4-5-20251001"`, and `system1/run_20261202_154510/summary.md` records it. This is the part that does the reasoning, like picking `property_damage` with 0.95 confidence for claim_03, and it is also the part that sometimes doesn't follow instructions (claims 01, 02 and 07).
    → Harness: `claims_intake/loop.py::run()` together with the backstop in `run.py::_escalate_without_terminal()`. This is the code around the model: the `stop_reason` loop, the tool runner, the budget and the safety net that closed 4 of my 8 claims. System 3's `.claude/` folder is the same layer for Claude Code.
    → Orchestration: `shift_monitor/pipeline.py::run_shift()` plus `recovery.py` and `fork.py`. It starts one fresh session per shift, selects 17 of 40 rows for it, writes 965 bytes of hot state when it finishes, and decides between resume and fresh start after a crash. None of that happens inside a single conversation. It is about how many separate model calls work together over time.

15. **Deterministic vs prompt.**
    → Enforced in code: the end-of-run backstop in System 1's `run.py`. Every claim gets closed, because if `session.terminal_called` is false after `end_turn`, the code escalates the claim itself. In my run that happened four times, all four lines of `escalations.jsonl`. Guided by prompt: the `route_to_adjuster` / `escalate_to_human` descriptions in `tools.py` tell the model to call exactly one terminal tool and then stop. Haiku ignored that in 3 of 8 claims. I would use code when breaking the rule is unsafe or can't be undone: a claim that falls through the cracks, a deploy check that writes to the repo (System 3's allowlist), hot state growing past 5,120 bytes. I would use the prompt for judgment calls a rule can't express well, like when a basement flood is ambiguous enough to ask a question. My run is a good example: the prompt handled the judgment for the four routed claims, and the code caught the cases where it didn't.

16. **Context, two faces.**
    → In System 2 the problem is one long conversation that keeps growing. The fix is to rewrite it in place: 38,708 tokens become 16,830 by summarizing the resolved issues (12,334 → 379, 11,475 → 476), keeping the active issue verbatim and adding a 204-token facts block. In System 4 the problem is the opposite. No single session is long, but the job never stops, so the risk is history building up across sessions. Here the fix is to not bring old history along in the first place: each shift starts fresh with a 965-byte hot state and a SQL-filtered slice of 17 out of 40 defects. The idea is the same in both: keep at full detail only what the next decision needs, and keep everything else in a compressed or retrievable form. The mechanism is different: System 2 uses an LLM to summarize and places sections where the model pays the most attention, while System 4 uses storage tiers and an indexed query, so the model never sees what it doesn't need.

17. **Reliability you can't see in one run.**
    → `test_us03_crash_recovery.py::test_recovery_decide_truth_table` checks the resume-vs-fresh decision on both sides of the 30-minute line, for empty, complete and partial manifests. My shift run (`system4/shift_run.log`) went straight through, so the recovery code never ran at all, and it doesn't matter how many clean runs I look at. The same goes for System 1's `test_antipatterns.py`: it checks the source code of `loop.py`, so a hidden `range(10)` cap that never triggers on short claims would still fail the build. Before shipping, these are exactly the paths that matter, because they only run at 3 a.m. after something has already gone wrong. If you never tested them, the first time you see them run is during an incident.

18. **Blast radius.**
    → System 1. Its tools only write locally: routed claims go to `queues/*.jsonl` and escalations to `escalations.jsonl`. It has no tool that pays out, rejects a claim or contacts the claimant. The worst realistic mistake is a misroute, for example a liability claim landing in `queues/auto.jsonl`, where a human adjuster would catch it. The quieter failure is the one I actually saw: a claim the model never closes. It is contained in three layers. The backstop escalates it, the `terminal_called` check refuses a second terminal call, and the `Budget` (500k input tokens / 180 s) raises an error instead of letting a runaway loop keep spending. An unexpected `stop_reason` raises `UnexpectedStopReason`, which stops processing that claim right away. So the kill switches are in code (`loop.py`, `budget.py`, `run.py`), not in the prompt.

---

## Part 3: Honest assessment

19. **What broke.**
    → No crashes, but the first thing that went wrong was routing. 3 of 8 claims that should have been routed (01, 02, 07) were escalated by the backstop after 2 turns (`system1/stop_reason_sequences.txt`: `tool_use -> end_turn`), compared with the README's 7/1 split. I checked the trace for claim_01: in turn 1 it called `lookup_policy` and five `record_claim_fact`s, then in turn 2 it replied with text and `end_turn`, no `classify_claim`. I didn't patch it, since the capstone runs the reference solution as it is. And the outcome is valid either way, because every claim still ended in a decision. On the setup side, I also had to set `ANTHROPIC_BASE_URL=https://claude.vocareum.com` next to the `voc-` key, otherwise the course notes say you get a 401. I kept both in a `.env` file outside the submission and gave each system its own venv, because System 1 pins `anthropic==0.39.0` and System 2 pins `0.69.0`. All four suites then passed on the first try: 30, 30, 35, 33. System 2 showed 28 passed, 2 skipped before its first run, as expected.

20. **What you'd change.**
    → I would make System 1's terminal step harder to skip, instead of relying on the backstop as often as my run did. 4 out of 8 escalations coming from a safety net means the safety net is doing the model's job. A small change would be to force `tool_choice` for the final turn once `classify_claim` and `assess_severity` have both been recorded. Another would be to re-prompt the model once ("you haven't routed or escalated yet") before escalating. Either way, claims 01, 02 and 07, which had clear facts recorded in turn 1, would most likely have reached a queue instead of a human. I would also add `tool_result` payloads to the traces. Right now I can't tell from my own artifacts what `lookup_policy` returned before the model stopped, which made question 19 harder to diagnose than it should have been.
