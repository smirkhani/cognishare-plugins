# Feedback schema

Each piece of feedback is one record in CogniShare. The CogniShare connector's tools use the
field names below (`submit_feedback`, `list_feedback`, `update_feedback`). The Col column is
the column in the fallback Google Sheet, whose row 1 holds the same names as headers, in this
order (A to U).

| Col | Field | Set by | Notes |
|-----|-------|--------|-------|
| A | feedback_id | CogniShare | `FB-YYYYMMDD-HHMM-xxxx`, returned by `submit_feedback`. Only invent one for the sheet fallback (xxxx = 4 random lowercase letters/digits) |
| B | timestamp | CogniShare | ISO 8601. Sheet fallback: write it yourself, with time zone |
| C | project | feedback | `project_id` from `list_projects` (sheet fallback: the project name) |
| D | reporter | CogniShare | The signed-in CogniShare user. Sheet fallback: from a connector's signed-in account, else asked; never guessed |
| E | type | feedback | `miss` (answer was wrong or unhelpful) or `nailed` (answer was great; keep it that way) |
| F | area | feedback | Skill, project or feature in use, e.g. `skill:contract-review`, `project:Support KB`, `general` |
| G | category | feedback | One value from the category lists below, matching the type |
| H | importance | feedback | `high`, `medium` or `low` (definitions below) |
| I | user_prompt | feedback | The message that got the answer, verbatim |
| J | context_needed | feedback | Minimum context needed to reproduce: earlier turns, instructions, file names, connector used |
| K | response | feedback | Claude's reply, verbatim; truncate past ~3,000 characters with `[...truncated]` |
| L | expected_or_good | feedback | miss: what a correct answer would say or do. nailed: what exactly was good and must stay true |
| M | user_note | feedback | Anything else the user said |
| N | model | feedback | Model name if known, else `unknown` |
| O | sources_used | feedback | Knowledge files, RAG sources, connectors or tools the answer relied on |
| P | share_link | feedback | Chat share link if the user provides one |
| Q | status | feedback/review | `new` on submit; see status flow below |
| R | root_cause | review | miss only: one value from the root-cause list |
| S | fix_or_test_notes | review | miss: proposed fix. nailed: the checkable claims a future answer must keep |
| T | fix_ref | review | Link or ID of the change made |
| U | reporter_notified | review | Last status the reporter was told about, e.g. `triaged 2026-12-11` |

CogniShare also keeps, outside the sheet columns:
- `visibility`: `private` (reporter plus reviewers), `project` (all members) or `reusable`
  (all members, and may be reused outside the project). Defaults to the project's setting.
- `duplicate_of` and `conflicts_with`: set during review to link feedback that repeats or
  contradicts other feedback.

## Status flow (column Q)

- miss: `new` → `triaged` → `in-eval` → `fixed` / `wont-fix`
- nailed: `new` → `accepted` → `protected` (in the eval set as a must-keep-passing test) → `retired`

## Importance (column H)

- miss: `high` = could cause harm or a wrong decision; `medium` = wrong but caught; `low` = annoyance
- nailed: `high` = critical behavior (e.g. compliance, safety, money); `medium` = valuable to the team; `low` = nice to have

## Categories for `miss` (column G)

- `wrong-fact`: stated something false
- `outdated`: was correct once, but is no longer
- `missed-knowledge`: the right info existed in project knowledge or a source but wasn't used
- `ignored-instructions`: didn't follow the skill, project instructions or the user's request
- `tool-or-connector-error`: a connector or tool failed, returned wrong data, or wasn't used when it should have been
- `wrong-format`: right content, wrong shape (length, structure, template)
- `refused-or-hedged`: declined or over-hedged on a legitimate request
- `slow-or-costly`: answer okay but took far too long or too much effort
- `other`

## Categories for `nailed` (column G)

- `accurate`: got a tricky fact or calculation right
- `followed-instructions`: applied a skill, policy or project rule correctly
- `used-knowledge-well`: found and used the right internal source
- `great-format`: exactly the right shape, length or tone
- `good-judgment`: asked the right question, flagged a risk, or declined something it should have
- `saved-time`: did a multi-step task end to end
- `other`

## Root causes (column R, `miss` only, set during review)

- `skill-instructions`: the skill text is missing, unclear or wrong
- `knowledge-gap`: the knowledge/RAG material is missing, outdated or badly organized
- `retrieval`: the material exists but wasn't found or pulled in
- `connector`: connector permissions, configuration or the tool itself
- `model-choice`: the task needs a stronger model or more effort, or a cheaper one would do
- `user-request`: the request was ambiguous; fix with guidance or a template
- `grader-disagreement`: on review, the original answer was actually acceptable
- `platform`: outside the team's control; report to the vendor
