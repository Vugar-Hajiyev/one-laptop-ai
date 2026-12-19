[One Laptop AI](../README.md) / Cost and productivity

# When does a cheaper answer save money?

Suppose a local draft cuts the API bill but takes longer to correct. I want to know how much extra work that creates before deciding which route to use.

## Three ways to handle one request

| Route | How it works | What I’ll watch for |
| --- | --- | --- |
| Local | A model on the laptop handles the task | Errors the reviewer has to correct |
| Cloud | A hosted model gets the same permitted input | Whether the additional cost improves the answer |
| Hybrid | A local draft gets a second opinion under a predefined rule | Extra requests, duplicated errors and review time |

For the hybrid route, the review rule must be fixed before the comparison. A failed completeness check might justify a second opinion. A missing business definition calls for clarification from the person who owns the metric. Only approved synthetic material can go to an external service.

## Follow the cost of one task

A single question can generate a first draft, a retry and a review. I record all three calls and charge the task once for human review. Otherwise, joining a task to three calls would accidentally triple the human time.

| Record | What it captures |
| --- | --- |
| Experiment | Model versions, task list, configuration and pricing basis |
| Task | Outcome, original score, elapsed time, review time, edits and energy if measurable |
| Call | Provider, model location, purpose, token counts, first-token latency and variable charge |

I’ve drafted this data model for SQLite. It has no experimental results yet.

## A worked example with invented prices

Imagine ten tasks with **$1.20 in usage charges** across all attempts. Six answers need no edits, two are usable after editing and two are rejected. Review and correction take 24 minutes in total.

| Question | Calculation | Answer |
| --- | --- | ---: |
| What did each assigned task cost in usage fees? | $1.20 / 10 | $0.12 |
| What did each answer accepted unchanged cost? | $1.20 / 6 | $0.20 |
| What did each usable answer cost in usage fees? | $1.20 / 8 | $0.15 |
| How much human work did each usable answer require? | 24 minutes / 8 | 3 minutes |

All attempts stay in the numerator, including failures. A route with zero usable answers has no defined cost per usable answer.

## How I’ll decide

Compare quality first, then show cash costs and human time side by side. Include electricity when measured, separate setup from repeat use and distinguish a fixed subscription from metered API spending. A lower token count may leave the monthly bill unchanged.

If a new machine is purchased specifically for this work, divide that extra investment by positive monthly savings to estimate the payback period. Vary task volume, review time, API prices and the fraction of requests escalated. If the result changes under a small change in assumptions, that uncertainty belongs in the recommendation.

[Back to the project →](../README.md)
