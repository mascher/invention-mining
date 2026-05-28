# The Interview

Source code shows *what* was built. It rarely shows *why the obvious approach was rejected*, *what was tried and failed*, or *what constraint forced the unusual design* — and that tacit knowledge is exactly what makes a disclosure defensible. The interview extracts it. Run it per selected candidate, conversationally, in three loose rounds. Adapt: skip anything the code or a prior answer already settled, and follow threads that open up. One question at a time reads better than a wall of them.

## Interview triage gate

The interview is valuable but not always necessary. For high-confidence candidates where code analysis alone clearly distinguishes the contribution, the interview can be skipped to avoid recreating the scheduling bottleneck this skill is trying to eliminate.

**Skip the interview when BOTH conditions are met:**
- Rubric total >= 10 (out of 13)
- Confidence advisory signal = "high" (see anchored definition in `survey.md`)

**Below either threshold**, flag "interview recommended" and ask the user whether to proceed with or without it.

**When the interview IS skipped:**
- Disclosure sections that normally draw from interview data (Sections 3, 4, 7, 9) are populated from code analysis alone.
- Each such section is prefixed with: **"[Interview not conducted -- verify with inventor]"** so the attorney knows which sections need inventor confirmation.
- **Timing verification (always, even on skip):** Before finalizing any skipped-interview candidate, prompt the user: "Before finalizing [candidate title], has this invention been publicly disclosed, shipped, demoed, or discussed outside of git (conference talks, blog posts, partner demos, open-source releases)? This is the most expensive mistake to miss." The interview's Round 3 normally catches external disclosures; this prompt replaces that safety net.

**This threshold is provisional.** Track the false-skip rate (disclosures where skipped interview led to attorney rework) in the Calibration Notes section of `survey.md`. If false-skips are frequent, lower the threshold or tighten the confidence anchor. Tunable values are in `references/config.md`.

## Before you start

Briefly state, for the candidate, your current understanding: the abstracted contribution and the concrete code reference. This gives the user something to correct, which is faster and more accurate than asking them to explain from a blank page. Misreadings of the code surface immediately here.

## Round 1 — Problem and prior approaches

Establish the technical problem and the landscape the inventors were working against.

- What specific problem does this solve? What breaks or underperforms without it?
- How is this normally done — what's the standard or textbook approach, or what do common libraries do?
- Did you try the standard approach first? What happened — what made it inadequate (performance, scale, correctness, cost, a constraint)?
- Were there other approaches you considered and rejected, and why?

## Round 2 — The inventive step

Pin down what is actually different and why it is not the obvious move.

- In one or two sentences: what is the key idea that makes this work?
- What's the part a competent engineer in this area would *not* immediately think of? Where's the non-trivial leap?
- What's the mechanism — walk through how it actually produces the result, step by step.
- Is there a specific combination of elements that matters? (Sometimes the contribution is the combination, not any single piece.)
- What's the measurable benefit, and how do you know — benchmarks, production metrics, before/after?

## Round 3 — Alternatives and boundaries

Map the contribution's edges. This feeds claim scope and the alternatives section.

- Could this be implemented in a meaningfully different way and still achieve the same thing? How?
- What could you swap out without losing the essence? What is load-bearing versus incidental?
- Where does it stop working — what are the limits, assumptions, or required conditions?
- Are you aware of anyone else doing something similar — products, papers, patents? (Capture awareness only; assessing prior art is for counsel.)
- Has any of this been disclosed publicly, shipped, or open-sourced, and when? (Timing can matter a great deal; flag it for the attorney.)

## Capturing answers

Record the substance, not a transcript. The disclosure's Problems-Solved, Inventive-Concept, How-It-Works, Alternatives, and Prior-Art-Awareness sections draw directly from these three rounds. If an answer reveals the candidate is weaker than the score suggested (e.g., it's the standard approach after all) or already public, say so plainly and let the user decide whether to continue — honest triage is part of the job.
