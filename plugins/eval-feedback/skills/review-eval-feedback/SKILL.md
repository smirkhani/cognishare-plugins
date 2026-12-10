---
name: review-eval-feedback
description: >
  This skill should be used when someone wants to review the team's feedback on Claude's
  answers and decide what to fix or protect, e.g. "/review-eval-feedback", "review the
  feedback", "triage the feedback", "what are people flagging", "what should we fix in
  our skills", "should we switch models", "send the weekly feedback digest", "export the
  feedback as an eval set", or "turn the feedback into test cases". It reads the project's
  feedback from CogniShare, diagnoses misses, turns nailed answers into protected tests,
  recommends concrete fixes, and drafts close-the-loop messages to the people who gave feedback.
metadata:
  version: "0.3.0"
---

# Review feedback, recommend fixes, close the loop

Turn the project's feedback in CogniShare into a short, prioritized list of fixes, a set of
protected examples, and messages that tell each reporter what happened to their feedback. Base
every recommendation on feedback rows, not on hunches.

## 1. Load

Read `CONFIG.md` at the plugin root (two levels up) and `../feedback/references/feedback-schema.md`.

Use the **CogniShare** connector. If its tools aren't available, tell the user to connect
CogniShare and sign in; this skill doesn't work from the fallback sheet.

Call `list_projects` and pick the project as the /cognishare skill does (the one named, the only
one, `DEFAULT_PROJECT`, or ask). Reviewing needs the `reviewer` or `owner` role in that
project; if the user is a `contributor`, say an owner must give them the reviewer role, and
stop. Keep the project's `skills`, `knowledge` and `connectors`: they tell you which part of the
setup a miss points at.

Call `list_feedback` for that project. By default, load rows whose `status` is `new`, or
`triaged` for misses (`status: ["new", "triaged"]`). If the user names a date range, area, type
or importance, filter to that instead (`since`, `until`, `area`, `type`, `importance`). Page
through with `page` until you have every row. Also load the `accepted` and `protected` nailed
rows for the conflict check in step 3. If there's nothing to review, say so and stop.

## 2. Review the misses

For each `miss` row, set `root_cause` using the diagnosis guide in `references/fix-playbook.md`.
Base it on the evidence in the row (prompt, response, expected answer, sources used), not just
the category the reporter chose.

- If the expected answer is `unknown - needs reviewer`, mark the row as needing a human, and
  don't diagnose it.
- If the answer looks acceptable on review, use `grader-disagreement` and say why.
- If a row repeats another, note it as a duplicate (`duplicate_of`). If two rows expect
  contradictory things, note the conflict (`conflicts_with`) and say which needs a decision.

## 3. Review the nailed answers

For each `nailed` row:
- Confirm it's a genuinely good example: the praise is specific and the answer is correct.
- Write `fix_or_test_notes` as 1–4 checkable claims any future answer must keep (e.g. "states
  the 30-day refund window"; "asks for the order number before answering"; "uses the
  three-section summary format").
- Propose status `accepted`. It becomes `protected` once it's in the exported eval set.

**Conflict check:** for every fix proposed in step 5, check it against the accepted and
protected nailed cases in the same area. If a fix could break one (e.g. "be shorter" against
a nailed case praised for its detail), flag the conflict and adjust the fix.

## 4. Group and prioritize the misses

Cluster misses by `area` + `root_cause`. Rank clusters by (count × importance weight), where
high = 3, medium = 2 and low = 1.

Treat a single miss as an anecdote. Recommend a structural change (new model, rewritten skill,
reorganized knowledge) only when at least 3 misses point at the same cause, or one
high-importance miss shows clear harm. For smaller clusters, recommend watching for more feedback.

## 5. Recommend fixes

For each of the top clusters (at most 5), using `references/fix-playbook.md`:
- **What's going wrong:** one sentence, citing the feedback IDs.
- **Fix:** the specific change, e.g. exact skill text to add, the document to update, the
  connector setting to check, or the model/effort change and why.
- **Protected cases to re-check:** the nailed IDs this fix could affect.
- **How we'll know it worked:** the miss IDs to re-test.

## 6. Write back (with approval)

Show the changes you'd make per row (status, root cause, fix or test notes, duplicate or
conflict links) and ask before writing. Once approved, call `update_feedback` with all of them
in one call. It checks every update before writing any; if it rejects one (for example a
status that doesn't fit the row's type), fix it and call again. Never delete feedback.

Statuses: miss `new` → `triaged` → `in-eval` → `fixed` / `wont-fix`; nailed `new` → `accepted`
→ `protected` → `retired`. Setting `retired` or `wont-fix` also retires the row's eval case.

## 7. Close the loop

For every row whose status changed since its `reporter_notified` value, draft a short message
to the reporter. Use the templates in `references/messages.md`. Group messages by reporter, so
each person gets one message. Each row carries `reporter` and `reporter_email`.

- If a Slack or email connector is available, offer to send them; send only after approval.
- Otherwise, present them ready to copy.
- After sending, set `reporter_notified` to `<status> <date>` with `update_feedback`.

When asked for the **weekly digest**, draft one team-channel post from the last 7 days
(`list_feedback` with `since`): counts of misses and nailed items, fixes shipped, cases newly
protected, and a thank-you naming the reporters whose feedback led to a fix or protected case.

## 8. Deliver

Give the user a short report: totals by type, category and root cause; the ranked fix list;
protected cases added; conflicts found; and rows that need a human. If the user wants it kept
or shared, make it a document.

## Optional: export an eval set

When asked to "export", "make test cases" or "hand this to a developer", call
`export_eval_set`. It creates or updates one versioned eval case per row and returns a CSV with
columns `id, type, area, input, context, expected, grading_notes, importance`.

- **miss:** pass `grading_notes` for each miss in `items`: the checkable claims a correct
  answer must contain. Without them a miss is exported with empty grading notes.
- **nailed:** grading notes come from `fix_or_test_notes`, so write those back first (step 6).
  These must keep passing.
- CogniShare skips rows marked `grader-disagreement` or `unknown - needs reviewer`, and rows
  not yet reviewed or already closed; report the `skipped` list and its reasons.
- First call it without `mark_exported` and show the result. With approval, call it again with
  `mark_exported: true`, which marks exported misses `in-eval` and nailed rows `protected`.

Give the user the CSV (as a file if they want one). It can serve as the hand-written cases for
a developer running `/claude-api build-eval` in Claude Code. The nailed rows keep hillclimbing
from trading good behavior for fixes.

## Optional: re-test after a fix

Get the cases with `list_cases` (filter by `area` or `type` as needed). Re-run the `input` of
each relevant miss and protected nailed case (with its `context`), and grade against `expected`
and `grading_notes`. Report pass/fail per case. For important cases, run each input 3 times and
report how many passed. Mark a miss `fixed` with `update_feedback` only if it passes, no
protected case broke, and the user agrees.
