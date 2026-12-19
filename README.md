# One Laptop AI

**Which parts of a data analyst’s day are worth sending to the cloud?**

![A laptop and a cloud exchanging a stream of blue dots](assets/local-and-cloud.png)

I want to know when a small model on my laptop can do useful work on its own, and when a second opinion from a cloud model earns its keep. My first question is simple. If I save money on API calls but spend longer fixing the answer, what did I actually save?

[Read a worked example](notes/return-rate.md) · [Explore the evaluation plan](notes/evaluation.md) · [See the telemetry design](notes/telemetry.md)

## A question you can check in a minute

> A shop had 80 orders and 15 returns. What percentage came back, and why?

Both answers below get the arithmetic right. Only one respects the limits of the data.

| Illustrative answer | Calculation | Evidence | Score |
| --- | ---: | ---: | ---: |
| “18.75%. The items were the wrong size.” | 60 | 0 | **60/100** |
| “18.75%. The counts alone can’t tell us why.” | 60 | 40 | **100/100** |

I wrote these examples to explain the scoring rule. **No model has been benchmarked yet.** The next [case study](notes/return-rate.md) shows how two different percentages can both be correct.

## What’s ready

| Area | Work so far | Next question |
| --- | --- | --- |
| Reliability | Python resource monitor, read-only sensor adapter and nine simulated scenarios | Can I tell a healthy reading from an outdated one? |
| Answer quality | 40 tasks across 10 categories with reference answers and scoring criteria | Which mistakes survive a quick human review? |
| Document search | 16 questions over 14 synthetic sections | Can the assistant find a rule and the exception on the next page? |
| Workflow design | Eight role descriptions and seven metric definitions | When should an assistant ask for clarification or request a second opinion? |

The combined telemetry report awaits regression checks. The model comparison, search index and task routing are planned experiments.

## Five field notes

| Part | Focus | Status |
| --- | --- | --- |
| 01 | [What would I pay a cloud model to do?](notes/evaluation.md) | Method ready |
| 02 | [What can one laptop handle?](notes/telemetry.md) | Monitor built, first inference pending |
| 03 | [Can I trust the analysis?](notes/return-rate.md) | Worked example ready, comparisons pending |
| 04 | Can document search find the exception? | Questions prepared |
| 05 | What stays local, what goes to the cloud, and what does it cost? | Planned |

I’ll publish the mistakes, correction time and costs alongside the results. This public portfolio contains selected design notes and synthetic examples. The implementation and raw logs stay private. I use OpenAI Codex for development and editing.
