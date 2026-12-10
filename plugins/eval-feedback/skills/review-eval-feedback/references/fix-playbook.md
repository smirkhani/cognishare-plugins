# Fix playbook: from root cause to fix

## Diagnosing the root cause

Work through these questions in order. The first "yes" is usually the root cause.

1. **Is the original answer actually fine?** → `grader-disagreement`
2. **Was the request ambiguous?** Would a careful human expert also have had to guess? → `user-request`
3. **Did a connector or tool fail?** Look for errors, empty results, or a connector that wasn't
   called when it should have been. → `connector`
4. **Does the correct info exist in the project's knowledge/RAG sources?**
   - No, or it's outdated → `knowledge-gap`
   - Yes, but the answer didn't use it → `retrieval`
5. **Did the answer break an instruction written in the skill or project instructions?**
   Or is that instruction missing or unclear? → `skill-instructions`
6. **Is the task genuinely hard?** Multi-step reasoning, long documents or precise math, where
   the instructions and sources were fine. → `model-choice`
7. **Is it an issue only the vendor can fix?** → `platform`

## Fixes by root cause

### skill-instructions
- Draft the exact wording to add, quoting the section of the skill it goes in.
- Prefer one specific rule tied to the failure ("When the customer is outside the 30-day
  window, say so before offering alternatives") over general advice ("be accurate").
- Add a short example of the correct behavior if the failure involves format or tone.
- Check that the new rule doesn't conflict with existing ones.

### knowledge-gap
- Name the missing or outdated fact and the document it belongs in.
- Recommend one source of truth per topic; flag duplicate or conflicting documents.
- Suggest an owner and a review date for fast-changing material (prices, policies, org charts).

### retrieval
- Check whether the relevant document is too long, badly titled or buried. Suggest splitting it,
  using clearer headings, or adding a summary or FAQ section at the top.
- If the material lives in a connector (Drive, Confluence, etc.), check that the skill tells
  Claude to search there, and which terms to search with.
- Consider adding a pointer in the skill: "For refund questions, read `Refund policy 2026`."

### connector
- Name the connector and what went wrong: not connected, missing permission, wrong workspace,
  timeout, or wrong tool chosen.
- Suggest a fix: reconnect, broaden scopes, or add a line to the skill naming which connector
  and tool to use for which task.
- If the same connector fails across several areas, report it once as a platform-level issue.

### model-choice
- Recommend a stronger model or higher effort only when at least 3 misses show hard-reasoning
  failures with good instructions and sources.
- The reverse also applies: if misses are mostly `slow-or-costly` and the answers were correct,
  suggest trying a faster or cheaper model on that area, then re-testing those cases.
- Always pair a model recommendation with a re-test of the relevant feedback IDs.

### user-request
- Suggest a prompt template, an example in the project instructions, or a clarifying question
  for the skill to ask up front ("Which region is this customer in?").
- Consider a short tip for the team instead of a system change.

### grader-disagreement
- Note what the reporter expected, and decide whether expectations or the skill should change.
- If several of these misses point the same way, the team's real requirement may be unwritten.
  Suggest writing it down.

### platform
- Summarize the issue for a vendor report, with reproduction steps and feedback IDs.
