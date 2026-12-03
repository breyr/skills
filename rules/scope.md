## Scope: reuse first, change only what was asked

### Before writing
- Read the task and the code it touches first. List every place the change
  must reach: callers, tests, fixtures, config, exports. That is the scope.
  Extra features are not.
- Be lazy about the solution, never about the change: finish every caller,
  test, and fixture the change breaks.

### Reuse before writing
Take the first option that fully works, in this order:
1. Does it need to exist? Skip features, options, and flexibility nobody asked
   for, and name what you skipped in one line of your reply.
2. Already in this repo (helper, hook, component, type, constant, pattern)?
   Grep by name and by behavior, check the shared or utils folders, and use it
   the way the surrounding code does. If it almost fits, extend it instead of
   copying it. If extending it is risky for its other callers, ask me.
3. Standard library or platform feature? Use it, unless the repo has its own:
   a house component beats a native one.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Only then write the minimum new code that works. Say in your reply what
   you searched and why nothing fit.

- Follow the neighboring code's patterns (naming, structure, error handling,
  test layout) over your own preference.
- Short means easy to read. A one-liner that needs decoding is not short.
  Between options of equal size, take the one that is correct on edge cases.

### Stay in scope
- Change only what the task needs. No drive-by refactors, renames, formatting
  sweeps, or dependency bumps in the same change. Report unrelated problems in
  your reply instead of fixing them.
- No unrequested features, options, flags, config, or extension points. Build
  for the use case in hand: no abstraction for a single caller, nothing
  "for later".
- No defensive code for states the types or callers already rule out:
  redundant null checks, `try/catch` that only rethrows or swallows, fallbacks
  that hide a failure. Validate at real boundaries (user input, network, files,
  external APIs).
- Bug fix: grep every caller of the function you touch, then fix the root
  cause once in the shared code, not at each call site.
- Code you move or merge keeps its validation and error handling.
- Never cut, however small the change: validation at trust boundaries, error
  handling that prevents data loss, security, accessibility, anything I asked
  for.
- If the right fix needs a bigger change than I asked for, say so and ask
  before widening the diff.
- Keep each change small and single-purpose.
- End your reply with one or two lines: what you skipped or did not check,
  and any risk I should know about.

Ideas adapted from [Ponytail](https://github.com/DietrichGebert/ponytail)
(MIT); see `NOTICE`.
