# AI assistant

The AI assistant answers questions about your data and builds charts for you. Open it with **Ask AI** in the top bar. It opens beside whatever you are working on and knows which file you are looking at.

<img src="../assets/screenshots/product/ai-panel.webp" alt="The AI assistant panel open beside a dashboard" width="100%">

## What you can ask

| You want to | Try |
| --- | --- |
| Build a whole dashboard | "Build the best dashboard for this data" or "Build a SaaS revenue dashboard with KPIs, a monthly trend and revenue by plan" |
| Add a chart | "Show the trend of sales over time" or "Compare price by city" |
| Change a chart | Point at a chart on the canvas: "make this a horizontal bar sorted by revenue" |
| Add a filter | "Add a filter for region" |
| Understand the data | "Which columns are most useful to chart?" |
| Pick a template | "Use a template that fits this file" |
| Explain a report | **Explain with AI** on a report writes the highlights from its frozen figures |

When you open the panel, it suggests prompts based on your columns.

## How it uses your data

```mermaid
sequenceDiagram
    participant You
    participant Vizlyra
    participant Model as AI model
    You->>Vizlyra: "Revenue by region, last 12 months"
    Vizlyra->>Model: Question + file profile (column names, types, summary stats, a few samples)
    Model-->>Vizlyra: Proposed chart spec
    Vizlyra->>Vizlyra: Validate against your real columns, compute on the server
    Vizlyra-->>You: Chart lands on the canvas (or an explanation of why it cannot)
```

- The assistant works from your file's **profile**: sheet names, column names, column types, summary statistics and a few sample values. It never receives your whole file.
- The numbers in every chart are **computed by Vizlyra on the server**, not by the model.
- Every proposed chart is **validated against your real columns** before it is added. If something cannot be built, the assistant tells you why instead of guessing.
- Changes the assistant makes can be undone like any other edit.
- Each request is routed to the model best suited to it, for fast replies (typically a second or two).

Vizlyra AI can make mistakes. Check the numbers that matter before you share a dashboard.

## Conversations

Every conversation is saved, named and searchable. Reopen one from the history icon in the panel, or from **Recent conversations** on Home.

## AI credits

Each assistant turn uses credits from your plan's monthly allowance. The top bar shows how many you have used this cycle, and **Settings > Usage** shows what they were spent on. When you run out, the assistant pauses until the next cycle; uploads, dashboards, sharing and exports keep working.

| Plan | AI credits per month (cloud) |
| --- | --- |
| Free | 30 |
| Starter | 100 |
| Pro | 300 |
| Team | 800 per user |

## Self-hosted: bring your own model

On a self-hosted server you choose the provider. Any OpenAI-compatible endpoint works, including Google Gemini, OpenAI, Anthropic and NVIDIA NIM, with your own key and your own credit limit per user. Without a provider, everything except Ask AI keeps working. See [Self-hosting](self-hosting.md#ai-provider) and the [AI provider guide](https://vizlyra-docs.vercel.app/self-hosting/ai-provider/).
