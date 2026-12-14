# Changelog

What shipped in Vizlyra, newest first. New features and fixes ship almost every week. The same notes are on [vizlyra.vercel.app/changelog](https://vizlyra.vercel.app/changelog).

- [Cloud](#cloud)
- [Self-hosted](#self-hosted)

## Cloud

Cloud updates roll out automatically. Nothing to install.

### Workspaces, reports and Vizlyra on your phone

<sub>December 9, 2026</sub>

Group dashboards and reports into workspaces, freeze the numbers in a report with AI-written highlights, give any chart its own filter, and do all of it from your phone.

<img src="assets/changelog/report.webp" alt="Workspaces, reports and Vizlyra on your phone" width="100%">

**New**

- Workspaces collect dashboards and reports in one place and share the whole set with a single read-only link.
- Reports freeze a dashboard for a month, a quarter or any range, so the numbers stop moving.
- Ask the AI to write the highlights on a report, then export the report as a PDF.
- Any chart can carry its own filter, on top of the dashboard-wide ones.
- A layout built for phones and tablets: the sidebar, the data check, dashboards, reports and the AI panel all work on a small screen.
- New pricing cards for cloud and self-hosted plans, in USD or INR.
- Terms of Service and Privacy Policy pages.

**Improved**

- The data check after an upload opens faster.
- Skeletons while a page loads now match the page you are about to see.
- Faster first paint on every list page.
- One toast style across the app, so every confirmation reads the same way.

**Fixed**

- Dashboards built from a template now take your sheet name as their heading.
- Loading skeletons on phones no longer overflow the screen.

### Data check, a cleaner interface and a docs site

<sub>November 30, 2026</sub>

Before you build anything, Vizlyra now checks each upload for the problems that usually break a chart, on a faster data engine and a more compact interface.

<img src="assets/changelog/data-check.webp" alt="Data check, a cleaner interface and a docs site" width="100%">

**New**

- Vizlyra checks each upload for outliers, blank cells and mixed types before you build.
- Fixes apply to a copy, so your original file is always kept.
- A docs site with a product guide and a step-by-step self-hosting guide.
- Rich link previews when you share a Vizlyra link.

**Improved**

- A redesigned, more compact interface across the app.
- Files are analysed on a new, faster data engine.
- Lower latency for AI assistant replies.
- Buttons and spacing are consistent across the app.

**Fixed**

- Deleted records disappear from the list straight away.
- Layout issues in dashboards and settings.

### AI credits, more templates and a rebuilt assistant

<sub>November 20, 2026</sub>

Every plan now comes with monthly AI credits and a breakdown of where they went, the assistant picks the right model for each request, and the template gallery grows to thirteen layouts.

<img src="assets/changelog/templates.webp" alt="AI credits, more templates and a rebuilt assistant" width="100%">

**New**

- Thirteen dashboard templates, from a free website traffic snapshot to Pro layouts for SaaS, healthcare and recruiting.
- Monthly AI credits on every plan.
- See exactly where your AI credits went in Settings.
- Undo and redo for changes the assistant makes to filters.

**Improved**

- Each request is routed to the model best suited to it, for faster and more accurate answers.
- The assistant checks each action against your data before it changes a dashboard.
- New assistant actions and a clearer conversation history.
- Excel workbooks are read much faster.
- Redesigned log in and sign up pages.
- A simpler settings navigation.

**Fixed**

- Picking the right chart when you ask the assistant to change one.

### An assistant that edits your dashboard

<sub>November 10, 2026</sub>

Tell the assistant what you want to see and it changes the dashboard for you. Templates map your columns onto a ready-made layout, and a new home screen keeps everything a click away.

<img src="assets/changelog/ai-panel.webp" alt="An assistant that edits your dashboard" width="100%">

**New**

- Ask the AI assistant to add filters or update existing charts.
- Dashboard templates that map your columns onto a ready-made layout.
- Delete one item, a selection or everything at once.

**Improved**

- A redesigned home screen.
- Search and select all in dashboards, records and the Bin.

### Share links, filters and AI replies in seconds

<sub>November 3, 2026</sub>

Share a read-only dashboard with anyone, filter the whole dashboard, pick from more chart types, and get AI answers in a second or two instead of seventeen.

<img src="assets/changelog/share.webp" alt="Share links, filters and AI replies in seconds" width="100%">

**New**

- Read-only share links that anyone can open without an account.
- Export dashboards to PNG, PDF and SVG, or to a Power BI template.
- Filters for the whole dashboard, including date filters.
- New chart types on the dashboard.
- The assistant can update charts that are already on the canvas.
- Email verification and a welcome email when you sign up.
- Reset a forgotten password by email.

**Improved**

- AI assistant replies went from about 17 seconds to 1 or 2.
- Pages load faster and refresh in the background.
- Skeleton loading instead of blank screens.
- Better home and records screens on mobile.

**Fixed**

- Layout issues on mobile.

### Vizlyra 1.0

<sub>October 27, 2026</sub>

The first public release.

<img src="assets/changelog/upload.webp" alt="Vizlyra 1.0" width="100%">

**New**

- The first release: upload an Excel or CSV file, build a dashboard and ask the AI assistant for charts.

## Self-hosted

Releases for the self-hosted bundle, the owner console and the license portal. Upgrade a server with `./deploy.sh --upgrade --version <x.y.z>` (or `latest`). Product features listed under Cloud reach self-hosted servers with each release.

### A reorganised license portal

<sub>December 10, 2026</sub>

The license portal now centres on your license, gives servers and activity their own pages, and lays out settings the same way as the product. Nothing to install: these changes are on the portal, not on your server.

**New**

- The days left on your license show in the header on every page, in amber for the last 30 days.
- Sign out everywhere ends your portal session on every device at once.
- Change the name on your portal account in Settings, under Profile.

**Improved**

- The overview brings together your license key, plan, users, server slots and renewal date, with a three-step guide to setting up a server and your recent activity.
- Servers and Activity have their own pages in the sidebar.
- Settings use the same tabs as the product: General, Profile, Security and Plan. Plans moved there from the sidebar.
- Rotating the key and deleting the license now sit together in the license key's menu.

### v0.2.2 - Owner sessions and upgrading to latest

<sub>December 7, 2026</sub>

The owner console now notices the moment its session ends, and deploy.sh can upgrade straight to the newest release.

<img src="assets/changelog/owner-users.webp" alt="Owner sessions and upgrading to latest" width="100%">

**New**

- Upgrade with ./deploy.sh --upgrade --version latest, without looking up the newest version number.

**Improved**

- The owner console signs you out as soon as the owner session ends, and returns you to the same page after you sign in again.
- Opening the owner sign-in page while already signed in takes you straight to the console.
- The owner console and the license portal share one toast style, so every confirmation reads the same way.

### v0.2.1 - Maintenance release

<sub>December 7, 2026</sub>

Nothing changed for self-hosted servers in this release. You can skip it and go straight to 0.2.2.

### v0.2.0 - A guided installer

<sub>December 7, 2026</sub>

install.sh now shows its progress, asks whether you bring your own database and storage, and shows you the .env before anything starts.

<img src="assets/changelog/installer.webp" alt="A guided installer" width="100%">

**New**

- The installer asks whether you have your own PostgreSQL database and S3-compatible storage, and tells you which .env values to set if you do.
- Before starting, the installer prints the .env it will use and waits for you to confirm.
- License keys carry your plan's workspace limit, so your server applies it.
- Signing up on the license portal now links to the Terms of Service and Privacy Policy.

**Improved**

- Each install step shows live progress and a check mark when it finishes.
- The Agentic page in the owner console shows the AI provider and model set on your server, instead of assuming one.
- Cleaner plan cards on the license portal's billing page.

### v0.1.1 - Install from a single command

<sub>December 2, 2026</sub>

A fresh server only needs one line: the installer is fetched from the license portal and walks you through the rest.

<img src="assets/changelog/owner-setup.webp" alt="Install from a single command" width="100%">

**New**

- Install Vizlyra with one command: install.sh downloads the server files, asks for the domain and version, and writes .env with generated secrets.
- deploy.sh can start, stop, restart, upgrade and downgrade the server and show its status. Upgrades and downgrades back up the database first.

**Improved**

- A clearer setup guide in the self-host README.

**Fixed**

- Layout issues in the owner console and the license portal.

### v0.1.0 - Self-hosted Vizlyra

<sub>November 30, 2026</sub>

The first self-hosted release: the full product on your own Linux server, with an owner console for licenses, users and settings.

<img src="assets/changelog/owner-console.webp" alt="Self-hosted Vizlyra" width="100%">

**New**

- Run Vizlyra on your own Linux server with Docker Compose.
- Signed license keys, verified on your server, with offline activation for air-gapped installs.
- An owner account that manages licenses, users and settings.
- Container images published to the GitHub Container Registry.
