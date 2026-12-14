# FAQ

<details>
<summary><b>What files can I upload?</b></summary>

CSV and Excel (`.xlsx`, `.xls`) files up to 15 MB. Each sheet in a workbook gets its own tab and is profiled separately. Messy headers and blank rows are handled when the file is read.
</details>

<details>
<summary><b>Do I need to know SQL or a BI tool?</b></summary>

No. You pick what to group by and what to measure, start from a template, or describe what you want to the AI assistant. There are no formulas, queries or data models to set up.
</details>

<details>
<summary><b>Does the data check change my file?</b></summary>

No. Fixes are applied to a cleaned copy. Your original upload is always available under **Uploaded data**.
</details>

<details>
<summary><b>How does column type detection work?</b></summary>

Vizlyra samples your data and infers numbers, dates, booleans, categories and text, then suggests a role for each column: metric, dimension, date axis, identifier or ignore.
</details>

<details>
<summary><b>How does the AI assistant use my data?</b></summary>

It works from your file's profile (sheet and column names, types, summary statistics and a few sample values) to propose charts. Every chart is validated against your real columns before it is added, and the numbers are computed on the server. See [AI assistant](ai-assistant.md).
</details>

<details>
<summary><b>Can someone without an account see my dashboard?</b></summary>

Yes. Turn on sharing to get a read-only link. Reset the link to disable the old one. Sharing is on paid plans.
</details>

<details>
<summary><b>Can I send several dashboards at once?</b></summary>

Yes. Put them in a workspace and share the workspace. One link covers every dashboard and report inside it.
</details>

<details>
<summary><b>How do I keep a copy of this month's numbers?</b></summary>

Capture the dashboard as a report. Its figures are frozen at capture time, the AI can write the highlights, and it exports as a PDF.
</details>

<details>
<summary><b>Which export formats are available?</b></summary>

PNG, PDF and SVG on Starter and up, and Power BI on Pro and Team.
</details>

<details>
<summary><b>Does it work on my phone?</b></summary>

Yes. The whole app, including the data check, dashboards, reports and the AI panel, works in a phone or tablet browser.
</details>

<details>
<summary><b>What happens when I delete something?</b></summary>

It moves to the Bin, where you can restore it for 30 days.
</details>

<details>
<summary><b>Can I run Vizlyra on my own server?</b></summary>

Yes. Vizlyra ships as a Docker Compose stack with an owner console and signed license keys, and a Free license runs a single-user server. See [Self-hosting](self-hosting.md).
</details>

<details>
<summary><b>Is the source code available?</b></summary>

No. Vizlyra is a commercial, closed-source product. This repository holds its documentation and media, and is the place to report bugs and request features.
</details>

<details>
<summary><b>Can I pay in Indian rupees?</b></summary>

Yes. Every plan is priced in USD and INR. See [Pricing](pricing.md).
</details>

More questions? [Contact the team](https://vizlyra.vercel.app/contact).
