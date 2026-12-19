[One Laptop AI](../README.md) / Engineering

# How fresh is a temperature reading?

A sensor reports 58 °C. Four seconds later it still reports 58 °C. Did the temperature stay constant, or did the sensor stop updating?

A temperature alone cannot answer that question. The monitor keeps the time the sensor produced the reading and the time the software checked it.

## Follow one sample

The Python monitor reads the machine once and prints a report. It collects resource data first and then reads one thermal frame. Those readings are close in time, though they are taken sequentially.

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1. Read resources | psutil samples CPU use over half a second, then reads disk space and available physical memory | A disk read failure should leave a valid memory warning intact |
| 2. Read sensors | A Windows adapter reads the existing HWiNFO shared memory in read-only mode | The monitor needs no screen scraping or changes to sensor settings |
| 3. Validate the frame | Check structure, sensor labels, types, units, required fields and timestamps | Missing data must stay visibly missing |
| 4. Apply the policy | Evaluate the hottest CPU reading, current throttling flags and available memory | Independent evidence can justify stopping a workload |
| 5. Report | Print source status, decision, reasons and missing data | The operator can see both the advice and the evidence behind it |

### Three separate decisions

**Can I trust the reading?** A fresh, valid sample can be used. An old one is marked stale. Malformed data and an unavailable source get different diagnoses.

**What does the evidence say?** The thermal decision uses the highest of three readings, including the hottest core, and checks current core and package throttling flags. A single active flag is enough to issue STOP under this experiment’s policy.

**Can another process start?** Model launch remains blocked. The monitor advises the operator and has no control over running processes.

## Why a simulator helps

I can describe a sensor failure precisely without heating a physical machine. The simulator advances a virtual clock. The following hand trace describes the expected behavior of the stale-reading scenario.

| Poll time | Source time | Reported temperature | Age | Expected behavior |
| ---: | ---: | ---: | ---: | --- |
| 0 s | 0 s | 58 °C | 0 s | Accept the first frame |
| 2 s | 0 s | 58 °C | 2 s | Same frame, still within the age limit |
| 4 s | 0 s | 58 °C | 4 s | Reject the stale frame and retain STOP for this session |

The simulator’s age limit is three seconds. An identical reading can still be perfectly fresh if its source timestamp advances. Reading an old frame twice adds no evidence that the hardware stayed at that temperature.

All nine scenarios fit into three groups. Normal load, warming, a spike and sustained heat exercise the temperature policy. Active throttling exercises an independent warning. Stale, missing, disconnected and invalid inputs exercise data quality.

## Technical details

<details>
<summary>How does the adapter read a consistent frame?</summary>

HWiNFO publishes binary sensor records in a named shared-memory region on Windows. The reader checks the header, layout, record lengths and sensor references. It compares two copies of the data and retries a changing frame up to a total of three attempts. Matching copies reduce the risk of catching a partial update. They cannot guarantee an atomic read.

The current CPU profile expects individual flags for four cores. A different sensor layout needs a reviewed profile. A schema validator rejects unknown fields, non-finite numbers and incorrect flag types.

</details>

<details>
<summary>Why use two clocks?</summary>

The source timestamp and the system clock give the age of a frame. A monotonic clock measures how long the read took. The reader compares elapsed time on the two clocks to catch clock changes. It checks duration after the call returns, so it cannot interrupt a blocked call.

</details>

## Limits of the current version

The simulator remembers earlier frames. A live snapshot has no such history. It can flag current throttling or low memory, but it cannot establish sustained heat, measure a peak between samples or supervise a complete inference session. Continuous observation and a verified stop procedure are prerequisites for the first run.

[Next · How answers will be evaluated →](evaluation.md)
