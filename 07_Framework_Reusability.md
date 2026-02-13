# Framework Reusability: Applying the Structure to Other Deep-Tech Products

This document explains how the PRD, persona, customer journey, and competitive analysis structure can be reused for other deep-tech products by changing only the user and the workflow.

This turns product research into a repeatable system instead of a one-time document.

---

## What Stays the Same (The Analytical Skeleton)

### 1. PRD Structure

| Section | Role | Reusable pattern |
|--------|------|-------------------|
| **Problem Statement** | Frame the problem as workflow friction and cognitive load, not missing features. | “The capability exists, but configuring the tool and interpreting results still requires significant manual effort. The bottleneck is configuration trust and coordination, not raw capability.” |
| **Users** | 2–3 distinct user contexts. | Primary daily user, structured periodic user, and support/occasional user. All experience similar cognitive strain in different scenarios. |
| **Goals** | Outcome-oriented. | Reduce setup overhead → lower cognitive load → improve time to trusted insight → preserve expert control. |
| **Core enhancement areas** | Assist, don’t replace. | Intelligent setup, anomaly detection, raw ↔ interpreted data correlation, optional exploratory interface. |
| **Success metrics** | Measure workflow acceleration. | Time to first trusted output, reduction in configuration iterations, clarity, adoption, trust. |
| **Risks and trade-offs** | Automation boundaries. | Misconfiguration risk, false positives, loss of control, performance overhead. |
| **Strategic context** | Workflow philosophy comparison. | One competitor optimizes for speed, another for structured depth; both leave coordination burden on the user. |
| **Personal reflection** | Real user effort. | The work feels heavy because users must manually align multiple layers before real analysis begins. |

**What changes:** domain, tool, concrete examples.  
**What remains:** friction → trust → time-to-insight → control.

---

### 2. Customer Journey Structure

| Element | Role | Reusable pattern |
|--------|------|-------------------|
| **Start** | Clear trigger | Detecting a failure, anomaly, or unexpected behavior |
| **End** | Clear outcome | Fix validated and documented |
| **Phases** | Debug loop | Setup → configuration (main friction) → analysis → deep dive → fix → re-setup → validation |
| **Friction** | Time sinks | Finding the right configuration, repeated setup after changes |
| **Decision points** | User reasoning | Tool issue vs real issue, which hypothesis to test first |
| **Time breakdown** | Effort visibility | Configuration and repetition dominate |
| **Repetition** | Workflow cost | Re-running the same setup after every change |

**What changes:** domain terminology and specific actions.  
**What remains:** the shape of the debug/validation loop.

---

### 3. Persona Structure

| Section | Role | Reusable pattern |
|--------|------|-------------------|
| **Environment** | Work context | Lab/desk setup, primary and secondary tools, focused work blocks |
| **Goals** | What success means | Defensible root cause, speed without shortcuts, reusable output |
| **Behaviors** | How they interact with tools | Start conservatively, iterate, cross-check before trusting results |
| **Frustrations** | Workflow pain | Configuration overhead, context switching, uncertainty about correctness |
| **Successful session** | Outcome definition | More time reasoning, less time fighting the tool, high confidence in result |

**What changes:** the role and their toolchain.  
**What remains:** the behavioral pattern of expert users.

---

### 4. Competitive Analysis Structure

| Dimension | Reusable pattern |
|----------|-------------------|
| **Time to first useful output** | Speed to first view vs speed to trusted result |
| **Setup philosophy** | Progressive disclosure vs structured upfront configuration |
| **Post-setup workflow** | Exploratory navigation vs systematic filtering |
| **Depth of control** | Hidden power vs explicit control |
| **Target user optimization** | Explorers vs systematizers |
| **Strategic gap** | Configuration guidance, trust indicators, anomaly surfacing |

**What changes:** competitors and domain workflows.  
**What remains:** comparison through workflow, not feature lists.

---

## What You Change (User and Workflow)

Reuse means replacing the domain content while keeping the analytical lens.

### Current project
User: Hardware validation engineer  
Workflow: Detect bus issue → setup scope → configure decode → analyze → correlate → root cause → fix → re-setup → validate

### Example: Spectrum Analysis

User: RF / compliance engineer  
Workflow: Detect spur or mask violation → set frequency range and RBW → configure markers → analyze spectrum → correlate with design → root cause → fix → re-run → validate

The structure remains identical. Only the nouns and configuration parameters change.

---

## Why This Works for Deep-Tech Products

1. **The real bottleneck is cognitive load.** Tools are powerful; trust in configuration is the delay.
2. **Configuration trust is universal.** Users must reach a “tool is now reliable” state before real work starts.
3. **Experts need assistance, not automation replacement.**
4. **All debug workflows share the same loop:** detection → setup → configuration → analysis → fix → validation.
5. **Competitive advantage comes from workflow design**, not feature count.
6. **Personas are defined by behavior and environment**, not demographics.

---

## How to Apply This to a New Product

1. Define the user and the end-to-end workflow.
2. Map the journey and identify friction, decisions, time sinks, and repetition.
3. Build the persona from observed behavior in that workflow.
4. Write the PRD around cognitive load and time to trusted insight.
5. Compare competitors using workflow philosophy.
6. Keep the same document structure; replace only domain content.

---

## Strategic Takeaway

This framework converts deep-tech product analysis from a one-off case study into a reusable research system.

By keeping the structure constant and changing only the user and workflow:

- Insights become comparable across domains  
- Product opportunities become pattern-driven  
- Research time decreases while depth increases  

The output is no longer just documentation.  
It becomes a repeatable method for identifying workflow bottlenecks and designing AI-assisted expert tools.
