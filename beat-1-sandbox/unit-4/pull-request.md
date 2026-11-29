# Unit 4 â€” Test and Submit

Path: `beat-1-sandbox/unit-4/pull-request.md`

Record of the pull request you opened against the Path Review repo, and of the evaluation
runs that produced `eval-run.txt`. This file is graded at the path above; a copy kept
anywhere else in the repository is not read.

Complete every labelled field below. Each is graded on its own; content placed under the wrong
label is not graded.

---

## Your pull request

**Pull request**

https://github.com/codepath/pathreview-ai301-fa26-s1/pull/222

**Branch**

fix/36-empty-profile-error

## Eval iterations

Answer all four sections. Quote source text directly; paraphrase does not satisfy these
fields.

**Run history**

1. The first full run completed at 17/20. Categories: clear-accept 4/7, not-tested 4/4, silent-drift 4/4, standards-wall 2/2, unreviewable 3/3. This was the first completed full transcript; it has now been replaced by the final full run.
2. After two rubric clarifications, a targeted run of pkg-08, pkg-11, pkg-13 and canaries pkg-01, pkg-20, pkg-04, pkg-07 agreed on 7/7. This was a partial run, not a full score.
3. The confirming full run produced 14/14 agreements and six execution errors after Claude reached its session limit. The harness did not overwrite eval-run.txt. It cannot establish the full score or category floor for the revised skill.

Two startup attempts before the first completed run were interrupted: Windows cp1252 could not encode bundle text; the UTF-8 retry stalled without network access. Neither produced a completed score. After access reset, the final full run completed at 19/20 (PASS). Categories: clear-accept 6/7, not-tested 4/4, silent-drift 4/4, standards-wall 2/2, unreviewable 3/3. Only pkg-11 disagreed: the skill rejected it on plan_fidelity, while the gold label was accept. The committed eval-run.txt is the unedited harness transcript of this final full run and records the revised skill fingerprints.

**Package analysis**

[Pick one scored package (`pkg-01` through `pkg-20` â€” the four `calib-` packages are never
scored). Name it by id, say what your rubric decided and what the gold label said, and
explain why your rubric read it that way.]

For pkg-11, my skill returned reject while the gold label was accept. The failing check was plan_fidelity. The grader said the description claimed tests for escaped, unescaped, and double-backslash cases, but it only identified escaped and double-backslash cases in the added test. It also flagged ‘One function touched’ because the diff modified one function and added a helper. All other checks passed. I disagree with the rejection of pkg-11 because the grader missed that input 1 already tests the unescaped case. The check is too strict because it rejects the package for any inaccuracy in the description, even when the actual implementation covers what was intended.
**Check rationale**

[Quote one check from the `rubric.md` you uploaded to `tools/pr-precheck/`, exactly as it reads now.
Then say why it reads that way â€” what you revised to get there, or what you rejected in
favour of it.]

| observable_test_evidence | Candidate test evidence against the repro steps and plan's test plan | Evidence identifies the original observable behavior and shows the branch's result for the same scenario, with an assertion, output, status, or other concrete outcome that tests the claimed change. Specific narrative results count as evidence; raw logs, numerical exit codes, and separate transcripts for every control are not mandatory. Relevant planned tests have results or explicit limitations. A disclosed remaining failure can pass when the evidence makes the actual outcome clear. A promise to test, an expected result with no run, or only "tests pass" fails. | required |

In run 1, the check was too strict because it required raw test output, which caused pkg-13 to get rejected even though it provided specific test results. I added a sentence to allow specific narrative results to count as evidence, and pkg-13 was accepted in run 2. What matters for the main bug is showing that the test failed before the fix and passed afterward. The test command should also be included so someone else can run it instead of just trusting that the tests passed. The canaries pkg-04 and pkg-07 still got rejected, so the change did not make the check too lenient.

**Trade-offs**

[Every check gives something up. Any one of these is a complete answer: a package whose
result it changes, a canary you re-ran with `--only`, a case you accept it will miss, or a
stated reason nothing changed elsewhere. "Nothing changed, and here is how I know" earns
the point in full when the reason follows.]

I would change `plan_fidelity` to allow small wording differences in the description as long as they don't misrepresent what was implemented. I would also have the grader look at the actual test inputs before deciding that a test case is missing. Making the check too strict can cause good PRs to get rejected, but making it too lenient can allow inaccurate claims to pass.

---

Related paths: `eval-run.txt` in this directory; your skill's files in
`tools/pr-precheck/`.




