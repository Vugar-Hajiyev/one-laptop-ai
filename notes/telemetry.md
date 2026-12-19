[One Laptop AI](../README.md) / Reliability

# When the last good reading stops being good

A temperature of 58 °C looks reassuring. What if the sensor stopped updating ten seconds ago?

That question shaped the first Python component I built for this project. I need to know how recently a reading was produced before I use it to interpret a model run.

## What the monitor can see

| Source | Signal | Limitation |
| --- | --- | --- |
| psutil | CPU utilization, available physical memory and free disk space | A snapshot can miss a peak |
| HWiNFO shared memory | CPU temperatures, current throttling flags and optional package power | The adapter depends on a compatible sensor layout and fresh data |
| Simulator | Sequences of controlled sensor frames | Synthetic scenarios cannot establish real hardware behavior |

The combined report reads resources first and then requests a fresh sensor frame. Each source gets its own status. That lets a low-memory warning survive a separate sensor failure.

## Nine scenarios, three questions

| Question | Simulated scenarios |
| --- | --- |
| Does the policy distinguish levels of load? | Normal, warming, spike, sustained heat |
| Can a separate warning override a moderate temperature? | Active throttling |
| Can I trust the input? | Stale frame, missing source, disconnect, invalid field |

In one synthetic trace, a frame shows **72 °C** and an active throttling flag. The expected decision is **STOP**. A temperature-only rule would miss it. In another trace, the same frame appears several times. Its timestamp tells us the source has stopped advancing.

## What I still need to verify

The current report takes a single snapshot. It cannot supervise a full session or stop a process. A simulator can remember a previous warning across a sequence. Separate live snapshots have no such memory.

The next steps are to check the combined report, confirm continuous observation and then take a short CPU-only baseline. I’ll record first-token latency, generation speed, memory use and answer quality separately. No local inference results are available yet.

[Back to the project →](../README.md)
