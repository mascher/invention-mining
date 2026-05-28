# Delta Report -- {Codebase Name}

> Comparison of skill-identified candidates against a known patent/invention list. Prepared as a decision aid for IP leadership. See disclaimer at the end.

**Report date:** {ISO date}
**Codebase:** {repo path or URL}
**Known list source:** {description of where the known list came from}
**Known list size:** {N} items

---

## Executive Summary

- **Candidates identified by skill:** {N} (scoring >= threshold)
- **Confirmed matches:** {N} (skill found what you already knew)
- **New discoveries:** {N} (skill found candidates not in the known list)
- **Missed items:** {N} (in the known list but not found by the skill)
- **Delta score:** {N}% ({delta_score explanation}: of all valid discoveries, {N}% were previously unknown)

{1-2 sentence headline finding, e.g., "The skill confirmed 9 of 12 known inventions and surfaced 4 additional candidates the committee had not identified."}

## Methodology

- **Files analyzed:** {N} of {total} source files
- **Files skipped:** {N} (exclusion reasons: {vendored, generated, test, etc.})
- **Scan mode:** {fast | guided}
- **Primary languages:** {list}
- **Scoring threshold:** {N} (from `config.md`)
- **Matching approach:** Semantic comparison of candidate problem/solution/benefit triples against known-list item titles and descriptions, at the inventive-concept level.

## Confirmed Matches

Candidates the skill identified that match items in the known list. Validates the skill's recall.

| # | Candidate Title | Known Item | Rubric Score | Match Rationale |
|---|----------------|------------|-------------|-----------------|
| 1 | {candidate title} | {known item title} | {total}/13 | {1-2 sentence explanation of the semantic overlap} |

## New Discoveries

Candidates the skill identified that are **not in the known list**. These are the primary value: potential inventions the committee missed.

{For each new discovery, present a side-by-side summary:}

### {N}. {Candidate Title} (Score: {total}/13)

| | |
|---|---|
| **Category** | {algorithmic / architectural / data-structure / integration / model-pipeline} |
| **Code reference** | `{path/to/file.ext:line-range}` |
| **Problem** | {specific technical limitation} |
| **Solution** | {how the approach addresses it -- mechanism} |
| **Benefit** | {measurable advantage} |
| **Confidence** | {low / medium / high} |
| **Counter-case** | {strongest argument this is standard practice} |
| **Recommended next step** | {interview / draft disclosure / defer} |

{Repeat for each new discovery.}

## Missed Items

Items in the known list that the skill did **not** identify. Each includes a likely reason and suggested remediation.

| # | Known Item | Likely Reason | Suggested Remediation |
|---|-----------|---------------|----------------------|
| 1 | {known item title} | {not-in-repo / below-threshold / heuristic-skip / match-failure} | {specific suggestion, e.g., "Include repo X in next scan" or "Lower threshold to 7 for this category"} |

**Reason key:**
- `not-in-repo` -- The invention's code likely lives in a different repository than the one scanned.
- `below-threshold` -- The skill found related code but scored it below the reporting threshold.
- `heuristic-skip` -- File selection heuristics deprioritized or excluded the relevant files.
- `match-failure` -- The skill found a candidate that may correspond to this item but failed to match them.

## Calibration Recommendations

Based on this run, the following adjustments to the skill's configuration may improve future accuracy:

- {Specific recommendation with rationale, e.g., "Lower the reporting threshold from 8 to 7 for architectural candidates -- two known inventions scored 7 and were missed."}
- {Specific recommendation about file selection, e.g., "Add 'middleware/' to the high-priority directory signals -- one missed invention lived there."}

Record these observations in the Calibration Notes section of `survey.md` and apply parameter changes in `config.md`.

---

**Disclaimer.** This report compares an AI-assisted codebase analysis against a provided list of known inventions. It is not legal advice, and it is not a patentability, novelty, non-obviousness, eligibility, or freedom-to-operate opinion. Terms such as "distinctive" and "new discovery" are technical descriptors relative to the provided known list, not legal conclusions. A registered patent attorney should evaluate these materials, ideally together with a prior-art search, before any filing or disclosure decision.

**Confidentiality.** This report may contain sensitive technical detail derived from source code, and it reveals the relationship between a patent portfolio and a codebase. In many jurisdictions, public disclosure of an invention before filing can affect or forfeit patent rights. Keep this report confidential, share it only with counsel and authorized personnel, and consult your attorney before any public disclosure.
