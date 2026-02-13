# User Persona — Hardware Validation Engineer

*Protocol Decode Power User in R&D / Compliance Lab*

---

## Environment

**Lab setup**

- Shared validation lab with oscilloscopes on rolling carts, DUTs in various bring-up stages, probe racks, and whiteboards filled with failure matrices and timing diagrams.
- Works in focused 2–4 hour debug blocks to avoid interruptions, because protocol investigation requires sustained context.
- Usually handling multiple investigations in parallel: one active on the oscilloscope, one being documented, and one queued from automated test results.

**Toolchain**

- Primary oscilloscope used daily for protocol debug; a secondary scope is used when specific decoding or measurement capabilities are needed.
- Automated validation runs through LabVIEW or similar frameworks.
- Results tracked in Excel or internal dashboards.
- Bug tracking system used for root-cause reporting and fix validation.
- Datasheets, schematics, and internal design documentation always open alongside the scope.

**When protocol decode is used**

Protocol decode is not the starting point for every issue.  
It is used when a failure must be explained at the transaction level — not just detected.

---

## Goals

**Reach root cause, not symptom**

- Convert an intermittent failure into a reproducible and explainable mechanism.
- Deliver a fix recommendation that design can act on: timing margin, pull-up value, firmware behavior, or signal integrity change.

**Make results defensible**

- Capture waveform + decode + measurements as evidence.
- Ensure before/after comparison when validating a fix.
- Maintain traceability for compliance, regression, and field issues.

**Reduce time to insight without sacrificing confidence**

- Move quickly from capture → trustworthy decode → analysis.
- Avoid spending the majority of the session proving the tool is configured correctly.

**Enable reuse**

- Save known-good setups.
- Reuse trigger strategies.
- Leave behind documentation so the same failure is not rediscovered later.

---

## Behaviors

**How decode is approached**

- Starts with a minimal configuration and validates it visually before trusting the decode.
- Cross-checks decode output against waveform edges for confirmation.
- Uses a mental checklist when decode looks incorrect:
  1. Threshold  
  2. Bit rate  
  3. Channel mapping  

**Workflow navigation**

- Keeps waveform, decode table, and measurements visible simultaneously.
- Moves repeatedly between protocol view and signal integrity view.
- Takes screenshots during analysis to preserve context and avoid rework.

**Decision pattern**

- First assumes configuration error, not system failure.
- Only treats protocol anomalies as real after configuration confidence is established.
- Searches for behavioral patterns across time, reset cycles, load conditions, or temperature.

**Under time pressure**

- Prioritizes finding the root cause that unblocks design.
- Documentation may lag, which creates future rework.

---

## Frustrations

**Configuration without confidence**

- Knows what the bus is and roughly how it operates, but still must manually define multiple parameters.
- No clear indication from the system that the decode is trustworthy.
- Repeats the same validation steps at the start of every session.

**Context switching**

- Oscilloscope → screenshots → bug tracker → datasheet → back to scope.
- Each switch breaks analytical flow.

**Trust gap in decode output**

- When output looks wrong, time is spent proving whether the tool or the system is at fault.
- In low-confidence situations, falls back to manual timing measurements.

**Repetitive setup for validation**

- After implementing a fix, the same decode setup must be re-verified before comparison can begin.

**Speed vs. correctness tension**

- Pressure to move fast.
- Long-term cost if root cause is not fully proven.

---

## What Defines a Successful Debugging Session

**Technical outcome**

- A clear and reproducible root cause.
- A fix that can be validated under the same conditions as the failure.
- Measurable before/after improvement.

**Confidence**

- Decode is trusted early in the session.
- Decisions are based on analysis, not on tool verification.

**Time distribution**

Success is when:

- Most time is spent on hypothesis and reasoning.
- Minimal time is spent on configuration and reconfiguration.

**Knowledge capture**

- Evidence is documented once and does not need to be recreated later.
- Setup can be reused without repeating the trust-building phase.

**Emotional signal**

The engineer leaves the lab feeling that:

- the tool accelerated understanding,
- not that it had to be managed before real work could begin.

---

## Product-Relevant Insight

The defining need is not more decoding capability.

It is reducing the time required to reach a **trustworthy starting point for analysis**.

Time to insight is driven by configuration confidence.

---

This persona is based on repeated behaviors observed in oscilloscope demo workflows, where users validate setup before trusting results.
