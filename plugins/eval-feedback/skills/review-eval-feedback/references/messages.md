# Close-the-loop message templates

Keep messages short and specific: name the feedback ID and the concrete outcome. Use one
message per reporter, listing all their items. Fill in the angle-bracket parts; never send a
message with a placeholder left in it.

## miss

- **triaged:** "Your feedback <ID> was confirmed: <one-line cause, e.g. the refund skill didn't
  know the 30-day window>. A fix is planned."
- **in-eval:** "Your feedback <ID> is now a test case. Every future change gets checked
  against it."
- **fixed:** "Your feedback <ID> led to a fix: <what changed>. <Questions like yours> now get
  <the right result>.<If others reported the same issue: N other people hit the same problem.>"
- **wont-fix:** "Thanks for <ID>. We're not changing this because <short reason>. <What to do
  instead, if anything.>"
- **grader-disagreement:** "Thanks for <ID>. On review the answer holds up because <reason>.
  If you see something we missed, reply here."

## nailed

- **accepted:** "Your example <ID> was accepted as a good answer to keep."
- **protected:** "Your example <ID> is now a protected test. Future changes can't break this
  behavior: <the one-line claim it protects>."
- **guarded (optional, if a re-test caught a regression):** "Your example <ID> just stopped a
  change that would have broken <behavior>. Thank you."

## Weekly digest (team channel)

> **Feedback this week: <project>**
> <N> misses, <M> nailed · <F> fixes shipped · <P> new protected examples
> Highlights: <1–3 one-line outcomes, each with the feedback ID>
> Thanks to <names of reporters whose feedback led to a fix or protected case>.
