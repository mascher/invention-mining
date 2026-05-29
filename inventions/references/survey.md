# Survey — Finding and Scoring Candidates

This phase reads the codebase, finds candidate technical contributions, and scores them so the user gets a ranked shortlist instead of an undifferentiated pile. The goal is recall on the *strong* candidates with enough precision that the shortlist is worth an attorney's attention.

## Where inventions live: file selection

Most files in a repository are not where the interesting contributions are. Spend attention accordingly.

**Include** source files in the project's primary language(s): e.g. `.go`, `.py`, `.ts`, `.js`, `.rs`, `.java`, `.cpp`, `.c`, `.rb`, `.swift`, `.kt`, `.scala`.

**Exclude** directories: `node_modules`, `vendor`, `.git`, `build`, `dist`, `target`, `__pycache__`, `.venv`, generated/codegen output.

**Exclude** patterns: test files (`*_test.*`, `*.spec.*`, `test_*`), minified bundles (`*.min.js`), generated files (`*.generated.*`, `*.pb.go`), migrations, lockfiles.

**Prioritize**:

| Priority | Characteristics |
| --- | --- |
| High | Custom algorithms, core engine/business logic, custom data structures, novel concurrency, distinctive integrations or protocols |
| Medium | Service layers, API handlers, non-trivial utilities, orchestration logic |
| Low | Config, constants, simple CRUD, thin wrappers, boilerplate |
| Skip | Tests, generated code, vendored deps |

**Signals of a high-priority file**: names containing `engine`, `core`, `algorithm`, `optimizer`, `scheduler`, `planner`, `cache`, `index`, `solver`, `pipeline`; location in `internal/`, `core/`, `engine/`, `lib/`, `kernel/`; larger files with real branching/complexity rather than long flat config. Files in the ~50–500 line range are often the sweet spot — large enough to contain real logic, small enough to be focused.

**Large repositories (>100 source files):** offer two modes. *Fast pass* — score files by the signals above and analyze the top ~20 automatically. *Guided pass* — categorize by module, present the candidate areas, and let the user choose. Default to the fast pass but make the choice explicit.

## Candidate categories

For each prioritized area, look for contributions in these families:

- **Algorithmic** — custom sorting/searching/optimization beyond stdlib, distinctive caching or eviction strategies, scheduling/queuing disciplines, graph or search variations, numerical methods.
- **Architectural** — unusual structural patterns or combinations, custom middleware/interceptor chains, distinctive control or data flow, novel decomposition of a hard problem.
- **Data-structure** — custom collections, specialized indexes or lookups, memory-efficient or cache-aware representations, lock-free/concurrent structures.
- **Integration / systems** — distinctive protocol or wire-format handling, custom serialization, performance-optimized I/O, unusual cross-system coordination, domain-specific compilation or transformation.
- **Model / data-pipeline** (where present) — distinctive feature engineering, training/inference orchestration, retrieval or ranking strategies, prompt/agent control structures.

For each candidate, capture the **problem / solution / benefit** triple: the specific technical limitation it addresses, *how* the approach addresses it (mechanism, not just outcome), and the measurable advantage that results. This triple is the spine of the later disclosure.

## Scoring rubric

Score each candidate on four dimensions. These measure *technical distinctiveness and significance* — explicitly not legal strength (see `posture.md`).

| Dimension | Range | Meaning |
| --- | --- | --- |
| **Distinctiveness** | 0–4 | How far it departs from standard library / common practice. 0 = stdlib usage; 2 = meaningful customization; 4 = genuinely unusual approach. |
| **Sophistication** | 0–3 | Engineering depth and elegance. 0 = straightforward; 3 = elegant solution to a genuinely hard problem. |
| **System impact** | 0–3 | Reach within the system. 0 = isolated utility; 3 = foundational to the architecture. |
| **Frame shift** | 0–3 | Whether it reframes the problem. 0 = solves within the usual paradigm; 3 = redefines the problem. |

**Total = 0–13. Report candidates scoring ≥ 8.** Below that, distinctiveness is usually in execution rather than architecture and is rarely worth disclosure effort — but mention if the user asks for a fuller list.

### Advisory signals (do not affect the threshold)

Alongside the score, note these as *advisory* context for prioritization, each low / medium / high:

- **Strategic value** — would this matter competitively if protected?
- **Detectability** — could use of this approach plausibly be observed from outside (product behavior, output) versus only from source? (Lower detectability weakens enforcement value — useful for the attorney to know early.)
- **Confidence** — how confident is the assessment that this is a distinctive contribution rather than well-executed standard practice? Anchored as follows:
  - **Low**: The contribution could plausibly be well-executed standard practice. The code alone is ambiguous — multiple competent engineers might reach the same design without a non-obvious insight. Interview is strongly recommended.
  - **Medium**: Probably distinctive, but some uncertainty remains. The approach differs from common patterns in identifiable ways, but it is not yet clear whether the difference is a deliberate design choice or an incidental one. Interview is recommended.
  - **High**: The code clearly distinguishes this contribution from standard practice with no plausible alternative explanation. The mechanism, combination, or framing would not be the first approach a competent engineer reaches for, and the code makes the reasoning visible. Interview may be skipped per the triage gate (see `interview.md`).

### Confidence explanation (per candidate)

For each candidate, provide a 1-2 sentence confidence explanation per scoring dimension plus one overall. Each explanation must include a **counter-case**: the strongest argument that the candidate is well-executed standard practice rather than a distinctive contribution. This prevents rationalization of the score and keeps the assessment honest.

Format:
```
Confidence: [low / medium / high]
  Distinctiveness (X/4): [1 sentence why this score] Counter-case: [strongest argument against]
  Sophistication (X/3): [1 sentence why] Counter-case: [strongest argument against]
  System impact (X/3): [1 sentence why] Counter-case: [strongest argument against]
  Frame shift (X/3): [1 sentence why] Counter-case: [strongest argument against]
  Overall: [1-2 sentences synthesizing the confidence level]
  Counter-case: [the single strongest argument that this is standard practice, not a distinctive contribution]
```

If the overall counter-case is compelling enough to shake confidence from high to medium, say so plainly. Honest triage serves the attorney better than an inflated shortlist.

## Comparison Mode

When the user provides a **known patent/invention list**, the skill runs its normal survey and then matches candidates against the known list. This produces a delta report showing what the skill confirmed, what it found that the committee missed, and what the committee found that the skill missed.

### Input validation

Before matching, check that each known-list item has **both** a title and a one-sentence description of the technical contribution. Titles alone (e.g., "Adaptive Cache Manager") are too generic for reliable semantic matching.

If any items are title-only, prompt the user:
> "I found [N] items in your known list that have titles but no descriptions. Semantic matching works much better with a one-sentence description of the technical contribution for each item. Would you like to add descriptions, or should I proceed with reduced matching accuracy?"

Proceed only after the user responds.

### Matching approach

For each candidate, compare its **problem / solution / benefit** triple against each known-list item's title and description. Use Claude's judgment to assess semantic overlap at the inventive-concept level (per `abstraction.md`), not exact string matching. Emit a match rationale for each match.

- Each candidate matches **at most one** known-list item (best fit).
- If a candidate partially overlaps multiple known items, match to the strongest overlap and note the partial match in the rationale.

### Batching for large portfolios

For known lists larger than ~30 items, batch the comparison step: compare candidates against the known list in groups of ~15 items per prompt turn to stay within context limits. Alternatively, the user can provide only the subset of the known list relevant to the scanned codebase.

### Output buckets

The comparison produces three buckets:

1. **Confirmed** — Skill found what you already knew. Each entry includes the candidate, the matching known-list item, and a match rationale explaining the overlap.
2. **New** — Skill found candidates not in the known list. These are the money bucket: potential inventions the committee missed.
3. **Missed** — In the known list but not found by the skill. Each missed item includes a **likely reason**:
   - `not-in-repo` — the invention's code is in a different repository
   - `below-threshold` — the skill found related code but scored it below the reporting threshold
   - `heuristic-skip` — file selection heuristics deprioritized or excluded the relevant files
   - `match-failure` — the skill found a candidate but failed to match it to this known item

   Each reason implies a different fix. Surfacing the attribution helps calibration.

### Delta score

`delta_score = len(new) / (len(confirmed) + len(new))` — the fraction of total valid discoveries that were previously unknown.

- A score of 0.25 means 1 in 4 inventions the skill found were new to the committee.
- **When both confirmed and new are empty** (zero candidates above threshold), `delta_score = null`. Null means "not computable" — distinct from 0.0, which would mean "all discoveries were already known."

The delta report is rendered using the template in `assets/delta-report-template.html`.

## Summary JSON schema

Emit `inventions-summary.json`:

```json
{
  "scan_metadata": {
    "repository": "path-or-url",
    "scan_date": "ISO-8601",
    "primary_languages": ["..."],
    "files_analyzed": 0,
    "files_skipped": 0,
    "mode": "fast | guided"
  },
  "candidates": [
    {
      "id": "kebab-case-id",
      "title": "Short descriptive title",
      "category": "algorithmic | architectural | data-structure | integration | model-pipeline",
      "abstract_contribution": "Inventive concept, one level above the implementation",
      "concrete_reference": "path/to/file.ext:120-180",
      "problem_solution_benefit": {
        "problem": "specific technical limitation",
        "solution": "how it is addressed (mechanism)",
        "benefit": "measurable advantage"
      },
      "score": {
        "distinctiveness": 0,
        "sophistication": 0,
        "system_impact": 0,
        "frame_shift": 0,
        "total": 0
      },
      "signals": {
        "strategic_value": "low | medium | high",
        "detectability": "low | medium | high",
        "confidence": "low | medium | high"
      },
      "confidence_explanation": {
        "distinctiveness": "rationale + counter-case",
        "sophistication": "rationale + counter-case",
        "system_impact": "rationale + counter-case",
        "frame_shift": "rationale + counter-case",
        "overall": "synthesis + strongest counter-case"
      },
      "selected_for_disclosure": false,
      "disclosure_file": null
    }
  ],
  "comparison": {
    "known_list_size": 0,
    "confirmed": [
      {
        "candidate_id": "kebab-id",
        "known_item_title": "...",
        "match_rationale": "..."
      }
    ],
    "new": [
      {
        "candidate_id": "kebab-id",
        "title": "...",
        "abstract_contribution": "..."
      }
    ],
    "missed": [
      {
        "known_item_title": "...",
        "likely_reason": "not-in-repo | below-threshold | heuristic-skip | match-failure"
      }
    ],
    "delta_score": null
  },
  "summary": {
    "total_candidates": 0,
    "selected": 0,
    "by_category": {}
  }
}
```

The `comparison` object is present only when comparison mode is used (the user provided a known list). When running in standard survey mode (no known list), omit the `comparison` key entirely. `delta_score` is `null` when both `confirmed` and `new` are empty (denominator is zero).

## Calibration Notes

This section grows over time as the skill is run against more codebases. After each run, capture observations and any adjustments made.

### Observations

Record after each run:
- **Date** and **codebase** (name or identifier, not the code itself)
- **What scored correctly** — candidates that the user or attorney confirmed were genuinely distinctive
- **What over-scored** — candidates the rubric scored high but turned out to be standard practice
- **What under-scored** — contributions the user identified as distinctive but the rubric missed or scored low
- **Comparison accuracy** (if comparison mode was used) — false matches, missed matches, and whether likely_reason attributions were correct

### Adjustments

When observations reveal systematic scoring issues, record the change:
- **What changed** — which parameter (threshold, dimension weight, confidence anchor, file heuristic)
- **Why** — the specific observation that motivated the change
- **Old value / new value**
- **Date**

Tunable parameters are listed in `references/config.md`. Update that file when making adjustments; record the rationale here.
