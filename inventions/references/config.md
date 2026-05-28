# Configuration -- Tunable Parameters

All tunable parameters for the invention mining skill, collected in one place. When calibration data suggests an adjustment, update the value here and record the rationale in the Calibration Notes section of `survey.md`.

## Scoring

| Parameter | Current Value | Description | Defined in |
|-----------|--------------|-------------|------------|
| Reporting threshold | >= 8 (out of 13) | Minimum total rubric score to include a candidate in the shortlist | `survey.md` |
| Distinctiveness range | 0-4 | How far the approach departs from standard practice | `survey.md` |
| Sophistication range | 0-3 | Engineering depth and elegance | `survey.md` |
| System impact range | 0-3 | Reach within the system | `survey.md` |
| Frame shift range | 0-3 | Whether it reframes the problem | `survey.md` |

## Interview Triage

| Parameter | Current Value | Description | Defined in |
|-----------|--------------|-------------|------------|
| Skip threshold (score) | >= 10 (out of 13) | Minimum rubric total to consider skipping interview | `interview.md` |
| Skip threshold (confidence) | high | Required confidence level to skip interview | `interview.md` |
| Both required? | Yes (AND) | Both conditions must be met to skip | `interview.md` |

## Comparison Mode

| Parameter | Current Value | Description | Defined in |
|-----------|--------------|-------------|------------|
| Batch size | ~15 items per turn | Known-list items compared per prompt turn | `survey.md` |
| Large portfolio threshold | > 30 items | When to batch or request a subset | `survey.md` |
| delta_score null behavior | null when 0/0 | Value when both confirmed and new are empty | `survey.md` |

## File Selection

| Parameter | Current Value | Description | Defined in |
|-----------|--------------|-------------|------------|
| Large repo threshold | > 100 source files | When to offer fast/guided mode choice | `survey.md` |
| Fast pass file count | ~20 files | Top files to analyze in fast mode | `survey.md` |
| Sweet spot file size | 50-500 lines | File size range most likely to contain focused logic | `survey.md` |

### High-priority signals

These directory and filename patterns trigger higher analysis priority:

**Directory names:** `internal/`, `core/`, `engine/`, `lib/`, `kernel/`

**File name keywords:** `engine`, `core`, `algorithm`, `optimizer`, `scheduler`, `planner`, `cache`, `index`, `solver`, `pipeline`

## Notes

- All thresholds are provisional defaults based on initial design. Adjust based on calibration data from real runs.
- When changing a value, update both this file and the Calibration Notes in `survey.md` (with date, rationale, and old/new values).
- The interview triage threshold is particularly sensitive. Track the false-skip rate (disclosures where skipped interview led to attorney rework) before lowering the score threshold or loosening the confidence requirement.
