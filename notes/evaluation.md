[One Laptop AI](../README.md) / Evaluation

# What would I pay a cloud model to do?

My working hypothesis is that a local assistant can handle some first drafts while a cloud model can help review selected difficult cases. A second call is worth making only if it improves the outcome enough to justify the extra time and cost.

## Three ways to handle the same task

| Route | What happens | What could go wrong |
| --- | --- | --- |
| Local only | A small model answers on the laptop | A convincing answer misses an edge case |
| Cloud only | A selected hosted model gets the same permitted task | More expensive calls may add little value |
| Local first, selective review | A local draft goes for review when a predefined check fails and sharing is allowed | The review repeats a mistake or costs more than going directly to the cloud |

A missing data field calls for a question to the user. Sending the same incomplete evidence to another model cannot supply a missing fact. Only synthetic inputs approved for sharing belong in the comparison.

## What counts as a good answer?

The main suite has **40 tasks in 10 categories**. I reserved ten tasks for developing the setup and thirty for comparison. I’ll freeze the prompts, versions, tools, input data and scoring criteria before the comparison. If I tune on a held-out question, I’ll retire it from that comparison.

| Skill | Tasks | Example failure |
| --- | ---: | --- |
| SQL | 6 | Customers with zero payments disappear |
| Python | 5 | A function silently changes the input |
| Business analysis | 6 | A return rate uses the wrong denominator |
| Mathematics | 4 | Conversion rates get equal weights despite different traffic |
| Logic | 3 | A necessary condition is treated as sufficient |
| Language and editing | 3 | A rewrite changes the meaning |
| Instruction following | 3 | Extra prose breaks an exact format |
| Missing information | 3 | An answer assumes an unknown baseline |
| Source fidelity | 3 | A quotation has no source |
| Tables | 4 | A total omits rows with missing values |

Each task has weighted criteria worth 100 points. Average repeats for each task, then tasks within each category, then give categories equal weight. Report development and held-out results separately. Interrupted runs get coverage and partial scores only. Log unsupported claims even if they cost very few points.

## A separate check for document search

The retrieval exercise has 14 short synthetic sections and 16 questions. Thirteen have an answer in the permitted material. Three should lead to an explicit evidence gap.

Imagine a return policy with a general rule on page two and an exception on page three. The first three search results include the rule but miss the exception. **Hit@3 is 1** because at least one required section appeared. **Recall@3 is 50%** because only one of the two required sections appeared. Neither figure tells us whether the final answer cited the passages correctly. I’ll check that separately.

## The cost of a usable answer

| Measure | How I’ll report it |
| --- | --- |
| Quality | Rubric score, unsupported claims and share accepted without edits |
| Time | First token, full response and human correction time separately |
| Hardware | Peak memory and any loss of reliable telemetry |
| Usage | Billed input and output tokens, retries and review calls |
| Cost | Total usage charges for all attempts divided by accepted outcomes |

If an approach yields no accepted answers, cost per accepted answer is undefined. Fixed subscriptions, local setup time and electricity belong on separate lines. Reducing API calls may leave a monthly subscription unchanged. I’ll record model versions and access method so that chat products and metered API runs remain distinguishable.

**Current status** — the tasks and criteria are prepared. The comparisons and savings estimates are pending.

[Read the telemetry note →](telemetry.md)
