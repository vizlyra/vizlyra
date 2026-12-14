<div align="center">

<a href="https://vizlyra.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/vizlyra-lockup-dark.svg">
    <img src="assets/brand/vizlyra-lockup-light.svg" alt="Vizlyra" width="240">
  </picture>
</a>

### Turn spreadsheets into dashboards.

Upload an Excel or CSV file, let Vizlyra check it for you, then build charts yourself or just ask the AI.<br>
Share a live dashboard with one link. Run it in the cloud or on your own server.

<p>
  <a href="https://vizlyra.vercel.app"><img alt="Website" src="https://img.shields.io/badge/website-vizlyra.vercel.app-2563eb?style=flat-square"></a>
  <a href="https://vizlyra.vercel.app/demo"><img alt="Product demo" src="https://img.shields.io/badge/watch-product%20demo-0d0e14?style=flat-square"></a>
  <a href="https://vizlyra-staging.vercel.app/signup"><img alt="Free plan" src="https://img.shields.io/badge/free%20plan-no%20credit%20card-16a34a?style=flat-square"></a>
  <a href="https://vizlyra-docs.vercel.app"><img alt="Docs" src="https://img.shields.io/badge/docs-vizlyra--docs-6366f1?style=flat-square"></a>
  <a href="docs/self-hosting.md"><img alt="Self-hosted" src="https://img.shields.io/badge/self--hosted-Docker%20Compose-0ea5e9?style=flat-square"></a>
  <a href="CHANGELOG.md"><img alt="Shipping weekly" src="https://img.shields.io/badge/shipping-weekly-f59e0b?style=flat-square"></a>
</p>

<p>
  <a href="https://vizlyra-staging.vercel.app/signup"><b>Start free</b></a> ·
  <a href="https://vizlyra.vercel.app/demo"><b>Watch the demo</b></a> ·
  <a href="docs/how-it-works.md">How it works</a> ·
  <a href="docs/features.md">Features</a> ·
  <a href="docs/pricing.md">Pricing</a> ·
  <a href="docs/self-hosting.md">Self-hosting</a> ·
  <a href="https://vizlyra-docs.vercel.app">Docs</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

<img src="assets/demo/product-tour.gif" alt="A tour of Vizlyra: upload a spreadsheet, settle the data check, pick a template, get a dashboard, ask the AI for more charts, share it, capture a report and hand over a workspace" width="100%">

</div>

---

> [!NOTE]
> **This is Vizlyra's public home on GitHub.** The product itself is closed source. This repository explains what Vizlyra does and how it works, with real screenshots from the running app, so you can judge whether it fits before you sign up or buy a license. Found a bug or want a feature? [Open an issue](../../issues/new/choose).

## What is Vizlyra?

Most business data still lives in Excel and CSV files. The tools that turn those numbers into dashboards usually want a database, a data model and someone who knows SQL.

**Vizlyra starts from the file you already have.** Upload it, review an automatic check for outliers, blanks and mixed types, then build charts yourself, start from a template, or describe what you want to the AI assistant. Group related dashboards into a workspace, freeze a month as a report, and share any of it as a read-only link or export it to PNG, PDF, SVG or Power BI.

| Who it is for | What they use it for |
| --- | --- |
| **Finance leads and founders** | Monthly P&L, revenue and expense dashboards straight from the accounting export |
| **Sales and marketing teams** | Pipeline, campaign and channel reports without waiting on a data team |
| **Freelancers and agencies** | Client-ready dashboards and PDF reports from whatever spreadsheet the client sends |
| **Operations and people teams** | Inventory, support, hiring and headcount views that update when the file does |
| **Companies with strict data rules** | The same product on their own Linux server, even one with no internet access |

## How it works

Every dashboard in Vizlyra follows the same four steps. Read the [full walkthrough](docs/how-it-works.md).

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>1. Upload a file</h4>
      <p>CSV, XLSX or XLS up to 15 MB. Each sheet in a workbook becomes its own tab. Vizlyra finds the header row, gives every column a type and suggests a role: metric, dimension, date, identifier.</p>
      <img src="assets/screenshots/product/upload-dialog.webp" alt="The upload dialog for a CSV or Excel file">
    </td>
    <td width="50%" valign="top">
      <h4>2. Check your data</h4>
      <p>Outliers, blanks, duplicates, repeated IDs and inconsistent spelling are flagged before they skew a chart. Pick a fix or keep the data as it is. Fixes go to a copy; your original file is never changed.</p>
      <img src="assets/screenshots/product/data-check.webp" alt="The data check listing findings with suggested fixes and a preview">
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>3. Build a dashboard</h4>
      <p>Start from one of 13 templates, add charts in the chart builder, or ask the AI. Eleven chart types, KPI cards, dashboard-wide and per-chart filters. Everything stays editable.</p>
      <img src="assets/screenshots/product/dashboard.webp" alt="A SaaS revenue dashboard with KPI cards, filters and charts">
    </td>
    <td width="50%" valign="top">
      <h4>4. Share and export</h4>
      <p>Turn on a read-only link anyone can open without an account, or export to PNG, PDF, SVG or a Power BI file. Reset the link at any time to revoke it.</p>
      <img src="assets/screenshots/product/public-share.webp" alt="A dashboard opened from a public read-only link">
    </td>
  </tr>
</table>

## Highlights

### An AI assistant that checks its work

Open **Ask AI** beside any dashboard and describe what you want: *"Build a SaaS revenue dashboard with KPIs, a monthly trend and revenue by plan."* The assistant reads your file's profile (sheet names, column names, types and summary statistics), proposes charts, and Vizlyra **validates every chart against your real columns** before it lands on the canvas. It can also add filters, change existing charts, pick a template and answer questions about the data. Every conversation is saved. [Learn more](docs/ai-assistant.md).

<img src="assets/screenshots/product/ai-panel.webp" alt="The AI assistant panel open beside a dashboard" width="100%">

### Reports and workspaces

A dashboard always shows the current numbers. A **report** freezes a dashboard for a month, a quarter or any range, so last quarter's report still says what it said last quarter. The AI can write the highlights, and the whole report exports as a PDF. A **workspace** groups dashboards and reports so one read-only link hands the whole set to a client, a manager or a board.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/product/report-detail.webp" alt="A report with AI-written highlights, key figures and captured charts"></td>
    <td width="50%"><img src="assets/screenshots/product/workspace-detail.webp" alt="A workspace holding live dashboards and a report"></td>
  </tr>
</table>

### 13 ready-made templates

Finance, sales, marketing, web, operations and people. Pick one and Vizlyra maps its charts onto your columns. [See every template](docs/templates.md).

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/product/dash-finance.webp" alt="A finance dashboard built from a template"></td>
    <td width="50%"><img src="assets/screenshots/product/dash-saas.webp" alt="A SaaS dashboard built from a template"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/product/dash-marketing.webp" alt="A marketing dashboard built from a template"></td>
    <td width="50%"><img src="assets/screenshots/product/dash-retail.webp" alt="A retail dashboard built from a template"></td>
  </tr>
</table>

### Everything else

| | |
| --- | --- |
| **Multi-sheet workbooks** | Each sheet gets its own tab and its own set of charts. |
| **Chart builder** | Group and measure without formulas: sum, average, count, min, max, distinct count. Multi-series charts. |
| **11 chart types** | Bar, horizontal bar, line, area, pie, scatter, histogram, heatmap, box plot, KPI and filter cards. |
| **Filters** | Dashboard-wide filters (including dates) plus a filter on any single chart. |
| **Exports** | PNG, PDF and SVG on paid plans, Power BI (`.pbix`) on Pro and Team. |
| **Share links** | Read-only links for dashboards, reports and workspaces. No account needed to view. |
| **Bin** | Deleted items stay restorable for 30 days. |
| **Phones and tablets** | The whole app, including the AI panel and the data check, works on a small screen. |
| **USD or INR** | The same plans, priced in US dollars or Indian rupees. |

See the [full feature tour](docs/features.md) with a screenshot of every screen.

## Cloud or self-hosted

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Vizlyra Cloud</h4>
      <p><a href="https://vizlyra-staging.vercel.app/signup">Create an account</a> and start on the free plan. Nothing to install, updates every week.</p>
      <a href="https://vizlyra-staging.vercel.app/signup"><b>Start free</b></a>
    </td>
    <td width="50%" valign="top">
      <h4>Self-hosted</h4>
      <p>The same product on your own Linux server with one Docker Compose command. Automatic HTTPS, an owner console, signed license keys, offline activation and your own AI provider. Your files never leave your server.</p>
      <a href="docs/self-hosting.md"><b>How self-hosting works</b></a> · <a href="https://vizlyra-portal.vercel.app/signup"><b>Get a free license</b></a>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/demo/self-host-architecture.gif" alt="Self-hosted architecture: Caddy, web, API, Postgres, Valkey, storage and background jobs on your server" width="560">
</p>

## Pricing

Cloud and self-hosted licenses cost the same. Start free, no credit card. Full limits are in [docs/pricing.md](docs/pricing.md) and on [vizlyra.vercel.app/pricing](https://vizlyra.vercel.app/pricing).

| | Free | Starter | **Pro** | Team |
| --- | :---: | :---: | :---: | :---: |
| **Price / month** | $0 / ₹0 | $9 / ₹399 | **$19 / ₹999** | $49 / ₹3,999 for 5 users |
| Dashboards (cloud) | 3 | 10 | 25 | 100 |
| Workspaces | - | 1 | 3 | Unlimited |
| Charts per sheet | 4 | 10 | Unlimited | Unlimited |
| AI credits / month (cloud) | 30 | 100 | 300 | 800 per user |
| Reports with AI highlights | Yes | Yes | Yes | Yes |
| PNG, PDF and SVG export | - | Yes | Yes | Yes |
| Power BI export | - | - | Yes | Yes |
| Share links | - | Yes | Yes | Team-wide |

Team is coming soon. Extra Team users are $15 / ₹1,299 a month each.

## Trust and privacy

- **Your file stays yours.** Data check fixes are applied to a copy. Delete anything at any time.
- **The AI never sees your whole file.** It works from the file's profile and a few sample values; the numbers are computed on the server.
- **Secure by default.** Email and password sign-in with email verification, httpOnly rotating session cookies and hashed passwords.
- **Self-host for full control.** On your own server the only outbound calls are a daily license check-in (skip it with offline activation) and the AI provider you choose.

More in [docs/security-and-privacy.md](docs/security-and-privacy.md). To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Documentation

The full product guide and self-hosting handbook live at **[vizlyra-docs.vercel.app](https://vizlyra-docs.vercel.app)**. The pages below are a quick overview.

| | |
| --- | --- |
| [How it works](docs/how-it-works.md) | The upload to share flow, step by step |
| [Feature tour](docs/features.md) | Every screen in the product |
| [AI assistant](docs/ai-assistant.md) | What to ask and how it uses your data |
| [Templates](docs/templates.md) | All 13 dashboard templates |
| [Pricing and plans](docs/pricing.md) | Cloud plans, self-hosted licenses, AI credits |
| [Self-hosting](docs/self-hosting.md) | Architecture, requirements, install, owner console, licensing |
| [Security and privacy](docs/security-and-privacy.md) | How your data is handled |
| [Why Vizlyra](docs/why-vizlyra.md) | How it compares with BI tools, spreadsheets and chat AI |
| [FAQ](docs/faq.md) | Common questions |
| [Roadmap](ROADMAP.md) and [Changelog](CHANGELOG.md) | What is next and what shipped |

## Feedback and support

- **Bugs and feature requests:** [open an issue](../../issues/new/choose). Every issue is read.
- **Sales, licenses and plan changes:** [vizlyra.vercel.app/contact](https://vizlyra.vercel.app/contact) or [vizlyra.product@gmail.com](mailto:vizlyra.product@gmail.com).
- **How do I...?** Search the [docs](https://vizlyra-docs.vercel.app/guide/), or see [SUPPORT.md](SUPPORT.md).

## About this repository

This repository holds Vizlyra's product overview, documentation and media. It does not contain the application source code, which is proprietary. The text and images here are © Vizlyra, all rights reserved; see [LICENSE](LICENSE). Use of the product is governed by the [Terms of Service](https://vizlyra.vercel.app/legal/terms) and [Privacy Policy](https://vizlyra.vercel.app/legal/privacy).

<div align="center">
  <br>
  <a href="https://vizlyra.vercel.app"><img src="assets/brand/vizlyra-mark.svg" alt="Vizlyra" width="40"></a>
  <br>
  <sub>Dashboards for people who work in spreadsheets.</sub>
</div>
