# How Vizlyra works

One spreadsheet, all the way to a shared dashboard, in about five minutes. Any CSV or Excel file with a header row works.

```mermaid
flowchart LR
    A["Upload<br/>CSV, XLSX, XLS"] --> B["Profile<br/>headers, types, roles"]
    B --> C["Data check<br/>fix or keep"]
    C --> D["Build<br/>template, builder or AI"]
    D --> E["Share<br/>link, report, workspace"]
    D --> F["Export<br/>PNG, PDF, SVG, Power BI"]
```

## 1. Upload a file

On **Home**, select **Upload file** and drop in your spreadsheet. CSV, XLSX and XLS files up to 15 MB are supported, including workbooks with many sheets.

<img src="../assets/screenshots/product/upload-dialog.webp" alt="The upload dialog with a drop zone for CSV, XLSX and XLS files" width="100%">

Vizlyra reads the file right away and profiles every sheet:

- **Finds the header row**, even when the file starts with titles, notes or blank rows.
- **Gives every column a type:** number, date, category, text or boolean.
- **Suggests a role for each column:** metric, dimension, date axis, identifier or ignore. Roles decide what Vizlyra offers to group by and what to measure.

Each sheet becomes its own tab with its own charts.

## 2. Check your data

Before you build anything, Vizlyra scans every sheet for the problems that usually make a chart misleading. You decide what to do with each one.

<img src="../assets/screenshots/product/data-check.webp" alt="The Check your data page with summary numbers, a findings list and fixes for the selected finding" width="100%">

| Finding | Fixes you can pick |
| --- | --- |
| Missing values in a column | Fill with median, average, 0, the most common value, "Unknown" or the value from the row above, or leave empty |
| Unusual values in a column | Keep as is, cap to the typical range, or remove those rows |
| Duplicate rows | Remove duplicates (keeps the first copy), or keep |
| Repeated IDs in a column | Keep the first row per ID, or keep when repeats are expected |
| Inconsistent spelling | Use the most common spelling ("north" and "North " become "North"), or keep |
| An empty column | Remove it, or keep |
| A column with only one value | Remove it, or keep |

Findings are split into **Needs a decision** (likely to distort a chart) and **Optional**. A wand marks the suggested fix, and **Accept suggestions** picks all of them at once. Every fix shows a before and after preview.

**Fixes are applied to a cleaned copy.** The original upload is always kept under **Uploaded data**, and you can come back and pick different fixes later. Files with nothing to fix skip this step.

## 3. Build the dashboard

Select **Build dashboard**. There are three ways to fill the canvas, and you can mix them.

| Way | How it works |
| --- | --- |
| **Use a template** | Pick one of [13 ready-made dashboards](templates.md). Vizlyra matches its date, metrics and categories to the best columns in your file. |
| **Build charts yourself** | Open the chart panel, pick a chart type, what to group by and what to measure. No formulas. |
| **Ask AI** | Describe what you want: *"monthly revenue trend and revenue by region"*. See [AI assistant](ai-assistant.md). |

<img src="../assets/screenshots/product/chart-builder.webp" alt="The chart builder panel beside the dashboard canvas" width="100%">

The canvas is free-form: drag, resize and rearrange charts. Add dashboard-wide filters (including date ranges) or a filter on one chart. Undo and redo cover every change, including the ones the AI makes.

<img src="../assets/screenshots/product/dashboard.webp" alt="A finished SaaS revenue dashboard with KPI cards, filters and charts" width="100%">

## 4. Share it

Select **Share**, turn on **Anyone with the link can view** and copy the link. People who open it see a read-only dashboard, don't need an account, and can still use the filter cards to explore. Turn the switch off to stop sharing, or **Reset link** to revoke the old link and get a new one.

<table>
  <tr>
    <td width="50%"><img src="../assets/screenshots/product/share-dialog.webp" alt="The share dialog with link sharing on"></td>
    <td width="50%"><img src="../assets/screenshots/product/public-share.webp" alt="A shared dashboard opened from a public link"></td>
  </tr>
</table>

Or export it:

| Format | Use it for | Plan |
| --- | --- | --- |
| PNG | Slides, chat and email | Starter and up |
| PDF | Reports and printing | Starter and up |
| SVG | Sharp vector graphics for design tools | Starter and up |
| Power BI (`.pbix`) | Opening the data and charts in Power BI Desktop, ready to edit | Pro and Team |

## 5. Keep it going: reports and workspaces

- **Reports** freeze a dashboard for a month, a quarter, a year or a custom range. The numbers never move again, the AI can write the highlights, and the report exports as a PDF or shares as a link. Reports are unlimited on every plan.
- **Workspaces** collect dashboards and reports that belong together. One read-only link opens every item inside. Dashboards in a workspace stay **live**; reports keep their captured numbers.

<table>
  <tr>
    <td width="50%"><img src="../assets/screenshots/product/report-detail.webp" alt="A report with AI highlights, key figures and captured charts"></td>
    <td width="50%"><img src="../assets/screenshots/product/workspaces.webp" alt="The workspaces page"></td>
  </tr>
</table>

---

Next: the [feature tour](features.md), the [quickstart in the docs](https://vizlyra-docs.vercel.app/guide/getting-started/quickstart/), or watch the narrated walkthrough at [vizlyra.vercel.app/demo](https://vizlyra.vercel.app/demo).
