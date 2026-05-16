# Tsulgi — Sugi Command Center

This repository is the shared control channel for **Sugi**, the assistant that
runs client and partner email outreach for Tsulgi (tsulgi.io).

It is a **two-person operation**:

- **Owner** — full direction, account/integration setup.
- **Partner** — files and directs outreach work.

Neither person logs into the email account directly. Both people direct Sugi by
filing **GitHub issues** in this repo; Sugi reads them, does the work against the
connected Gmail integration, and reports back on the issue / PR.

## How it works

1. Open an issue using the **Outreach task** template.
2. Sugi picks it up, drafts/organizes the email work.
3. Sugi never auto-sends — every outgoing email is left as a **draft** for a
   human to review and send.

See [`CLAUDE.md`](./CLAUDE.md) for Sugi's operating rules, scope, and guardrails.
