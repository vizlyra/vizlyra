# Security and privacy

How Vizlyra handles your files, your account and the AI. For the legal version, read the [Privacy Policy](https://vizlyra.vercel.app/legal/privacy) and [Terms of Service](https://vizlyra.vercel.app/legal/terms). To report a vulnerability, see [SECURITY.md](../SECURITY.md).

## Your files

- **Your original file is never changed.** Data check fixes are applied to a cleaned copy, and the original stays available under **Uploaded data**.
- **Delete anything at any time.** Deleted records and dashboards move to the Bin and can be restored for 30 days, then they are purged for good.

## The AI assistant

- The model receives your question and the file's **profile**: sheet names, column names and types, summary statistics and a few sample values. It never receives your whole file.
- Chart numbers are computed by Vizlyra on the server, not by the model.
- Every chart the AI proposes is validated against your real columns before it is added.
- On a self-hosted server you choose the AI provider and use your own key, or leave Ask AI off entirely.

## Your account

- Email and password sign-in with email verification and password reset by email.
- Passwords are stored as salted hashes, never in plain text.
- Sessions use httpOnly cookies with rotating refresh tokens. Resetting your password signs you out everywhere.
- Sign-in and other sensitive endpoints are rate limited.

## Sharing

- Nothing is public until you turn on a share link.
- Share links are read-only. Viewers cannot edit anything or see your other work.
- Turning a link off stops it working at once. **Reset link** revokes the old link and creates a new one.

## Self-hosted servers

- All data (accounts, files, dashboards, audit log) stays in your own PostgreSQL database and storage.
- Only Caddy publishes ports (80 and 443). The API is never exposed directly.
- The only outbound calls are the daily license check-in, which sends the license ID, an activation token, the user count, the version and your server URL and nothing about your data, and the AI provider if you enable it. Offline activation removes the check-in entirely.
- License keys are cryptographically signed and verified on your server.
- The owner console has its own sign-in and session, separate from the product, and an audit log of every owner change. AI provider keys are never written to the audit log.
- There is no public sign-up. The owner creates every account.
