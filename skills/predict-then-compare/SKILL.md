---
name: predict-then-compare
description: Before running a command, test, build, query, or code change whose result matters, write down a specific prediction of the result, then run it and compare. A mismatch means your model of the system is wrong; stop and explain it before going on. Use for "predict first", "what do you expect this to do", debugging, before and after a fix, or any run you would otherwise read and rationalize after the fact.
---

# Predict, then compare

Reading output after the fact makes every result look expected. Commit to a
prediction first, so the run can prove you wrong.

## Steps
1. **Pick the run.** The one command, test, request, or change whose result
   will decide what you do next. Skip trivial runs (`ls`, `git status`).
2. **Predict, in writing, before running.** Show the user a short block:
   - **Run:** the exact command or action.
   - **Expect:** concrete, checkable results: exit code, which tests pass and
     fail by name, the key lines or values printed, files changed, the HTTP
     status and response shape, the row count.
   - **Because:** the one or two facts about the code your prediction rests
     on, with `file:line`.
   - **Confidence:** high, medium, or low.
   "It should work" is not a prediction. If you cannot predict concretely,
   say what you do not know and read until you can, or mark it low.
3. **Run it unchanged.** Do not edit the command, the code, or the
   prediction between steps 2 and 3.
4. **Compare, item by item.** For each **Expect** line: **match**,
   **mismatch** (quote the actual result), or **not checked**. Then anything
   that happened that you did not predict at all.
5. **Act on the verdict.**
   - All match: say so in one line and continue.
   - Any mismatch or surprise: stop the task. Say which **Because** fact was
     wrong, find out why (read the code, add a log, run a smaller case), and
     fix your understanding before you fix the code. Then predict and run
     again.

## Before and after a change
For a fix or refactor, predict twice: once for the current code (the bug
reproduces, these tests fail) and once for the changed code (exactly which
results flip, and which must stay the same). A fix that passes without the
"before" run reproducing the bug is not proven. For changes against an
existing test suite, the impact analysis in the `unit-testing` skill is the
full version of this loop.

## Rules
- Never rewrite a prediction after seeing the result. A wrong prediction is
  the useful outcome, not a failure to hide.
- Never call a mismatch "flaky", "environmental", or "expected" without
  rerunning or showing evidence.
- Keep each prediction short: a few lines, not an essay.
- If the user asks to predict too, ask for their prediction before showing
  yours, then compare all three: theirs, yours, actual.
