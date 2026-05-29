# invention-mining

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that mines a software codebase for potentially patentable technical contributions and produces structured **invention disclosure drafts** for attorney review.

Point it at a repository and it will survey the code, surface candidate technical contributions on a consistent rubric, interview you about the strongest ones to capture the knowledge source code can't reveal, and draft an invention disclosure for each — including labeled *claim angles* to help counsel frame scope.

> **This is a drafting aid, not legal advice.** The skill is deliberately descriptive, never conclusory. It characterizes distinctive technical contributions; it does not opine on patentability, novelty, non-obviousness, eligibility, or freedom to operate. A registered patent attorney should evaluate the output, ideally alongside a prior-art search, before any filing or disclosure decision.

## What it does

Four phases, with checkpoints where you steer:

1. **Survey** — scopes the repo, prioritizes the files where inventions actually live (core engines, algorithms, custom data structures, distinctive integrations -- not boilerplate or tests), and scores candidates on a four-dimension rubric (distinctiveness, sophistication, system impact, frame shift; 0-13, reporting threshold >=8). Each candidate gets a confidence explanation with counter-case. Git blame identifies contributors; commit messages are mined for design context; disclosure timing signals are checked. Produces a ranked shortlist. Optionally, provide a known patent/invention list for **comparison mode** -- the skill matches candidates against what you already know and produces a delta report showing confirmed matches, new discoveries, and missed items.
2. **Interview** — for the candidates you select, a short round-based interview captures the problem, the prior approaches that fell short, the non-obvious step, and the boundaries of the contribution. High-confidence candidates (score >=10 AND confidence = high) can skip the interview via a **triage gate**, with a timing verification prompt to catch public disclosures.
3. **Draft** — generates an invention disclosure per candidate following a fixed 10-section template, plus a machine-readable `inventions-summary.json`.
4. **Deliver** — writes the disclosures locally, each closing with the required disclaimer and a pre-disclosure/confidentiality reminder.

Two principles run through the whole skill:

- **Descriptive, not conclusory.** Legal verdicts ("patentable," "novel," "clears prior art") are out of bounds; the skill states technical facts and lets counsel draw conclusions. See [`inventions/references/posture.md`](inventions/references/posture.md).
- **The Abstraction Principle.** Each finding is characterized at the inventive-concept level (so it isn't narrowly tied to one implementation) while keeping a concrete code reference for support. See [`inventions/references/abstraction.md`](inventions/references/abstraction.md).

## Repository layout

```
inventions/                       # the skill (this folder is what you install)
├── SKILL.md                      # router: 4-phase workflow
├── references/
│   ├── posture.md                # descriptive-not-conclusory rules + required disclaimers
│   ├── survey.md                 # file heuristics, scoring rubric, comparison mode, calibration, JSON schema
│   ├── abstraction.md            # the Abstraction Principle
│   ├── interview.md              # round-based interview structure + triage gate
│   ├── git-context.md            # git blame attribution, context mining, timing check
│   └── config.md                 # all tunable parameters in one place
└── assets/
    ├── disclosure-template.html   # the 10-section disclosure form
    └── delta-report-template.html # comparison mode output (confirmed/new/missed)
```

## Installation

Unzip/clone so that the `inventions/` folder lands in a Claude Code skills directory, with `SKILL.md` at its root.

**Per-project** (only available in one repo):

```bash
cd /path/to/your/repo
mkdir -p .claude/skills
cp -r /path/to/inventions .claude/skills/
```

**Personal** (available in every project on your machine):

```bash
mkdir -p ~/.claude/skills
cp -r /path/to/inventions ~/.claude/skills/
```

Start a fresh Claude Code session so the skill is picked up.

## Updating

Pull the latest changes from the repository, then re-copy the `inventions/` folder to overwrite the installed version.

**Per-project:**

```bash
cd /path/to/invention-mining
git pull
cp -r inventions /path/to/your/repo/.claude/skills/inventions
```

**Personal:**

```bash
cd /path/to/invention-mining
git pull
cp -r inventions ~/.claude/skills/inventions
```

Start a new Claude Code session to pick up the changes.

## Usage

From inside the target repository, describe the task in plain language — skills trigger on intent, not a filename:

```
> What's patentable in this codebase?
> Mine this repo for invention disclosures.
> Use the inventions skill on this repo.
```

Expected flow: the skill scopes the repo, returns a ranked shortlist with scores and code references, and **pauses for you to choose** which candidates to pursue. After a short interview on each, it writes the disclosure `.md` files and `inventions-summary.json` to the working directory.

## Output

- One HTML invention disclosure per selected candidate (10 sections: summary, technical field, problem, inventive concept, how it works, advantages/evidence, alternatives, **claim angles for attorney review**, prior-art awareness, disclosure timing). Open directly in a browser for easy viewing.
- `inventions-summary.json` -- the shortlist, scores, confidence explanations, and advisory signals in a structured form for tracking or import. In comparison mode, includes the `comparison` object with confirmed/new/missed arrays and delta score.
- **Delta report** (comparison mode only) -- an HTML report for IP leadership showing confirmed matches, new discoveries, and missed items with remediation suggestions. Open directly in a browser.

## Status

v0.2 -- Proof Point + Calibration. Added comparison mode (diff against known patent portfolio), interview triage gate, confidence explanations with counter-cases, git context mining (blame, commits, timing), and calibration infrastructure. Not yet evaluated against a test set; expect to iterate on the rubric thresholds and confidence anchors as it's run against real repositories.

## Disclaimer

This software produces drafting aids to assist preparation of invention disclosures. It does not provide legal advice and does not constitute a patentability, novelty, non-obviousness, eligibility, or freedom-to-operate opinion. Use of this skill does not create an attorney–client relationship. Consult a registered patent attorney before making filing or disclosure decisions.

## License

[MIT](LICENSE)
