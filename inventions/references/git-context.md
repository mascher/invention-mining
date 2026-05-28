# Git Context -- Attribution, Context Mining, and Timing Check

Three capabilities that enrich the skill's analysis by mining git history. Each is independent and adds a different kind of signal to the survey and disclosure process.

## Git Blame Inventor Attribution

For each candidate that clears the scoring threshold, run `git blame` on the relevant file(s) and line range to identify contributors. Populate the **Contributors** field in the disclosure header with the names (and email addresses if available) from git blame output.

**Caveats:**
- Git blame credits the last person who touched a line, not necessarily the original author. A refactoring commit can misattribute. Always include "(from git history -- confirm with inventor)" after the contributor list.
- If the candidate spans multiple files, aggregate contributors across all files.
- Exclude obvious non-contributors: automated formatters, merge commits, trivial whitespace changes.

The goal is to give the attorney a starting point for inventor identification, not a definitive list. The inventor(s) must confirm.

## Commit-Message Context Mining

Before deciding whether to interview a candidate (see triage gate in `interview.md`), scan the git history for context that might substitute for or enrich the interview:

1. **Commit messages** on the candidate's files -- look for messages that explain *why* a change was made, not just *what* changed. Messages containing "because", "instead of", "tried X but", "performance", "workaround", or "redesign" are high-signal.
2. **PR descriptions** (if accessible via git log or linked in commit messages) -- these often contain the design rationale the interview would extract.
3. **Code review comments** (if accessible) -- reviewer questions and author responses frequently surface the non-obvious design choices.

If the git context provides clear answers to the interview's Round 1 questions (what problem, what was tried before, why the standard approach was inadequate), note this in the candidate's assessment. This context feeds into the interview triage gate: rich git context strengthens the case for skipping the interview on high-confidence candidates.

**Do not treat git context as a substitute for the interview when confidence is medium or low.** Git messages capture what the author chose to write down, which is often less than what they know. The interview captures tacit knowledge that never made it into a commit message.

## "Already Public?" Disclosure Timing Check

For each candidate, scan the git history for signals that the invention may have already been publicly disclosed. Public disclosure before filing can affect or forfeit patent rights in many jurisdictions -- this is the most expensive mistake in patent filing.

**Signals to look for in git history:**
- **Release tags** (e.g., `v1.0.0`, `release-*`) on commits that include the candidate's code -- indicates the code shipped in a release
- **License file additions or changes** (e.g., addition of an open-source license) -- indicates the code may have been open-sourced
- **README or documentation commits** that describe the candidate's functionality publicly
- **Merge commits from public forks** or open-source contributions
- **CI/CD deployment commits** that suggest the code was deployed to a public-facing product

**For each signal found**, flag the candidate with:
```
TIMING FLAG: [signal type] detected on [date]. [Description of what was found.]
Attorney should evaluate whether this constitutes a public disclosure affecting filing deadlines.
```

**Limitations:** This check only covers signals visible in git history. It cannot detect:
- Conference talks, blog posts, or academic papers describing the invention
- Product demos to customers or partners
- Marketing materials or press releases
- Open-source releases on a different repository

When the interview is conducted, Round 3 covers these external channels. When the interview is **skipped** (per the triage gate), the timing verification prompt in `interview.md` explicitly asks the user about external disclosures to fill this gap.
