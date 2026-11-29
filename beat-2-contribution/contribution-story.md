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

**Unit 5: Added a star rule and date range to the scout**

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

cluv is Python. The scout found cluv#259, and I found cluv#283 myself.

Claim comment (Shipnote#3): https://github.com/HARI9037/Shipnote/issues/3#issuecomment-6645358249

Claim comment (cluv#283): https://github.com/mila-iqia/cluv/issues/283#issuecomment-6902054358

I stepped back from Shipnote#3, and I chose this other issue to work on, mila-iqia/cluv#259. Someone opened a PR on cluv#259, so I moved to cluv#283. It had no assignee and no open PR.

**Toolkit**

- Tool: issue-scout (my search strategy and my rubric); I ran scans with it to find an issue.
- What it produced: The scout was able to find 100 issues from 39 repos (77 issues from 31 repos after my filters).
- Difficulties: The scans returned 0 issues.
- What changed: I changed the date range.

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

One deviation from my initial approach was that I misunderstood how the cache path was constructed. I had to go back to the source code to identify the correct path before continuing with the reproduction script. I also decided to compare concurrent writes with sequential writes to better understand whether concurrency was responsible for the issue.

Initially, I planned to use one writer and one reader with 10,000 iterations. However, I ended up using two writers to better replicate the conditions under which the actual bug occurs and reduced the number of iterations to 200. As of right now, there have been no deviations from my proposed solution since I have not implemented the fix yet.

**Toolkit**

- Tool: Claude
- What it produced: Helped me understand how the cache was being written and explore different approaches to solving the race condition.
- Difficulties: I had to understand why concurrent processes were accessing an empty cache file and how to prevent this from happening.
- What changed: After reviewing the source code and working on the reproduction script, I decided to use atomic file replacement instead of writing directly to the cache file.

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

- **2026-11-04:** After running the scout three times and getting no issues, I decided to change the date range to 7–100 days to increase the number of potential issues.

- **2026-11-09:** I decided to step away from Shipnote #3 and instead work on cluv #259.

- **2026-11-14:** While looking further into the issues, I noticed that #259 and #278 already had existing pull requests. Because of this, I decided to work on issue #283 instead.

- **2026-11-15:** I claimed issue #283, forked the repository, and cloned it into my local environment. I also set up WSL, uv, and Python 3.13 since cluv does not directly support Windows.

- **2026-11-26:** While installing the dependencies using `uv sync`, my WSL environment froze. I resolved this by installing the dependencies without the development dependencies and installing the necessary pytest plugins separately. After this, all six existing cache tests passed.

- **2026-11-27:** I initially misunderstood how the cache path was constructed. After going through the source code, I was able to identify the correct path for my reproduction script.

- **2026-11-29:** I worked on a reproduction script using two writers and compared concurrent and sequential writes to the cache. After observing that a process could read an empty cache file, I decided to use atomic file replacement as a potential solution to the race condition.

**Toolkit**

- Tool: Claude
- What it produced: Helped me navigate the repository, understand the cache functions, and troubleshoot issues with my local environment.
- Difficulties: My WSL environment froze while running `uv sync`, and I initially misunderstood how the cache path was constructed.
- What changed: I installed the dependencies without the development dependencies and installed the necessary pytest plugins separately. I also went back to the source code to identify the correct cache path. After setting up my environment, all six existing cache tests passed.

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

One of the things I learned while working on this issue was how race conditions can occur when multiple processes are accessing the same file. Before working on this issue, I had not really considered how a process could read an empty file while another process was writing to it. I also learned about atomic file replacement and how it can be used to prevent readers from accessing a file before its contents have been completely written.

**Challenges Overcome**

One of the challenges I encountered was getting familiar with a codebase that I had not worked with before. On November 26, my WSL environment froze while running `uv sync`, which I was able to resolve by installing the dependencies without the development dependencies. On November 27, I also realized that I had misunderstood how the cache path was constructed, so I had to go back to the source code to identify the correct path before continuing with my reproduction script.

**What I'd Do Differently Next Time**

If I were to work on another open source contribution, I would spend more time understanding the structure of the repository and its dependencies before trying to implement a solution. I would also try to reproduce the issue earlier and establish a baseline so that I have something to compare my solution against. Another thing I would do differently is check the status of the issues more frequently since some of the issues I initially wanted to work on already had pull requests by the time I started working on them.

---

## Resources Used

- [cluv Issue #283](https://github.com/mila-iqia/cluv/issues/283): Helped me understand the issue being reported and the circumstances under which the race condition occurs.
- [cluv source code](https://github.com/mila-iqia/cluv): I used the source code to understand how the cache was being read and written, as well as how the cache path was constructed.
- [cluv AGENTS.md](https://github.com/mila-iqia/cluv/blob/master/AGENTS.md): Helped me understand the contribution guidelines and coding conventions of the repository.
- [Claude](https://claude.ai/): I used Claude to help me understand the codebase, troubleshoot problems with my local environment, and explore different approaches to reproducing and solving the race condition.
