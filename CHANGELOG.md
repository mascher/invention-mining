# Changelog

All notable changes to this skill are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/).

## [0.2.1] -- 2026-05-29

### Changed
- **Output format switched to HTML.** Disclosure documents and delta reports are now generated as self-contained HTML files (with inline CSS) instead of Markdown, for easier viewing in a browser. Templates renamed from `.md` to `.html`.

## [0.2.0] -- 2026-05-28

### Added
- **Comparison mode** in `survey.md`: diff skill output against a known patent/invention list. Produces three buckets (Confirmed, New, Missed) with match rationales and a delta score. Input validation checks for title-only items.
- **Delta report template** (`assets/delta-report-template.html`): presentable output for IP leadership with executive summary, side-by-side new discovery layout, missed item remediation, and calibration recommendations.
- **Interview triage gate** in `interview.md`: skip interview when rubric total >= 10 AND confidence = "high". Skipped sections prefixed with "[Interview not conducted -- verify with inventor]". Timing verification prompt always fires on skip.
- **Confidence system overhaul** in `survey.md`: anchored definitions for low/medium/high confidence, per-dimension explanations with counter-cases (steelman the opposing view), and a format spec.
- **Git context mining** (`references/git-context.md`): git blame inventor attribution, commit-message context mining for design rationale, and "Already public?" disclosure timing check scanning git history for release signals.
- **Configuration file** (`references/config.md`): all tunable parameters (scoring threshold, triage gate, batch size, file selection signals) in one place for calibration.
- **Calibration Notes** section in `survey.md`: structured format for capturing observations and adjustments across runs.
- **Summary JSON enhancement**: comparison object with confirmed/new/missed arrays, delta_score (null on 0/0), and confidence_explanation per candidate.
- **TODOS.md**: deferred items (batch mode, multi-language scoring) with phase dependencies.
- Delta report output patterns added to `.gitignore` for security.

### Changed
- Survey phase now includes confidence explanations with counter-cases for every candidate.
- Interview phase checks triage gate before conducting interview; timing verification prompt replaces interview Round 3 for skipped candidates.
- SKILL.md updated to reference all new files and describe comparison mode and triage gate in workflow.
- README updated to describe v0.2 features and new file layout.

## [0.1.0] -- 2026-05-28

Initial draft.

### Added
- Four-phase workflow (survey → interview → draft → deliver) in `SKILL.md`.
- Descriptive-not-conclusory operating posture with banned legal-verdict language and required disclaimer/confidentiality warning (`references/posture.md`).
- Abstraction Principle for characterizing findings at the inventive-concept level while preserving a concrete code reference (`references/abstraction.md`).
- File-selection heuristics, four-dimension scoring rubric (0–13, threshold ≥8), advisory signals, and summary JSON schema (`references/survey.md`).
- Round-based interview structure for capturing tacit inventive knowledge (`references/interview.md`).
- Ten-section invention disclosure template with a labeled "claim angles" section for attorney review (`assets/disclosure-template.md`).

### Notes
- Not yet evaluated against a test set. Rubric weights, interview depth, and posture language are expected to change after first runs against real repositories.
