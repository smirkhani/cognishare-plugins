# CogniShare plugins for Claude

Plugins from [Thought Graph](https://thoughtgraph.ai) for [CogniShare](https://cognishare.thoughtgraph.ai).

## eval-feedback (v0.3.0)

Tell Claude when an answer missed or nailed it, without leaving the chat. Feedback goes to your
team's CogniShare project, where reviewers turn it into test cases.

### Install

**Claude (desktop / Cowork):** Customize → Plugins → **Add marketplace** → enter `smirkhani/cognishare-plugins` → install **eval-feedback**.

**Claude Code:**

```
/plugin marketplace add smirkhani/cognishare-plugins
/plugin install eval-feedback@cognishare
```

Then connect the **CogniShare** connector when asked, and sign in with Google or your Lexie account.
Setup guide: https://thoughtgraph.ai/resources/claude-feedback-plugin

This repository is generated from the CogniShare source; changes made here are overwritten.
