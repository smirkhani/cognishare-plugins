---
name: cognishare
description: >
  This skill should be used when the user wants to give feedback on one of Claude's answers so
  their team can improve or protect it. Use it for bad answers ("/cognishare", "/cognishare miss",
  "that was wrong, log it", "flag this", "report this answer") and for great answers
  ("/cognishare nailed", "that was perfect, save it", "log this as a good example", "this is
  exactly right, keep it this way"). It captures the exchange plus the user's correction or
  praise and files it in CogniShare, the team's shared store of eval feedback. (Claude's own
  /feedback command sends feedback to Anthropic instead; this skill is /cognishare.)
metadata:
  version: "0.5.0"
---

# Give feedback on an answer (miss or nailed)

Capture one exchange from this conversation as one piece of feedback in CogniShare. Each item
becomes a future test case:
- A **miss** is a case the setup currently fails and should learn to pass.
- A **nailed** case passes today and must keep passing, so it guards against future changes
  breaking good behavior.

Copy text exactly and never invent anything.

## 1. Load configuration and connect

Read `CONFIG.md` at the plugin root (two levels up from this skill's folder) and
`references/feedback-schema.md`. If CONFIG.md can't be found, treat every value as unset.

Check that the **CogniShare** connector's tools are available (`list_projects`,
`submit_feedback`). If they aren't, or a call says the user must sign in, tell the user to
connect CogniShare and sign in, then continue. Connecting opens the CogniShare sign-in page, where
new people create an account (Google, or email and password) in the same step; they don't need
to sign up anywhere first. If they can't connect now, use the fallback in step 7.

## 2. Pick the project

Call `list_projects`.

- If the user belongs to one project, use it.
- If they belong to several: use the project the user named, else the one already used for
  feedback in this conversation, else `DEFAULT_PROJECT` from CONFIG.md if it matches a project
  name. Otherwise ask which project, listing the names.
- If they belong to none, they're new. Hold on to the feedback, briefly explain the two roles
  (a **contributor** flags answers as Miss or Nailed; a **reviewer** checks that feedback and
  turns it into test cases), and offer:
  1. **Start their own project** (simplest): `create_project` named "<their first name>'s
     feedback" unless they give another name. They become its owner, so they can also review.
  2. **Join a team's project:** call `browse_projects`, show the names and descriptions, and
     `request_access` for the one they pick: role `contributor`, or `reviewer` with a short note
     on their expertise. The owners approve it in CogniShare; until then, file this feedback
     with option 1 or the fallback in step 7.
  If they say they were invited by email, call `list_projects` again (signing in claims the
  invitation).

To become a reviewer in a project where they're a contributor, use `request_access` with role
`reviewer` and a note on their expertise.

Keep the project's `skills`, `knowledge` and `connectors` for filling `area` and
`sources_used`, and its `mask_personal_data` for step 6.

## 3. Ask: miss or nailed?

If the user already said which one (`/cognishare miss`, `/cognishare nailed`, "that was wrong",
"that was perfect"), use it. Otherwise, ask with a short multiple-choice question when an
ask-the-user tool is available, or in plain text if not:

> Was that answer a **miss** (wrong or unhelpful) or **nailed** (great, keep it this way)?

## 4. Identify the exchange

- By default, the exchange is the most recent user message and Claude's reply before the
  feedback request.
- If the user points at an earlier answer ("the one about refunds"), use that one.
- If it's unclear which answer they mean, ask one short question.

## 5. Get the key detail

The most valuable field is `expected_or_good`. If the user's message already covers it, use
it. Otherwise ask in one message:

- **miss:** "What was wrong, and what should the answer have been? A rough description is fine."
- **nailed:** "What made it great? What should future answers always keep, such as a fact,
  a step it followed, or the format?"

Never fill this field with Claude's own guess. If the user can't say, write
`unknown - needs reviewer`.

## 6. Build the feedback

Fill the fields marked "feedback" in the schema. CogniShare sets `feedback_id`, `timestamp`,
`reporter` and `status`; don't send them.

- **user_prompt** and **response:** verbatim. Never summarize or rephrase these fields.
  Truncate the response past ~3,000 characters with `[...truncated]`.
- **context_needed:** only what's needed to reproduce the exchange (short excerpts of earlier
  turns, the active skill or project, attached file names, connectors called). If earlier
  parts of the conversation are no longer fully visible, say so instead of reconstructing them.
- **type**, **category** and **importance:** use the lists for that type in the schema.
- **area**, **sources_used**, **model:** as described in the schema; `unknown` if not known.
  Prefer names from the project's `skills`, `knowledge` and `connectors` when they apply.
- **visibility:** leave it unset unless the user asks for something else.

**Reporter:** CogniShare records the signed-in user. Never put a name in any field yourself.

**Privacy:** if `MASK_PERSONAL_DATA` is `yes` or the project's `mask_personal_data` is true,
replace personal data of anyone other than the reporter with tags such as `[CUSTOMER_NAME]`,
`[EMAIL]`, `[PHONE]` or `[ACCOUNT_ID]`, applied consistently so the same person gets the same
tag. Always mask secrets such as API keys and passwords.

## 7. Preview, then file

Show a compact preview: project, type, a prompt excerpt, category, importance, and the expected
or good detail. File it unless the user objects.

Call `submit_feedback` with the project's `project_id` and the fields. It returns the
`feedback_id`. If it returns an error, fix what it names (for example a category that doesn't
match the type) and try once more; otherwise tell the user what went wrong.

**Fallback, only when CogniShare can't be used:**
- If `FALLBACK_SHEET_URL` is set and a Google Sheets connector is available, append one row to
  the `SHEET_TAB` tab (range `A:U`) in the schema's column order, with `status` `new`. Use the
  **append** action, never find-and-overwrite an empty row. Create the `feedback_id` and
  `timestamp` yourself. Take `reporter` from that connector's signed-in account, or ask; never
  guess. Read the row back to confirm it landed.
- Otherwise output the row as one tab-separated line in that column order, for the user to
  file later.
Say which fallback was used and that it isn't in CogniShare yet.

## 8. Confirm and close the loop

Reply in one or two lines, then return to the user's task:

- **miss:** "Thanks. Logged as FB-… for <project>. You'll hear back when it's reviewed." If the
  user also wants the correct answer now, give it.
- **nailed:** "Thanks. Logged as FB-…. Once accepted, it becomes a protected example, so
  future changes can't break it."

## Rules

- One feedback item = one exchange. If the user covers several answers, file one item each,
  and each can have its own type.
- Never edit or delete existing feedback. To correct something just filed, tell the user to
  change it in CogniShare before it's reviewed.
- Don't argue with the feedback. If Claude disagrees, file it anyway and add its view to
  `user_note`, prefixed with `Claude's view:`.
