# One Laptop AI

**Can a small model on my laptop handle the first draft of a data analysis?**

![A laptop and a cloud connected by a trail of light](assets/local-and-cloud.png)

While building workflows in Dify and n8n, I became curious about the step that sends a request to a model. What would change if I ran that step on my own laptop and asked a cloud model for a second opinion only on difficult tasks?

I’m comparing three approaches to the same work. A local model answers alone, a hosted model answers alone, or a local model drafts an answer and a hosted model reviews selected cases. I want to know **how often I can use the answer as it stands, how long corrections take and what each usable answer costs**.

> **Current stage** — I’ve built a Python monitor and prepared the evaluation tasks. The combined report still needs verification. The first model run and all cost comparisons are ahead.

## A small SQL problem that can fool a reviewer

Ask an assistant to count paid orders for **every** customer. Here is a miniature example with three fictional customers.

| Customer | Order history | Correct paid count |
| --- | --- | ---: |
| A | Two paid orders | 2 |
| B | One cancelled order | 0 |
| C | No orders | 0 |

A query that returns only A gets the total right. It also makes two customers disappear. Anyone using that report to find customers who have never paid would get the wrong list.

This is why I check the rows that should be present as well as the arithmetic. [See how I grade an answer →](notes/evaluation.md)

## Explore the project

| If you’re interested in… | Start here |
| --- | --- |
| **Data analysis** | [How the same 12 orders give return rates of 20% and 13.79%](notes/return-rate.md) |
| **Engineering** | [How the monitor handles a sensor that stops updating](notes/telemetry.md) |
| **Model quality** | [How I designed 40 tasks and a separate document search exercise](notes/evaluation.md) |
| **Cost and productivity** | [How I’ll account for retries, cloud calls and time spent correcting answers](notes/cost.md) |

The next step is a short CPU-only run. I’ll report which tasks each approach handles, where it fails and how much human review it needs.

---

This portfolio uses synthetic examples. The implementation, full task bank and raw logs stay private. I use OpenAI Codex for development and editing.
