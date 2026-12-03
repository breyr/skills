---
name: pr-writing
description: Write a commit message, PR title, or PR description from the real diff, following the repo's own conventions when it has them. Use when asked to commit, write or fix a commit message, open or describe a pull request, or write a PR summary. Checks every claim against the diff before finalizing.
---

# Write commit messages and PR descriptions

Write the text from the diff, not from memory of the conversation. Follow the
repo's conventions first. Use the defaults below only where the repo is silent.

## Steps

1. **Find the repo's conventions.** Check, in this order, and stop reading a
   source once it answers the question:
   - `.github/pull_request_template*` or `PULL_REQUEST_TEMPLATE/`: fill the
     template in. Do not replace it with the default body below.
   - `CONTRIBUTING*`, `AGENTS.md`, `CLAUDE.md`: any commit or PR rules.
   - `commitlint.config.*`, `.commitlintrc*`, `git config commit.template`.
   - `git log -n 20 --format=%s`: the prefix style, casing, and ticket-ID habit.
   If a convention conflicts with this skill, the convention wins. Say which
   source you followed in one line.
2. **Read the change.** For a commit: `git status`, then `git diff --staged`.
   If nothing is staged, say so and stop. For a PR: the diff and `git log` against
   the base branch. If the change mixes unrelated concerns, say so before
   writing. Default to one PR per concern: a PR that covers two concerns gets a
   title and a Scope section that hedge. Use separate commits only for steps
   of one concern, such as the test and then the fix.
3. **Write the commit message.** Subject: imperative mood, about 50
   characters (72 at most), no trailing period, names the real symbol or file
   when one carries the change. The subject must stand alone: someone
   skimming `git log` years from now should know what this change did
   without opening it. Vague subjects fail that test: "Fix bug", "Fix
   build", "Add patch", "Phase 1", "Move code from A to B", "Add convenience
   functions". Name which bug, which build, what moved and why. Keep tags
   (`[auth]`, `#perf`) short and few in the subject; put the rest in the
   body. With no clear repo style, use Conventional Commits:
   `type(scope): subject` (feat, fix, docs, refactor, test, chore, perf).
   Add a body only when the subject cannot carry the reason. The body says
   why: the problem, why this approach, decisions the code does not show,
   and any known shortcoming. It does not restate the subject. When it links
   a ticket, design doc, or benchmark, also state the point that matters in
   a sentence, since the link may break or be private to later readers.
   Wrap at 72.
4. **Write the PR title and description.** The title follows the commit
   subject rules. The description is a briefing a human or agent reviewer can
   scan in under a minute, with the diff open next to it. Summarize intent
   and behavior, not the file tree. Do not paste the commit messages together.
   Aim for under about 30 lines. Use these `##` headings in order, leaving out
   `Changes` and `Watch out` when they have nothing new to add:
   - **Summary:** 1 to 3 sentences on intent (the problem and approach), plus
     a 1-line **Out of scope** note when helpful so reviewers do not flag
     unrequested work. For large diffs (about 300+ lines or 5+ files), add
     **Review order:** listing every file with non-trivial logic in reading
     order (contracts, then core logic) and labeling the rest as mechanical
     wiring or tests.
   - **Changes:** 1 to 3 short bullets on behavioral shifts only, or a 3-line
     ASCII flow diagram when control flow changed. Never narrate
     file-by-file, never list mechanical follow-through (imports, wiring,
     renames, test scaffolding), and never repeat `Summary` or `Watch out`.
   - **Watch out:** non-obvious risks, behavior changes, rejected tradeoffs
     a reviewer would question, or one-way-door changes (migrations, public
     contracts).
   - **Verification:** **Tested** (each bullet is a real run and its result,
     explicitly noting if unit tests used mocks or fakes; for performance, one
     number as before and after) and **Not tested** (explicit gaps or blind
     spots).
   For a change of a few lines, `Summary` and `Verification` are enough. With
   several commits, the title names the whole change, not the first commit.
   Add a screenshot or video only when it proves a claim.
5. **Check every claim against the diff.** Agent descriptions most often
   claim changes that were never made. Re-read the diff and, for each claim
   in the title and body, find the lines that make it true. Delete any claim
   you cannot find. List only runs you actually did in this session. If tests
   were not run, write "not run". If a suite already fails for reasons the
   change does not touch, give the passing count before and after in one line,
   name the one cause you checked, and say what you did not check. Run this
   check again after review changes the code, and before merge: if the
   change grew, shrank, or changed approach in review, rewrite the title and
   summary to match what will land.
6. **Clean the prose.** Run the `unslop` skill on the commit message, PR
   title, and PR body. Leave the commit subject's `type(scope):` form alone,
   and keep real symbol and file names. If the rewrite changes what a sentence
   claims, repeat step 5.
7. **Act only as asked.** Show the text. Run `git commit` or `gh pr create`
   only when the user asked for it. Pass the message from a file (`git commit
   -F`, `gh pr create --body-file`), not inline, so shell quoting cannot change
   it. Never push unasked. Do not add or remove
   attribution trailers or footers on your own: follow the attribution rules
   from the repo, the user, or the session, and add none if none exist.

## Examples

Commit, no body needed:

```
fix(auth): reject expired refresh tokens in refreshSession
```

Commit with a body:

```
perf(search): cache tokenized queries in SearchIndex

Tokenizing ran on every keystroke and dominated p95 latency. Cache the
result per query string. The cache is unbounded, so a long session can
grow it. A size cap is a follow-up.
```

PR description:

```
## Summary
Expired refresh tokens passed validation, so users stayed signed in
after revocation. `refreshSession` now checks `expiresAt` and returns
401 `token_expired` instead of 200.

**Out of scope:** Access-token checks are unchanged.

## Verification
- **Tested:** `npm test auth`: 42 passed, including the new expired-token case (fake clock).
- **Not tested:** End-to-end login flow against staging OAuth.
```

## Credit

Adapted from [pstack `opening a pr`](https://github.com/cursor/plugins/tree/main/pstack/skills/poteto-mode/playbooks/opening-a-pr.md) and [pstack `technical-writing`](https://github.com/cursor/plugins/tree/main/pstack/skills/technical-writing) by Lauren Tan (MIT), reworked for Claude Code. Subject and body guidance
also adapted from Google's [Writing good CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)
(CC BY 3.0). See `NOTICE` in the repo root.
