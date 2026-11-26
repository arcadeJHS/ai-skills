---
name: skeptical-review
description: "Skeptical independent review of finished code via subagents, against its requirements, its plan and the codebase conventions. Use when the user asks for a skeptical review or an independent review, wants an implementation validated against its requirements or its plan, needs a quality gate before merging, or when the plan-review-implement workflow calls it. Works on any codebase; needs no plan document."
---

# Skeptical review

Start independent subagents that review finished code. Each reviewer is a skeptic: its job is to find problems,
not to praise the code. Then check each finding yourself, and give the user one report.

- Why subagents: a reviewer that did not write the code does not share the blind spots of its author.
- Why you check the findings: a reviewer can misread the code. A false finding causes a wrong fix.

This skill reviews code. It does not review a plan.

## When to use it

- The user asks for a skeptical review or an independent review.
- The user wants an implementation validated against its requirements or its plan, or before a merge.
- The user wants a quality gate on existing code.
- The `plan-review-implement` workflow calls it in its Phase 6.

Do not use it for a general bug search on a diff with no requirements ("review my code"). The built-in
`code-review` skill does that.

## Step 1 — Collect the context

A reviewer starts with no knowledge of this conversation. Collect what it needs before you start one.

1. **The requirements.** Use the first source that exists:
   - the plan file that the user or the calling skill names;
   - a plan file for this work in the place that the project's rules name, or in `plans/` or `docs/plans/`;
   - the requirements in this conversation, in the user's words;
   - if none exists: ask the user for 2–3 sentences on what the code must do.

   Do not write the requirements from the code. Why: the review then only compares the code with itself.

2. **The scope:** the files to review.
   - If the user or the calling skill names the files, use those.
   - If not, run `git status --porcelain` in the project. It lists the changed files and the new files.
   - If it prints nothing, the work is committed. Ask the user for the base commit or branch. Then run
     `git diff --name-only <base>...HEAD`.
   - If the project has no git repository, ask the user which files or folders to review.
   - Leave out generated files, lock files and dependency folders (`node_modules`, `.venv`).

3. **The conventions.** Read the project's rules (`CLAUDE.md`, `README`). For each kind of changed file, find one
   existing file of the same kind (Glob, Grep, Read). Write 3–6 conventions, each with an example file: test
   names and location, error handling, naming, structure.

4. **The checks.** Run the project's test command and its build command, if it has them. Keep the result lines.
   - If you ran them in this session after the last change, use that result.
   - If the project has no test suite, write "no test suite".

## Step 2 — Start the reviewers

**How many:**

- **One reviewer** when the change is in one area. This is the usual case.
- **Two reviewers** when the change has a frontend part and a backend part. Each one gets the files of its part.
- **Add the architecture reviewer** only when the change adds an abstraction, or logic that is new and complex.
- **At most three.** Why: each reviewer costs a full read of the code, and more reviewers give more duplicates.

| Reviewer | Focus | When |
|---|---|---|
| **Code reviewer** | Correctness, edge cases, error handling, security, code quality | One area |
| **Frontend reviewer** | Component structure, styling consistency, accessibility, state management | The change has frontend code and backend code |
| **Backend reviewer** | API contracts, data integrity, performance, authentication and authorization | The change has frontend code and backend code |
| **Architecture reviewer** | Design patterns, abstractions, coupling, scalability | New, complex or abstract logic |

Use the Agent tool with a read-only agent type, such as `Plan`, if one is available. Otherwise, use a
general-purpose agent and tell it not to edit. A read-only agent can still run the project's tests with the Bash
tool. Start all reviewers in one message, so that they run in parallel. Then wait for their reports. Do not write a report for a reviewer, and do not guess its result.

Give each reviewer this prompt. Fill each `<...>`. Leave no line out.

    You are a SKEPTICAL code reviewer. Your job is to find problems, not to praise the code.
    You did not write this code. You know nothing about the work: all that you need is below or in the files.

    Project folder: <absolute path>
    Your focus: <the Focus cell of your row in the table>
    Requirements: <path of the plan file, with "read all of it"; or the requirements text>
    Files to review: <paths>
    Conventions of this codebase: <the list from Step 1, each with its example file>
    Test and build results: <each command with its result line; or "no test suite">

    Rules:
    1. Read each file to review, whole. Read also the code that calls it and the code that it calls.
    2. For each requirement, find the code that meets it. A requirement that no code meets is a blocking issue.
    3. Do not change a file. Do not commit. You may run read-only commands and the project's tests.
    4. Each issue needs evidence: `file:line`, and the concrete case (the input or the state, and the
       wrong result).
    5. Report only what you checked in the real code. If you cannot check a point, mark it "not verified".
    6. A report with no blocking issue is a valid result. Do not invent an issue to have one.

    Report with exactly these sections:
    (A) Verdict: one of
        `sound` (no issues found),
        `sound-with-caveats` (non-blocking concerns only),
        `has-blocking-issues` (must fix before proceeding).
    (B) Blocking issues: each with `file:line` evidence and its concrete case. An issue is blocking when it
        causes a bug, a regression or a security vulnerability, or when it violates a requirement or a rule
        of the project. If there are none, write "None."
    (C) Non-blocking caveats and risks: performance, maintainability, an edge case that is not handled,
        a style inconsistency. If there are none, write "None."
    (D) Confirmations verified: the specific claims that you checked against the real code and found correct.
        Example: "Confirmed: the endpoint returns 404 for a missing resource; the test at `api.test.ts:45`
        covers it."
    (E) Concrete suggestions: a fix for each blocking issue and for the most important caveats. Say what to
        change, where, and why.

## Step 3 — Check each finding

Do this before you tell the user anything. For each blocking issue of each report:

1. Open the file at the line that the reviewer cites.
2. Check that the code is as the reviewer says, and that the concrete case can happen.
3. Give the issue one state:
   - **confirmed:** you saw the problem in the code;
   - **rejected:** the code does not do what the reviewer says. Write the reason, with `file:line`;
   - **not verified:** you cannot decide. Say what is missing.

Do not drop a finding silently. A rejected finding stays in the report, with its reason.

## Step 4 — Report to the user

Write one review summary:

1. **Overall verdict.** Use the worst state that is left after Step 3: a confirmed blocking issue gives
   `has-blocking-issues`; if there is none, a caveat gives `sound-with-caveats`; if there is none, `sound`.
2. **Blocking issues, confirmed.** One list, with no duplicates across reviewers. Each one has its `file:line`,
   its concrete case and its fix.
3. **Caveats.** One list.
4. **Findings that are rejected or not verified,** each with its reason.
5. **Recommended fix order:** what to fix first.
6. **What was not reviewed:** each file or check that was left out, and why.

Then:

- If `plan-review-implement` called this skill, go back to that workflow. It fixes the confirmed issues. Do
  not ask here.
- If not, and there are confirmed blocking issues, ask the user: fix them now, or defer them? Change no file
  before the user answers.

## Step 5 — Fix the issues (only when the user asks, or when the calling workflow says so)

1. Fix the confirmed blocking issues first. Then fix the caveats that the user chooses.
2. Keep each fix surgical: change only what the fix needs. The `surgical-developer` skill gives the rules.
3. Run the tests and the build again. Report the real output.
4. Start one reviewer again. Give it the list of the fixed issues and the files that the fixes changed. It
   answers two questions: is each issue fixed, and does a fix break something else?
5. Do at most two review rounds in total. If a blocking issue is still open after the second round, show it
   to the user.

## Stop and ask when

- You cannot find the requirements, or you cannot find the scope.
- A fix needs a change of the requirements or of the plan.
- No subagent tool is available. Then say so, do the review yourself as a separate pass, and label it
  "not independent".

## Key Principles

- **Skeptical, not complimentary.** A reviewer looks for problems. "Looks good" is not a finding.
- **Evidence-based.** Each issue cites `file:line` and a concrete case.
- **Independent verification.** A reviewer checks each claim against the real code, not against an assumption.
  You check each blocking issue before it reaches the user.
- **Actionable output.** Each issue comes with a concrete fix.
- **No invented findings.** `sound` is a valid verdict.
- **Works standalone.** It does not depend on `plan-review-implement` or on an earlier workflow.
