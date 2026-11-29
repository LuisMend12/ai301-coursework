# Contribution: Fix local cache race under parallel submits (cluv#283)

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** 1
**Student:** Luis Mendez
**GitHub Username:** LuisMend12
**Issue:** https://github.com/mila-iqia/cluv/issues/283
**Pull Request:** [GitHub PR link, once opened]

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Working on my PR, fixing an issue on Shipnote**

I worked on the scout to find more issues, so that was also by setting the rule which set it to number of stars, and of a time range of 7 to 100 days. Nothing really broke, but some of the issues that I wanted to work on got taken by other people. Three of my scans on 2026-11-04 returned 0 issues before the 7–100 day range worked, which made me change the range of time for the scanner to find issues.

**Unit 6: [one line on the tool work]**

[2-4 sentences: the voice-guard, the repo-memory file. What broke or
fell short, and what changed because of it. "Nothing broke" counts when
it is true - say how you know.]

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

---

## Why I Chose This Issue

I tried setting a new rule for the scanner and then found an issue that I wanted to work on. I chose this issue because I think it is a good start for me to start contributing to open source projects. I chose an issue and then thought of using the number of stars to filter repos, but I decided to keep working on this issue because it's a good issue to start with. Now the scout rejects Shipnote#3 because the repo has 0 stars, but I still decided to keep working on the issue. I hope to get some experience opening a PR and getting feedback.

Claim comment (Shipnote#3): https://github.com/HARI9037/Shipnote/issues/3#issuecomment-6645358249

Claim comment (cluv#283): https://github.com/mila-iqia/cluv/issues/283#issuecomment-6902054358

I stepped back from Shipnote#3, and I chose this other issue to work on, mila-iqia/cluv#259. Someone opened a PR on cluv#259, so I moved to cluv#283. It had no assignee and no open PR.

**Toolkit**

- Tool: issue-scout (my search strategy and my rubric); I ran scans with it to find an issue.
- What it produced: The scout was able to find 100 issues from 39 repos (77 issues from 31 repos after my filters).
- Difficulties: I think some of them were kind of technical, so I decided to find a more suitable issue to start with.
- What changed: The rule, to find more issues when I wasn't able to find one.

---

## Understanding the Issue

**Problem Description**

Two submits overwrite the cache file and one crashes.

**Expected Behavior**

Both submits finish without crashing and the cache stays valid.

**Current Behavior**

One submit crashes with a ValidationError because the file is empty.

**Affected Components**

cache.py: read_cache, write_cache, and disable_cluster

**Toolkit**

- Tool: I read cache.py in WSL and ran the script.
- What it produced: It showed the ValidationError with input_value=None.
- Difficulties: My first guess at the cache path was wrong.
- What changed: I fixed the path and the check confirmed it.

---

## Reproduction Process

**Environment Setup**

I used WSL with Ubuntu 22.04 on Windows 11 since cluv does not directly support Windows. I used uv version 0.13.8 as my package manager and installed Python 3.13.18 through uv since the project requires Python 3.13. I forked the original `mila-iqia/cluv` repository to `LuisMend12/cluv`, cloned it into `~/cluv`, and worked on the `fix/cache-race-283` branch. One of the difficulties I encountered during the environment setup was that running `uv sync` caused WSL to hang, apparently due to the development dependencies pulling in PyTorch through torchvision. To solve this issue, I restarted WSL using `wsl --shutdown` and ran `uv sync --no-dev` to install the dependencies without the development dependencies. I then installed the required pytest plugins separately. After setting up the environment, I ran the existing tests in `tests/test_cache.py`, and all six tests passed.

**Steps to Reproduce**

1. Check out the fix branch.
2. Run the script from ~/cluv with uv run.
3. Concurrent shows ValidationErrors, sequential shows 0.

**Reproduction Evidence**

- **Commit showing reproduction:** https://github.com/LuisMend12/cluv/commit/4bd9c7b
- **Screenshots/logs:** output of `repro_283.py` at commit 4bd9c7b (each line is writer name, ValidationError count, YAML error count; the printed cache contents are left out):

  ```text
  concurrent
  w2 10 0
  w1 12 0
  exit codes: 0 0
  sequential
  w1 0 0
  w2 0 0
  exit codes: 0 0
  ```

- **My findings:** Concurrent runs had errors, sequential had none.

**Toolkit**

- Tool: I used the script in WSL to run both modes.
- What it produced: It showed ValidationErrors in concurrent and none in sequential.
- Difficulties: The first version crashed on the first error.
- What changed: I added try except to count errors.

---

## Solution Approach

**Analysis**

write_cache empties the file and the other reads it empty.

**Proposed Solution**

Atomic replace, it's the smallest fix for the crash. My fix does not handle lost updates, and I'm not changing save_job or load_jobs.

**Implementation Plan**

1. Change write_cache in cache.py.
2. Write to a temp file, then rename it over the cache. Use tempfile with dir set to the cache folder. Delete the temp file if the write fails.
3. Rerun the script and the existing tests.

[Record deviations here as they happen: what changed mid-build and
why. A recorded deviation is honest work; silent drift is not.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Testing Strategy

[What observable checks prove the fix: your reproduction steps re-run
against the built change (before and after), and the repo's own test
suite or checks with the outcome shown. "Tests pass" with nothing
observable named is not a strategy.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Implementation Notes

[A running log, added to as you work. Date each entry. What you
built, decisions you made when you made them, wrong turns included.]

**[Date]**

[Entry]

**[Date]**

[Entry]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Pull Request

**PR Link:** [GitHub PR URL when opened]

**PR Description:** [what the PR says; much of the content above
adapts into it]

**Maintainer Feedback:**

- [Date]: [feedback received, or "none yet"; silence is a normal
  state and costs you nothing]
- [Date]: [how you addressed it]

**Status:** [Awaiting review / Iterating / Merged / Closed. The
status is a fact you record, never a grade: the PR is graded as
opened.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Learnings and Reflections

**Technical Skills Gained**

[What you learned technically, named concretely.]

**Challenges Overcome**

[What was hard and how you solved it; point at the real events, the
Toolkit blocks above are full of them.]

**What I'd Do Differently Next Time**

[Reflection on your process.]

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- [Link to documentation that helped]
- [Discussion, issue, or post that helped]
