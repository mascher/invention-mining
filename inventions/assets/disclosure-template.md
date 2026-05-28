# Invention Disclosure (Draft) — {Invention Title}

> Draft prepared as an attorney-drafting aid. Descriptive, not a legal opinion. See disclaimer at the end.

**Disclosure ID:** {kebab-id}
**Date:** {ISO date}
**Codebase:** {repo path or URL}
**Primary code reference:** {path/to/file.ext:line-range}
**Contributors (if known):** {names / from git history — confirm with user}

---

## 1. Summary

Two to four sentences, understandable by a technical manager. What is the contribution, what problem does it address, and what is the resulting advantage. State the contribution at the inventive-concept level (see the abstraction guidance), not as "we used library X."

## 2. Technical field and context

The domain and the system environment in which this operates. What the surrounding system does, and where this contribution sits within it. Any constraints that shaped it (scale, latency, cost, hardware, regulatory, etc.).

## 3. Problem addressed

The specific technical limitation this overcomes. Describe the standard or prior approach and *why it was inadequate here* — drawn from interview Round 1. Be concrete about the failure mode (e.g., latency at p99, memory ceiling, correctness under concurrency), with numbers where available.

## 4. The inventive concept

The heart of the disclosure, from interview Round 2. State the key idea plainly, then explain why it is not the obvious approach — the non-trivial leap a competent engineer would not immediately reach for. If the contribution is a *combination* of elements, identify the combination and why it matters. Foreground the abstracted mechanism; keep the concrete code reference alongside as support.

## 5. How it works

A step-by-step technical description of the mechanism — enough that a person skilled in the area could understand and implement it. Language-agnostic where possible (describe the operation, not just the function call). Reference the concrete code (`file:line`) at each step so the description stays grounded and supports enablement. Include pseudocode and/or a diagram where it genuinely aids understanding; do not force them in where prose is clearer.

## 6. Advantages and evidence

The measurable benefits and how they are known — benchmarks, production metrics, before/after comparisons. Distinguish demonstrated results from expected ones.

## 7. Alternatives and variations

From interview Round 3. Other ways the same essential result could be achieved; which elements are load-bearing versus interchangeable; the boundaries and assumptions under which it operates. This maps the edges of the contribution.

## 8. Claim angles (for attorney review — NOT claims)

> The following are **framings of the inventive concept to assist counsel**, not patent claims and not legal conclusions about scope or patentability. A registered patent attorney determines actual claim scope, ideally after a prior-art search.

- **Method angle:** "A method for {…}, comprising {the key operations of the mechanism}…"
- **System angle:** "A system comprising {the key components}, configured to {function}…"
- **Computer-readable-medium angle:** "A non-transitory computer-readable medium storing instructions that, when executed, cause {the key operations}…"

For each angle, keep it at the inventive-concept level and note in brackets which elements appear essential versus optional, so counsel can see the genus/species shape.

## 9. Prior-art awareness (inventor-reported only)

Any similar products, papers, or patents the inventors are aware of, as reported in the interview. This is *awareness capture only* — it is not a prior-art search and not an assessment. Counsel performs the actual search and analysis.

## 10. Disclosure timing (flag for attorney)

Whether and when any aspect has been disclosed publicly, shipped, demonstrated, or open-sourced, with dates if known. Flagged because disclosure timing can materially affect patent rights; the attorney evaluates the consequence.

---

**Disclaimer.** This material identifies and describes a distinctive technical contribution in the analyzed codebase to assist preparation of an invention disclosure. It is not legal advice, and it is not a patentability, novelty, non-obviousness, eligibility, or freedom-to-operate opinion. Terms such as "distinctive" are technical descriptors, not legal conclusions. A registered patent attorney should evaluate this material, ideally together with a prior-art search, before any filing or disclosure decision.

**Confidentiality.** This document may contain sensitive technical detail derived from source code. In many jurisdictions, public disclosure of an invention before filing can affect or forfeit patent rights. Keep it confidential, share it only with counsel and authorized personnel, and consult your attorney before any public disclosure.
