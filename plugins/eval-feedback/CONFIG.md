# eval-feedback configuration

Feedback is stored in CogniShare through the **CogniShare connector** (`cognishare` in
`.mcp.json`). Projects, members and roles live in CogniShare, so one copy of this plugin
serves every project and every person: there is nothing per-project to edit here.

# Optional: the project to use when the user belongs to several and doesn't say which.
# Use the project name exactly as list_projects shows it, or leave blank to ask.
DEFAULT_PROJECT:

# Privacy. CogniShare projects can also require masking (mask_personal_data from
# list_projects); masking happens if either says yes.
MASK_PERSONAL_DATA: yes

# Fallback only: when the CogniShare connector is unavailable, the /cognishare skill can append
# to this Google Sheet instead (same columns as references/feedback-schema.md, tab SHEET_TAB).
# Leave blank to fall back to a tab-separated line the user can paste later.
FALLBACK_SHEET_URL:
SHEET_TAB: Flags
