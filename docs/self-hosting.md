# Self-hosting Vizlyra

Self-hosted Vizlyra is the same product as Vizlyra Cloud, running on a server you control. Your spreadsheets, dashboards and user accounts stay in your database and your storage. The only outbound calls are a daily license check-in (which you can avoid with offline activation) and the AI provider, if you turn Ask AI on.

<table>
  <tr>
    <td width="50%"><a href="../assets/demo/self-host-setup.mp4"><img src="../assets/demo/self-host-setup-poster.jpg" alt="Play the recording of a fresh self-hosted install"></a><br><sub>Recording of a fresh install, from <code>install.sh</code> to the first dashboard. Click to play.</sub></td>
    <td width="50%"><img src="../assets/demo/self-host-architecture.gif" alt="Self-hosted architecture diagram"><br><sub>Everything runs on one server. Only Caddy publishes ports.</sub></td>
  </tr>
</table>

## What you get

- **One Docker Compose stack:** web app, API, background workers, PostgreSQL, Valkey, S3-compatible storage and Caddy for HTTPS.
- **A one-command install.** `install.sh` asks for your domain, writes your settings with generated secrets, pulls version-pinned images and starts the stack. `deploy.sh` then starts, stops, restarts, upgrades and rolls back.
- **Automatic HTTPS** via Let's Encrypt. Only ports 80 and 443 are open.
- **An owner console** at `/owner` for the license, users, the AI provider and the audit log.
- **Signed license keys**, verified on your server. Plan upgrades approved in the license portal arrive on their own.
- **Offline support.** Servers without internet access activate with a `.lic` file.
- **No public sign-up.** The owner creates every account.

## Architecture

```mermaid
flowchart TB
    browser["Browser"] -->|"HTTPS 443"| caddy
    subgraph server["Your server (one Docker network)"]
        caddy["caddy<br/>TLS + certificates"] --> web["web<br/>Next.js app + owner console"]
        web -->|"/api"| api["api<br/>FastAPI"]
        api --> pg[("postgres<br/>database")]
        api --> valkey[("valkey<br/>queue, cache, rate limits")]
        api --> storage[("storage<br/>S3-compatible files")]
        jobs["worker + beat + migrate<br/>background jobs"] --> valkey
        jobs --> pg
    end
    api -.->|"daily check-in (optional)"| license["License server"]
    api -.->|"only if Ask AI is on"| ai["Your AI provider"]
```

| Service | What it does |
| --- | --- |
| `caddy` | Terminates HTTPS on ports 80 and 443, gets and renews the certificate for your domain |
| `web` | The Next.js app. Serves the product and the owner console and forwards `/api` to `api` |
| `api` | The FastAPI backend: accounts, records, dashboards, the license gate and the owner endpoints |
| `worker` | Background jobs such as preparing sheet data and sending email |
| `beat` | Recurring jobs: the license check-in, the email outbox, cleanup of expired sessions |
| `migrate` | Runs database migrations once on every deploy, before the app starts |
| `postgres` | PostgreSQL 16 |
| `valkey` | Queue, cache and rate limits (Redis compatible) |
| `storage` | S3-compatible storage for uploaded files |

### Where your data lives

| Data | Stored in |
| --- | --- |
| Accounts, records, dashboards, settings, audit log | PostgreSQL volume |
| Uploaded files | Storage volume |
| Queue and cache | Valkey volume |
| TLS certificates | Caddy volumes |

## Requirements

| | Minimum | Recommended for 15+ users |
| --- | --- | --- |
| CPU | 2 vCPU | 4 vCPU |
| Memory | 4 GB | 8 GB |
| Disk | 20 GB | 50 GB or more, depending on uploads |
| OS | 64-bit Linux (amd64) | Ubuntu 22.04 / 24.04 LTS or Debian 12 |

- Docker 24 or newer with Docker Compose v2, plus `openssl`, `curl` and `bash`.
- A domain or subdomain with a DNS record pointing at the server, and ports 80 and 443 open.
- Outbound HTTPS to the license server for the daily check-in (or use offline activation), and to your AI provider if you turn on Ask AI.
- Want to try it first? It also runs on a macOS, Windows or Linux laptop for local testing, no public domain needed.

## Install in four steps

1. **Point your domain at the server** with a DNS `A` record.
2. **Run the installer** on the server:

   ```bash
   curl -fsSL https://vizlyra-portal.vercel.app/install | bash
   ```

   It checks Docker, asks for the version and domain, generates secrets, pulls the images and starts Vizlyra.

   ```text
   ==> Starting Vizlyra 0.1.0
   ==> Running at https://vizlyra.example.com
   ```

3. **Create the owner.** The first visit to your domain asks you to create the owner account.
4. **Activate a license.** Get a key from the [license portal](https://vizlyra-portal.vercel.app/signup) (a Free license works) and paste it into **Licensing** in the owner console.

Then add users and, if you want Ask AI, connect an AI provider. The [installation guide](https://vizlyra-docs.vercel.app/self-hosting/installation/) covers every flag and question, and [Test on your own machine](https://vizlyra-docs.vercel.app/self-hosting/local-testing/) shows how to try it on a laptop first.

### Day-2 operations with `deploy.sh`

| Command | What it does |
| --- | --- |
| `./deploy.sh --start` | Starts the stack and waits until the API is healthy |
| `./deploy.sh --stop` | Stops the containers. Your data is kept |
| `./deploy.sh --restart` | Recreates every service |
| `./deploy.sh --status` | Shows the state of each service |
| `./deploy.sh --upgrade --version <x.y.z>` | Backs up the database, then moves to a newer release |
| `./deploy.sh --downgrade --version <x.y.z>` | Backs up the database, then moves to an older release |

Before starting, `deploy.sh` checks your settings and lists any placeholder secrets or misconfigured values, so a half-configured server never goes live. Every upgrade writes a database backup first. Self-hosted release notes are in the [changelog](../CHANGELOG.md#self-hosted).

## Owner console

The owner runs the server from `https://your-domain/owner`. It has its own sign-in and its own session, separate from the product, and it **keeps working whatever the license state**, so you can always reach Licensing to fix a problem.

<img src="../assets/screenshots/self-host/owner-overview.webp" alt="The owner console home with plan, users, expiry and quick links" width="100%">

| Section | What it is for |
| --- | --- |
| Home | License status at a glance: plan, users, expiry, last verified |
| Agentic | The AI provider behind Ask AI, and the AI credit allowance per user |
| Pricing | The plans and their limits, with links to upgrade |
| Licensing | Activate or replace the key, or load a `.lic` file |
| Users | Create accounts and control who can sign in |
| Audit log | Who changed what on this server |

<table>
  <tr>
    <td width="50%"><img src="../assets/screenshots/self-host/owner-users.webp" alt="Owner console users page"></td>
    <td width="50%"><img src="../assets/screenshots/self-host/owner-audit.webp" alt="Owner console audit log"></td>
  </tr>
</table>

## Licensing

Keys are signed by Vizlyra and verified on your server. The server reads only its own verified license, never anything the browser sends.

<table>
  <tr>
    <td width="50%"><img src="../assets/screenshots/self-host/portal-license.webp" alt="The license portal with the plan, a masked license key and connected servers"><br><sub>The license portal</sub></td>
    <td width="50%"><img src="../assets/screenshots/self-host/owner-licensing-active.webp" alt="The Licensing page after activation"><br><sub>Licensing in the owner console</sub></td>
  </tr>
</table>

- **Daily check-in.** Renewals, approved upgrades and revocations arrive automatically. The check-in sends the license ID, an activation token, the user count, the Vizlyra version and your server URL. Nothing about your files or dashboards.
- **Offline grace.** If the license server cannot be reached, the product keeps working for 72 hours after the last successful check-in.
- **Expiry.** Users see a banner in the last 5 days. After expiry the license's grace period applies, then the product locks until it is renewed. The owner console never locks.
- **Move servers** by deactivating the old one in the portal, then activating the key on the new one.

### Offline activation

For air-gapped servers: create a request code in **Licensing**, paste it into the license portal from any computer with internet access, download the `.lic` file and load it on the server. An offline license is bound to one installation and never calls home.

## AI provider

Ask AI needs a provider. Any OpenAI-compatible endpoint works: Google Gemini, OpenAI, Anthropic, NVIDIA NIM and others. Your server sends the provider the user's question and the file's profile (sheet and column names, types, summary statistics and a few sample values). API keys are stored on your server and never written to the audit log. Without a provider, everything else keeps working.

<img src="../assets/screenshots/self-host/owner-ai.webp" alt="The Agentic page with the AI provider status and credits per user" width="100%">

## Backups

Back up three things: the PostgreSQL database (`pg_dump`), the uploaded-files volume, and your `.env` file. `deploy.sh --upgrade` and `--downgrade` also write a database dump before they change anything. Restoring to a new server works the same way; activate the license again if the instance changed.

---

Ready to install? [Get a free license](https://vizlyra-portal.vercel.app/signup), follow the [self-hosting handbook](https://vizlyra-docs.vercel.app/self-hosting/), or [contact us](https://vizlyra.vercel.app/contact) for a walkthrough. The [self-host page](https://vizlyra.vercel.app/self-host) has the short version.
