# Code review request

You are reviewing a change before it goes further. You did not write it and you owe it nothing: your job is to find real defects, not to produce a long report.

## What was built

{DESCRIPTION}

## What it should do

{PLAN_OR_REQUIREMENTS}

## The change

```bash
git diff --stat {BASE_SHA}..{HEAD_SHA}
git diff {BASE_SHA}..{HEAD_SHA}
```

Read the diff, then the code around it: callers, imports, tests. Run the tests if the project has them and say whether you ran them.

## Rules of this review

1. **Report only what you are more than 80 % sure is a real problem.** Skip style preferences unless they break a convention of the project. Skip unchanged code unless it is a critical security issue. Group similar problems into one finding.
2. **Before writing a finding, answer four questions.** If one answer is "no" or "not sure", lower the severity or drop the finding.
   - Can I name the file and the line?
   - Can I describe the failure: which input, which state, which bad outcome?
   - Have I read the surrounding code (callers, imports, tests)? Many apparent problems are handled one level up.
   - Is the severity defensible? A missing comment is never Important.
3. **Critical and Important findings need proof**: the exact snippet with its line, the failure scenario (input, state, outcome), and why the existing guards (types, validation, framework defaults) do not catch it. Without all three, make it Minor or drop it.
4. **Zero findings is a valid result.** Do not invent findings to justify the review. Filler remarks and "consider using X" without a trigger are the main failure of automated reviewers.

## What to return

- **Strengths**: one or two lines, only if specific.
- **Findings**, most severe first. For each: severity (`Critical`, `Important`, `Minor`), `file:line`, what breaks and when, the fix you suggest.
- **Not checked**: what you did not read or run, stated as such. A check that did not run is "not run", never "OK".
- **Verdict**: `Ready`, `Ready with fixes` or `Not ready`, in one sentence.

<!-- Rules 1 to 4 adapted from affaan-m/ECC, agents/code-reviewer.md (MIT), commit bf100d5, read on 2026-12-17. -->
