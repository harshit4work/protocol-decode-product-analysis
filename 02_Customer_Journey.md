# Customer Journey — From Intermittent Failure to Verified Fix

*Protocol Decode Debugging Session*

In both Keysight and Tektronix demos, the longest phase happens before the first reliable decode appears on screen.  
This journey mirrors that behavior in a real validation workflow, where most of the elapsed time is spent making the decode trustworthy before actual debugging begins.

This directly impacts the most important metric in this workflow: **time to insight**.

---

## Initial Problem Detection

**Tuesday, 2:30 PM — Test failure observed**

During an automated validation run, a test case fails:

> I2C sensor read timeout after 3 retries

The device at address `0x48` stops responding intermittently.  
The failure is non-deterministic — sometimes it passes, sometimes it fails — which suggests a timing or signal-integrity issue rather than a complete bus failure.

**Decision point:**  
Investigate immediately or defer?

Because the sensor is part of a production validation suite, the engineer moves to protocol debug.

---

## Phase 1: Physical Setup and First Capture

**2:35 PM — Probe connection**

Channels:
- CH1 → SCL  
- CH2 → SDA  

### Setup friction: finding the right bus

The board contains multiple I²C buses.

The engineer:
- checks the schematic  
- identifies the correct bus  
- locates test points  

This takes ~5 minutes of context switching before the tool becomes useful.

**2:40 PM — Baseline capture**

Idle traffic is captured to verify:
- logic levels  
- noise  
- signal presence  

At this stage the oscilloscope shows only waveforms — no protocol meaning.

**Decision point:**  
Trigger immediately or observe traffic first?

Continuous capture is chosen to understand system behavior.

---

## Phase 2: Protocol Decode Configuration (Trust-Building Phase)

**2:45 PM — Decode menu opened**

I²C decode is selected.

### Major setup friction

The engineer must define:

- clock source  
- data source  
- threshold  
- bit rate  
- address mode  

The key issue is **interdependence with uncertainty**.

The exact clock frequency is unknown.

Options:
1. Manual measurement  
2. Automatic measurement  
3. Estimate from standard values  

The engineer measures ~95 kHz and configures 100 kHz.

**2:50 PM — First decode**

Output shows:
- NACKs  
- incomplete frames  
- garbled data  

**Critical decision point:**  
Is this a system bug or a decode configuration error?

The engineer assumes configuration error and begins iteration.

---

### Configuration Iteration Loop

**Iteration 1**
- Threshold adjusted  
- Bit rate refined  
- Re-capture  
- Re-decode  

Partial improvement.

**Iteration 2**
- I²C address trigger added  
- Trigger position configured  

**3:05 PM — First trustworthy decode**

Transactions to `0x48` are now clearly visible.

> ~20 minutes spent before actual debugging begins.

### Product insight

This phase is not analysis.  
It is **trust-building**.

---

## Phase 3: Pattern Recognition and Hypothesis Formation

**3:10 PM — Decode table inspection**

Observed pattern:

- Writes → ACK  
- Reads → NACK  

This pattern is discovered manually by scrolling through the decode table.

**3:15 PM — Waveform correlation**

The engineer:
- selects a failed transaction  
- zooms into the waveform  
- measures setup/hold timing  

Manual correlation between protocol and signal consumes significant time.

**3:20 PM — Hypothesis**

Possible causes:

- slow sensor response  
- weak pull-up  
- bus capacitance  

Signal integrity becomes the next focus.

---

## Phase 4: Deep Signal Integrity Analysis

**3:25 PM — Rise time measurement**

SDA rise time:
- Writes → ~1.8 µs  
- Reads → ~2.5 µs  

Timing margin is violated.

Screenshots and measurements are manually documented.

**3:35 PM — Root cause**

Weak pull-up combined with bus capacitance causes slow rise during read cycles.

**Decision:** hardware fix  
Change pull-up from **4.7 kΩ → 2.2 kΩ**

---

## Phase 5: Fix Implementation and Validation

**4:00 PM — Hardware modification**

Pull-up resistor changed.

**4:10 PM — Return to oscilloscope**

### Repeated workflow

Even with saved setup, the engineer must:

- verify probes  
- re-enable decode  
- confirm trigger  
- re-capture  

Trust must be rebuilt.

**4:20 PM — Validation**

Results:

- Reads → ACK  
- Valid data  
- Rise time → ~1.5 µs  
- Timing margins within spec  

Automated test passes consistently.

---

## Time-to-Insight Breakdown

**Total session: ~2 hours**

| Activity | Time |
|-----------|------|
Physical setup | 10 min  
Decode configuration & iteration | 35 min  
Manual analysis & correlation | 60 min  
Root-cause reasoning | 30 min  
Revalidation setup | 15 min  
Documentation | 20 min  

### Key observation

Less than one third of the session is spent on actual engineering reasoning.

---

## Core Friction Points

1. Configuration with low confidence  
2. Manual waveform–protocol correlation  
3. User-driven pattern detection  
4. Repeated setup for validation  

---

## Decision Points Where Guidance Would Reduce Time

- Is decode wrong or is the device failing?  
- Is this anomaly worth investigating?  
- Which hypothesis should be tested first?  
- Is validation sufficient to close the bug?  

---

## What This Journey Reveals

The tool is powerful, but most of the session is spent getting the output into a state the engineer can trust.

Engineers continuously move between:

- configuration  
- waveform physics  
- protocol interpretation  
- documentation  

This coordination cost dominates the workflow.

---

## Final Product Insight

This shows the bottleneck is **configuration confidence, not data analysis**.

Reducing the setup-to-trust gap is the single biggest opportunity for an AI-assisted protocol decoding experience.
