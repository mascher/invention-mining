---
name: inventions
description: Mine a software codebase for potentially patentable technical contributions and produce structured invention disclosure drafts for attorney review. Use this skill whenever the user wants to identify, surface, harvest, or document inventions, patentable subject matter, or distinctive technical contributions in a repository or codebase — including phrases like "what's patentable in this repo," "find inventions in my code," "patent mining," "invention harvesting," "draft an invention disclosure," or "scan this codebase for IP." Trigger even when the user does not say the word "patent" explicitly, as long as they are asking to find or document novel/distinctive technical aspects of code for IP purposes.
---

# Inventions — Codebase Invention Mining

## What this skill does

This skill helps a software team and their patent counsel find candidate inventions buried in a codebase and turn the strongest ones into structured **invention disclosure drafts** an attorney can work from. It works in three movements:

1. **Survey** the codebase and surface candidate technical contributions, scored on a consistent rubric.
2. **Interview** the user about the most promising candidates to capture the tacit knowledge that source code alone never reveals — what problem it solves, what was tried before, why the approach is non-trivial.
3. **Draft** an invention disclosure for each selected candidate, including clearly-labeled *claim angles* (framings for attorney review, not filed claims).

The output is a set of disclosure documents plus a machine-readable summary. These are **drafting aids for a patent attorney**, not legal advice and not a patentability opinion. See `references/posture.md` for the discipline this skill keeps around legal conclusions — read it before writing any output, because it governs the language used throughout.

## Operating posture (read this first)

This skill is **descriptive and structured, never conclusory.** It identifies and characterizes distinctive technical contributions; it does not rule on patentability, novelty over prior art, non-obviousness, or eligibility. Those are determinations for a registered patent attorney working with a prior-art search. The full set of rules — including the words to avoid, how to phrase findings, and the required disclaimer and confidentiality warning — lives in `references/posture.md`. Read it now if you have not already; it is short and it constrains the entire run.

A second principle governs how findings are framed: the **Abstraction Principle.** A disclosure focused on one specific implementation is narrow and easy to design around. Always characterize each finding at the level of the underlying technical approach while preserving a concrete code reference for support. The mechanics are in `references/abstraction.md`.

## Workflow

Work through the phases in order. Stop at the checkpoints and let the user steer — this is a collaboration with someone who knows the code (and often knows patents) far better than the codebase scan alone can reveal.

### Phase 0 — Locate and scope the codebase

Establish what you are analyzing before analyzing it.

- If the user is in a repository (a `.git` directory or obvious project root), use that. Otherwise ask for a path or a repository URL.
- Identify primary languages, the rough size (source-file count, excluding vendored/generated/test code), and the overall purpose of the system from READMEs, package manifests, and top-level structure.
- Report scope back to the user in a sentence or two and confirm before the deep scan. For large repositories (roughly >100 source files), say so and propose either a fast automatic pass over the highest-signal files or a guided pass where the user points you at the modules worth examining.

Follow the file-selection heuristics in `references/survey.md` so attention goes where inventions actually live (core algorithms, engines, schedulers, custom data structures, novel integrations) rather than boilerplate, config, or CRUD.

### Phase 1 — Survey and surface candidates

Read `references/survey.md` for the candidate categories, the scoring rubric, the reporting threshold, and the confidence explanation format. For each prioritized area, identify candidate technical contributions and score each on the four rubric dimensions. For each candidate, provide a confidence explanation with counter-case (see `survey.md`). Use `references/git-context.md` to enrich the analysis: run git blame for contributor attribution, mine commit messages for design context, and check disclosure timing signals.

Present the candidates that clear the threshold as a ranked shortlist, each with: a short descriptive title, the abstracted technical contribution, a concrete code reference (file and line range), the rubric scores, the confidence explanation, and a one-line note on why it stands out.

If the user provides a **known patent/invention list**, run comparison mode (see `survey.md` Comparison Mode section) and produce a delta report using `assets/delta-report-template.html`.

Do not draft disclosures yet. End this phase by asking the user which candidates to pursue — they may know that one is already public, already filed, or licensed in from elsewhere, and that knowledge should override any score.

### Phase 2 — Interview on selected candidates

For each candidate the user selects, check the interview triage gate (see `references/interview.md`). If the candidate's rubric total >= 10 AND confidence = "high", the interview may be skipped -- but always run the timing verification prompt. If the interview is skipped, disclosure sections 3, 4, 7, and 9 are populated from code analysis alone and prefixed with "[Interview not conducted -- verify with inventor]".

When the interview IS conducted: the code shows *what* was built; the interview captures *why it was hard and why the chosen approach is not the obvious one* — which is the heart of any disclosure. Read `references/interview.md` for the question structure (it runs in rounds: problem and prior approaches, the inventive step, then alternatives and boundaries). Keep it conversational and adaptive; skip questions the code or prior answers already settled. Capture the answers — they feed directly into the disclosure.

### Phase 3 — Draft the disclosure(s)

For each selected candidate, produce a disclosure document following the exact structure in `assets/disclosure-template.html`. Pull technical substance from the code, motivation and context from the interview, and abstraction from `references/abstraction.md`. The disclosure includes a **Claim Angles** section: method / system / computer-readable-medium framings of the inventive concept, explicitly labeled as angles for attorney review rather than claims. Keep the language descriptive per `references/posture.md`.

**Output format: HTML, not Markdown.** Read `assets/disclosure-template.html` before writing any disclosure. Every disclosure file must be a complete, self-contained HTML document (starting with `<!DOCTYPE html>`) that follows the template's structure and includes its inline CSS. Use `.html` file extensions. Do not write Markdown. The HTML format lets users open disclosures directly in a browser without any rendering tools.

**Diagrams.** For each disclosure, evaluate whether the invention would be better understood with visual diagrams. Include diagrams when they genuinely aid comprehension — do not force them in where prose is sufficient. The template uses [Mermaid.js](https://mermaid.js.org/) loaded via CDN; write diagram source in `<pre class="mermaid">` blocks inside a `<div class="diagram-container">`, with a `<p class="diagram-caption">` below each. The template contains HTML comments showing the exact markup pattern and where diagrams belong. Appropriate diagram types:

- **Flow diagram** (`flowchart TD` or `flowchart LR`): when the invention involves a multi-step process, decision logic, or algorithm. Place in Section 5 (How it works). Most disclosures will benefit from at least one flow diagram here.
- **System / architecture diagram** (`graph LR` or `graph TD`): when the invention operates within a larger system and its position or interactions matter. Place in Section 2 (Technical field and context).
- **Dataflow diagram** (`graph LR`): when the invention transforms, routes, or pipelines data. Place in Section 4 (The inventive concept) or Section 5 depending on whether it depicts the concept or the mechanism.
- **Sequence diagram** (`sequenceDiagram`): when the invention involves interactions between components over time. Place in Section 5.

Label each diagram with a numbered figure caption. Keep diagrams at the inventive-concept level per the Abstraction Principle — show the mechanism, not implementation-specific class names or function signatures.

Also emit one `inventions-summary.json` capturing the shortlist and scores in the schema given in `references/survey.md`, so the results can be tracked or imported later.

### Phase 4 — Deliver

Save the `.html` disclosure files and the summary JSON to the working directory (or wherever the user asks). Where the `present_files` tool is available, present the disclosure documents to the user. Close with the required disclaimer and the pre-disclosure/confidentiality reminder from `references/posture.md`, and a short suggested next-steps list (attorney review, prior-art search, capture of supporting evidence such as commits and benchmarks).

Similarly, if comparison mode produced a delta report, it must also be a complete HTML document following `assets/delta-report-template.html`. Same rule: `<!DOCTYPE html>`, inline CSS, `.html` extension, no Markdown.

## A note on confidentiality

Findings derived from source code can be sensitive, and premature public disclosure of an invention can jeopardize patent rights in many jurisdictions. Do not transmit code or findings to any external service. Keep all output local. Surface this to the user in the final delivery, as specified in `references/posture.md`.

## Reference files

- `references/posture.md` — Descriptive-not-conclusory rules, banned conclusory language, required disclaimer and confidentiality warning. **Read before producing any output.**
- `references/survey.md` — File selection heuristics, candidate categories, the four-dimension scoring rubric and threshold, confidence explanations with counter-cases, comparison mode, calibration notes, and the summary JSON schema.
- `references/abstraction.md` — The Abstraction Principle: how to characterize findings at the inventive-concept level while preserving enablement.
- `references/interview.md` — The round-based interview structure for capturing tacit inventive knowledge, and the interview triage gate (when to skip).
- `references/git-context.md` — Git blame attribution, commit-message context mining, and "Already public?" disclosure timing check.
- `references/config.md` — All tunable parameters (scoring thresholds, triage gate values, batch sizes, file selection signals) in one place. Update here when calibration data suggests changes.
- `assets/disclosure-template.html` — The exact disclosure document structure, including the Claim Angles section.
- `assets/delta-report-template.html` — The comparison mode output template: executive summary, confirmed/new/missed tables, calibration recommendations.
