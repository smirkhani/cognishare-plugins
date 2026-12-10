# eval-feedback

Lets your team give feedback on Claude's answers, good and bad, into **CogniShare**, then turn
that feedback into fixes, protected examples and test cases. One copy of the plugin serves
every project and every person: projects, members and roles live in CogniShare.

## Commands

- **`/cognishare`**: type this after any answer (not `/feedback`, which is Claude's own command and goes to Anthropic). Claude asks whether it was a **miss** (wrong or
  unhelpful) or **nailed** (great, keep it this way), then what should have happened or what
  was great. It copies the exchange exactly, masks personal data, and files it to your
  CogniShare project. CogniShare records who filed it from their sign-in.
  Shortcuts: `/cognishare miss …` or `/cognishare nailed …`.
- **`/review-eval-feedback`**: a project reviewer or owner runs this regularly, for example
  weekly. Claude:
  - diagnoses each miss (skill instructions, knowledge/RAG gaps, retrieval, connectors, model
    choice, unclear requests) and ranks the fixes
  - turns nailed answers into protected examples, and warns when a proposed fix could break one
  - drafts close-the-loop messages so every reporter hears what happened to their feedback,
    plus a weekly digest for the team channel
  - exports everything as a versioned eval set (CSV) for a developer, or re-tests cases after a fix

## Why "nailed" matters

Misses tell you what to fix. Nailed examples tell you what not to break. Without them, a change
that fixes 5 misses and quietly breaks 10 good behaviors looks like progress.

## How it connects

The plugin includes the **CogniShare connector** (`.mcp.json`). The first time someone uses it,
Claude asks them to connect and sign in to CogniShare (Google or email); new people create their
account in that same step. Its tools:

| Tool | Used by | Does |
|---|---|---|
| `whoami`, `list_projects` | both | who is signed in; their projects, roles and project setup |
| `create_project`, `browse_projects`, `request_access` | /cognishare | new people: start their own project, or find a listed project and ask to join as contributor or reviewer |
| `submit_feedback` | /cognishare | files one miss or nailed; returns the `FB-…` id |
| `list_feedback`, `get_feedback` | review | reads feedback, with filters |
| `update_feedback` | review | reviewer write-back: status, root cause, notes, duplicates, conflicts |
| `export_eval_set`, `list_cases` | review | builds the versioned eval set and CSV; lists cases for re-tests |

Roles: **contributors** file feedback; **reviewers** also review and export; **owners** also
manage the project and its members in the CogniShare web app.

## Setup

1. In the CogniShare web app, create a project and invite the team (contributor, reviewer or
   owner). Optionally list the skills, knowledge sources and connectors the project uses.
2. Pack the plugin with your CogniShare address and upload it in Claude (Customize → Plugins):
   ```bash
   COGNISHARE_MCP_URL=https://<your-cognishare-api>/mcp ./scripts/pack-plugin.sh
   ```
3. Each person enables the plugin and connects CogniShare when Claude asks.

`CONFIG.md` has optional settings: a default project, personal-data masking, and a Google
Sheet to fall back to when CogniShare can't be reached.

## Notes

- Reporter names come from each person's CogniShare sign-in; Claude never guesses them.
- Feedback is only ever added or updated, never deleted, so several people can file at once.
- The built-in thumbs up/down still sends feedback to Anthropic. This plugin is a separate
  channel owned by your team.
- Long conversations may be partly compressed by the time someone gives feedback. The
  feedback records what's visible and says so.
