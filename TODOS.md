# TODOS

Items deferred from v0.2 CEO review (2026-05-28). Ordered by phase dependency.

## Phase 2

### Batch mode for multi-repo consolidated reporting
**Priority:** P2 | **Effort:** M (human ~2 weeks) / CC: S (~2 hours)
**Depends on:** v0.2 comparison mode shipped and calibrated

Run the survey across multiple repositories and produce a consolidated delta report. Large companies have IP spread across dozens of repos; running repo-by-repo doesn't scale. Context window management and cross-repo deduplication are the hard parts.

Deferred from v0.2 scope (D17): "Validate single-repo first."

## Phase 3

### Multi-language scoring guidance
**Priority:** P3 | **Effort:** S (human ~3 days) / CC: S (~30 min)
**Depends on:** Calibration data from real runs across multiple language ecosystems

Add language-specific scoring calibration notes. Scoring norms differ by language: a custom scheduler in Go is more distinctive than in Python (where libraries handle most scheduling). Needs evidence-based calibration, not guesswork.

Deferred from v0.2 scope (D18): "Let calibration data drive adjustments."
