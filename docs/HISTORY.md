# History and decisions (for free Claude)

Read this only to learn WHY something is the way it is, or before reversing a decision. The current rules and recipes are in `CLAUDE.md` and `docs/common-edits.md`; always open the real file before editing. Condensed on 2026-12-01 from Robert's working notes. This repo is public, so no personal, financial or account details are kept here. When a significant change is made, add one dated line at the end.

## What this is
access.imetrobert.com (repo Supabase-platform-): the page that controls who can enter which app on the shared Supabase project. The page is docs/index.html; README.md explains the access model.

## Decisions and why
- FOUR copies of the app catalog must match when an app is added, renamed or moved: docs/index.html, docs/invite.html, migration/invite_user.sql and migration/resend_invite.sql. Editing a .sql file does not change the live function: the whole function must be re-run in Supabase (give Robert a prompt for the Supabase AI assistant). Update tests/admin.test.mjs APPS_WITH_URLS too.
- App ids: claims-tracker, invoicing, etf, job, fb-marketplace, toolkit, blog-review, retire-qc, retire-on, retire-personal. Correct addresses: ETF is invest.imetrobert.com; invoicing is invoices.aiwithrobert.com.
- The personal planner (retire-personal) is only ever granted to the platform admin: the page offers it only on the admin's row and a database trigger (private_app_owner, guard_private_app) refuses anyone else.
- Quebec planner invites can carry a French link (retraiteqc.aiwithrobert.com) chosen per grant.
- Resend invitation (public.resend_app_invite) queues the send with pg_net because the authenticated role has an 8 s timeout; resend_invite_status reports Supabase's answer. Supabase's own auth email limit (429 over_email_send_rate_limit) can refuse resends: retry one person at a time, an hour apart; custom SMTP (Brevo) would lift it.
- After any policy, view, grant or function change run migration/audit.sql: all five checks must return no rows. Nine definer functions are public on purpose (join_waitlist, submit_inquiry, track_hit, public_caps, public_testimonials, site_capacity, invoice_by_token, increment_invoice_view, increment_invoice_pdf_download).
- The invite email template lives in the Supabase dashboard; email/invite.html is a reviewable copy. Revoking = set every app to None; deleting an account is not undoable.

## 2026-12-02: page bug fixes and automatic tests
- Fixed: a tab left open past the one-hour token (common on a phone) failed every change with "JWT expired"; every database call now renews the session first, and if renewal fails nothing is written and the page asks to sign in again (ensureFresh, rest).
- Fixed: a non-JSON error page from Supabase no longer shows a parse error; a second tap while saving waits for the first save.
- New workflow "Page tests" (.github/workflows/test.yml) runs tests/admin.test.mjs (25 checks, stubbed Supabase) on every change to docs/ or tests/ and weekly. No policy, grant or function changed.
- 2026-12-02 (later): "Lock out (set every app to None)" link on each card of someone who holds any access (not your own; administrators included): asks first, removes all their app_access rows in one delete, ends their sessions. Account and data kept; reversible. Test added (26 checks).

## 2026-12-02: change-file robot
- Fixes from free Claude now arrive as change files pasted into changes/ (guide: docs/CHANGE-FILES.md in aiwithrobert-root). .github/workflows/apply-changes.yml calls the shared robot, which runs this repo's checks and restarts its build/deploy workflows. Robert never hand-edits code on the iPhone.

## 2026-12-02: optional note on an invitation
- Invite form has "Note for this invitation (optional)": free text up to 500 characters, shown in the invitation email. Page sends `invite_note` only when filled in. `invite_app_user` gained a third argument `invite_note text default null` (old two-argument version dropped first; same rights: authenticated only), strips < and >, stores it as `invite_note` in the invite metadata; resend keeps it. email/invite.html has a note block (live template must be updated in Supabase). Test added (27 checks).

## 2026-12-02: separate administrator login
- The admin role is one row in app_access (app `platform`, role `app_admin`) for one account, so a dedicated admin login needs no code or database change. Done by hand on the page: a second account was made an administrator, its app rows were set to None, and the everyday account's admin rights were removed from the second account's session. Why: one password for every app and for the access page meant a leak of either opened both. Now one login only administers (access page), the other only uses apps.
- Rules the page enforces: you cannot remove your own admin rights (so the demotion must be done while signed in as the other admin; a private browser tab gives a clean session). "Lock out" also removes admin rights from an administrator, so do not use it on the admin account.

## 2026-12-03: "no access" screen
- 2026-12-03: ETF, Jobs, Invoicing and Claims now show a "no access" screen for signed-in accounts without a grant (they used to show an empty app; data was already hidden by has_app_access). All apps now check the grant on the front door as well as in the database.
- 2026-12-03: new .github/workflows/red-log.yml: when any workflow here fails, the shared robot in aiwithrobert-root writes its error lines to docs/LAST-RED-RUN.md (free Claude reads that instead of Robert copying logs). Change files may use REPLACE ALL IN (same text in many files).
- 2026-12-04: change-file robot now runs npm test (tests/admin.test.mjs, Playwright) before keeping a change.
- 2026-12-04: change-file robot test run after its check was made stricter (no site change).
- 2026-12-05: CLAUDE.md invite-template step says how to copy it on the iPhone (it said "from a laptop").
- 2026-12-05: "Clean merged branches" now also runs by itself every Sunday (same file in every repo) and never deletes restore/* branches; before, it only ran when tapped, so about 30 merged branches had piled up across the repos.
