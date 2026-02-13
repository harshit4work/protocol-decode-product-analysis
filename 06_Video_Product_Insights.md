# Video Product Insights — Oscilloscope Protocol Decode Demos

*Workflow observations from two demo sessions*

---

## Demo sources reviewed

Keysight: https://www.youtube.com/watch?v=oUX3HUT_tX8  
Tektronix: https://www.youtube.com/watch?v=pu_9AzXorto

---

## Summary

These observations focus on **workflow structure and product behavior**, not on how to operate the tools.

Comparison dimensions:

- Navigation depth  
- Decode initialization  
- Time to meaningful output  
- How correctness is verified  
- Debugging flow after decode  

---

## 1. Navigation Depth

### Tektronix-style workflow

- Decode is accessed through a dedicated protocol entry in the main UI.
- Channel assignment is direct and visual.
- Advanced controls are available but not on the critical path.

**Product observation**

- Very short path to first decode.
- Power features require deeper navigation later.
- Optimized for rapid exploratory use.

---

### Keysight-style workflow

- Decode sits inside a structured bus/protocol configuration flow.
- Protocol definition, channels, electrical parameters, and trigger are part of one sequence.

**Product observation**

- More steps before decode appears.
- Configuration is more complete on first run.
- Optimized for “capture once, analyze systematically.”

---

### Workflow trade-off

- Shallow path → faster first output → more iteration later.
- Structured path → slower first output → fewer early corrections.

---

## 2. How Decode Is Initialized

### Tektronix-style

- Minimal required inputs.
- Strong reliance on auto-derived defaults.
- Decode can be enabled almost immediately.

**Behavioral impact**

- Encourages quick experimentation.
- Users validate correctness after seeing output.

---

### Keysight-style

- Sequential configuration before decode runs.
- Less aggressive auto-fill.
- Trigger and decode are initialized together.

**Behavioral impact**

- Users think through setup before viewing results.
- First decode is more likely to be plausible.

---

### Product observation

Both workflows still require the user to:

- know the protocol
- assign channels
- determine bit rate or equivalent timing

No demo showed automatic protocol and parameter inference from the waveform.

---

## 3. Time to Meaningful Output

### Tektronix-style

- Decode appears quickly.
- Output may initially contain visible errors.

Meaningful = **“protocol data is visible.”**

Trust is established later through manual verification.

---

### Keysight-style

- Decode appears after capture and setup.
- First output is cleaner and closer to correct.

Meaningful = **“protocol data is usable.”**

---

### Critical workflow insight

Keysight reaches a readable decode faster using Auto Setup, which reduces early cognitive load.  
Tektronix makes configuration more explicit, which increases control but delays time to insight.

---

## 4. How Users Verify Correctness

Observed in both demos:

- First decode is never trusted immediately.
- Verification is manual.

### Common verification loop

1. Select decode event  
2. Inspect waveform alignment  
3. Adjust parameters if needed  
4. Re-run decode  

### Product gap

Neither tool:

- indicates decode confidence
- suggests parameter corrections
- flags likely misconfiguration

Correctness is entirely user-proven.

---

## 5. Debugging Flow After Decode

Once decode is trusted, both workflows converge:

- Scan decode table for anomalies
- Correlate with waveform
- Form hypothesis
- Take measurements
- Capture documentation

---

### Tektronix-style debugging behavior

- Fast movement between decode and waveform
- Visually driven exploration
- Scroll-and-spot workflow

Best for:

- understanding a specific failing interaction
- exploratory debugging

---

### Keysight-style debugging behavior

- Use of search and filtering to isolate patterns
- Clear separation between capture and analysis phases

Best for:

- compliance
- repeated failure analysis
- statistical behavior

---

### Product observation

Anomaly detection is manual in both workflows.

No automatic surfacing of:

- repeated NACKs
- timing violations
- protocol-level inconsistencies

---

## Cross-cutting Workflow Insights

### 1. Configuration trust is the primary bottleneck

The longest phase in both demos occurs **before the user relies on the decode**.

Time is spent proving the setup is correct, not analyzing the system.

---

### 2. Time to insight is not time to first decode

There are two different milestones:

- First visible decode
- First trusted decode

The second defines real productivity.

---

### 3. Both workflows assume protocol expertise

Users must already know:

- what they are looking at
- how it should behave

The tool does not infer intent.

---

### 4. Post-decode intelligence is missing

The tools show data.

Users must:

- find the anomaly
- interpret it
- connect it to the physical signal

---

## PM Insight — Core Product Opportunity

The real product opportunity is **AI-guided setup that removes protocol selection and threshold decisions**.

The highest-impact improvements are:

- automatic protocol and timing inference
- decode confidence indicators
- guided correction when configuration is likely wrong
- automatic anomaly detection linked to waveform regions

This directly reduces **time to trusted decode**, which is the dominant factor in time to insight.

---

## Conclusion

The two demos represent different philosophies:

- Rapid exploratory decode
- Structured, systematic decode

But both share the same bottleneck:

**Users must manually reach configuration confidence before real debugging begins.**

---
