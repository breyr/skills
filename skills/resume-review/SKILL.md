---
name: resume-review
description: Review, tighten, and score a resume against real job postings using a claim ledger, blind recruiter subagents, and unslop. Use when the user asks to review, revamp, tailor, or score their resume.
---

# Resume review

Ground every edit in verified deliverables and quantitative facts; run recruiter passes in fresh, zero-context subagents regardless of which model you use.

## Steps

1. **Intake.** Prompt the user for the following if not already provided:
   - **Resume:** a file path (`.tex`, `.pdf`, `.md`, or `.txt`), a URL, or pasted text.
   - **Target roles:** company names and target role types (search and fetch real, open job postings) OR direct links to job postings.
   - **Output format & length:** desired output format (e.g., updated `.tex`, `.md`, `.txt`, or inline diff) and any target length or page limit.
   Never invent posting requirements. If a posting URL cannot be fetched or confirmed open, say so and ask the user for the posting text or another link.

2. **Build the claim ledger.** Before any edit, list each resume claim alongside the confirmed fact from the resume or user answers that supports it. Maintain an explicit **off-limits list** of tools, metrics, or scope the user did not do. Keep interview-screen details (such as clearance willingness, relocation, or outcome numbers the user does not have) off the page unless the user explicitly asks to include them.

3. **Suggest pass (blind, no scoring).** Spawn one zero-context recruiter subagent per target role or posting in parallel. Give each subagent only the resume and its fetched posting (no prior conversation or earlier scores). Each subagent returns concrete edits (`current text -> replacement`) backed only by facts in the resume or claim ledger, plus separate questions for any missing facts. Instruct every subagent to:
   - Make job bullets **deliverable-oriented and quantitative**: focus on tangible things the candidate built, shipped, or owned, paired with real numbers, scale, latency, cost, or frequency—never vague responsibilities or buzzword fluff.
   - Never invent deliverables or metrics; if a bullet is vague or unquantified, ask the user for the concrete output or number in the questions list instead.
   - Do not score in these suggest subagents.

4. **Group, rank, and pick.** Filter out suggestions that violate the claim ledger or off-limits list, then present the remaining suggestions to the user:
   - Group by category: **Framing & Domain Context**, **Ownership & Clarity**, **Conciseness & Repetition**, **Polish**.
   - Rank by cross-role impact (how many target roles each edit helps).
   - Wait for the user to pick which suggestions to apply (and answer any optional fact questions) before editing files.

5. **Apply, unslop, and check layout.**
   - Apply only the approved edits.
   - Run the updated text through the `unslop` skill while preserving concrete deliverables and verified numbers (note that `humanizer` can be installed and used as an option if the user wants an extra tone pass).
   - Keep tense consistent: present tense for the current role, past tense for prior roles.
   - Deliver the updated resume in the user's desired output format and respect any length target set during intake. If the output is LaTeX (`.tex`) and a compiler is available, compile it and check for overfull lines.

6. **Blind rescore and explained table.** Spawn fresh, zero-context recruiter subagents (one per target role, that have not seen earlier versions or suggestions) to score both the original (**Before**) and updated (**Now**) resumes from 1 to 10 on this rubric:
   - **Role fit:** how well skills, stack, and experience match the posting.
   - **Impact & specificity:** tangible deliverables, quantitative outcomes, and verified scope versus vague duties or fluff.
   - **Clarity & readability:** scannability, plain language, and lack of unexplained internal jargon.
   - **Red flags:** gaps, contradictions, fluff, or inflated claims (10 means none).
   - **Overall:** likelihood of passing the recruiter screen.
   Present a **Before vs. Now** score table, briefly explain what each column measures, note **±1 reviewer noise** across independent runs, state what moved, and label every remaining blocker as a **wording issue** (fixable on the page), **interview-screen question** (for a phone call, not the resume), or **fit gap** (real mismatch; do not pad).

7. **Stopping rule.** If scores have not plateaued after round 1 and the user wants another pass, loop back to Step 3 with the updated resume. Stop after 2 rounds or when scores plateau. State the honest ceiling for each role plainly rather than padding to force a higher score.
