# Partner Onboarding — Sugi / Tsulgi

Status of the two-person setup and the exact steps to finish it.

## Owner action steps

1. **Reconnect Gmail integration to `tsulgiio@gmail.com`.**
   Currently connected to a personal account (`plasmadonatecanada@gmail.com`).
   Sugi will refuse all email work until this is the Tsulgi business inbox.
   Done by the owner via Google OAuth in the Claude Code on the web
   integration settings. Docs: https://code.claude.com/docs/en/claude-code-on-the-web

2. **Add the partner as a GitHub collaborator.**
   GitHub → `bremobonus/tsulgi` → Settings → Collaborators → invite
   `[PARTNER_GITHUB_USERNAME]`. They accept at
   https://github.com/bremobonus/tsulgi/invitations

3. **Send the partner the onboarding email below** from `tsulgiio@gmail.com`
   to `[PARTNER_EMAIL]`.

## Onboarding email (copy/paste, then send)

> **Subject:** Sugi access — your Tsulgi outreach setup
>
> Hi [partner name],
>
> You're set up to run outreach through Sugi. How it works:
>
> 1. **GitHub:** accept the collaborator invite to `bremobonus/tsulgi`
>    (check your email, or https://github.com/bremobonus/tsulgi/invitations).
> 2. **To request work:** open an issue in that repo using the
>    **"Outreach task"** template — objective, contact, context, tone, deadline.
> 3. **What happens:** Sugi reads the issue, drafts the emails / does the
>    triage, and reports back on the issue. Sugi never sends — every email is
>    left as a **draft** for one of us to review and send.
> 4. **Rule:** never put passwords or secrets in an issue.
>
> That's it — file an issue and Sugi takes it from there.
>
> [your name]

## Hard limits (not fixable by Sugi)

- **No auto-send.** The email integration is draft-only. Sugi can read,
  search, label, and create drafts — it cannot send. A human always sends.
- **Inbox is owner-controlled.** Sugi cannot switch which Gmail account is
  connected; that is an OAuth grant only the owner can change.
- **No password handling.** Credentials are never stored in this repo and
  are never needed by Sugi (access is via the integration, not a login).
