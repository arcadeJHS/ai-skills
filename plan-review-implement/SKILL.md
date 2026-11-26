---
name: plan-review-implement
description: "Full-cycle engineering workflow: plan → review → implement → verify. Use when the user asks to implement a significant feature, refactor, or change. Activates a structured process of exploration, planning, independent review, surgical implementation, and verification. Loads the surgical-developer skill for the plan, the code and the tests."
---

Follow this workflow for a non-trivial implementation task. It has two gates and two independent reviews:

- The user approves the plan before you write any code. Why: a wrong plan is cheap to fix, wrong code is not.
- An independent reviewer checks the plan, and later the code. Why: the author of a plan does not see its gaps.

Do the phases in order. Do not skip a phase because the task looks clear.

## Skills to load

Load each skill with the Skill tool when its phase starts. A summary of a skill in this file does not replace the
skill. If a skill is already loaded in this session, follow the loaded text.

| Phase | Skill | For |
|---|---|---|
| 1 | `grilling` | the questions to the user |
| 2 | `surgical-developer` | the smallest change that does the job, in the plan and in its tests |
| 2 | `explain-as-asd-ste100` | the text of the plan |
| 5 | `surgical-developer` | the code and the tests |
| 6 | `skeptical-review` | the review of the finished code |

## When to use it

- **Use it** when the change touches more than one file, changes shared code, or needs a design choice between
  alternatives.
- **For a small change** (one file, no shared code, no design choice), tell the user that this workflow is larger
  than the task. Offer to make the change directly. The user decides.

## Phase 1 — Discovery & Alignment

1. **Explore the codebase.** Read the project's rules first (`CLAUDE.md`, `README`). Then find:
   - the code that the task changes;
   - an existing feature of the same kind, to use as the template;
   - how the project runs its tests and its build;
   - blockers and ambiguities.

   Use the search and read tools (Glob, Grep, Read). For a task that spans separate areas (frontend and backend,
   or two repos), start 2–3 Explore subagents in parallel, one for each area.

2. **Grill the user.** Use the `grilling` skill. Rules:
   - Ask one question at a time. Give a recommended answer with each question.
   - If the codebase can answer a question, read the codebase. Do not ask the user.
   - Go through the design decisions in dependency order: a decision that others depend on comes first.
   - Stop when no open question can change the files, the steps or the scope of the plan.

3. **Write no code in this phase.** This includes tests and scaffolding. If a doubt comes up, stop and ask. State
   each assumption, ambiguity and tradeoff before you commit to a design.

## Phase 2 — Write the Plan

4. **Write the plan to a file.**
   - **Location:** the place that the project's rules name. If they name none, use the project's plan folder
     (`plans/` or `docs/plans/`). If there is none, make `plans/<YYYY-MM-DD>-<slug>.md` at the project root.
   - **Plan mode:** if plan mode is on, write the plan to the file that plan mode names. After approval, copy it
     to the project location above. From then on, update only the project copy, and name its path.
   - Name the path in your reply.
   - **Minimal change:** load the `surgical-developer` skill before you write. Apply it to the plan: state each
     assumption, select the simplest approach, plan no code and no test beyond the request, and give each step
     a check.
   - **Style:** load the `explain-as-asd-ste100` skill and write the plan in its style. Do its check, "Check
     before you send", before Phase 3. Why: a step with "should" does not tell the reviewer or the builder if
     the step is required.

   The plan must contain:
   - A TL;DR: what, why, and the recommended approach.
   - Numbered steps with their dependencies. Mark the steps that can run in parallel and the steps that wait for
     an earlier step.
   - For a plan with 5 or more steps: named phases. Each phase can be verified alone.
   - The exact path of each file to create or change, and the functions, types or patterns to use. For each
     change in an existing file, quote the text to find. A line number alone moves when an earlier step edits
     the file.
   - Scope: what is included, and what is deliberately excluded.
   - Verification: the specific tests, commands and manual checks, each with its expected result. "Run the tests"
     is not specific.
   - Decisions: the confirmed assumptions, the tradeoffs, and the reason for the approach.
   - The skills for the build: `surgical-developer`. A build in a new session must load it first.

5. **Plan the test-first regression guard.** It applies when the plan changes existing code that working features
   use. Write these steps into the plan; you do them in Phase 5.
   - If the code to change has no tests: first write characterization tests that fix the current behavior. Run
     them on the unchanged code; they must pass. Then make the change; they must still pass.
   - Prefer extension to modification: add new code beside the existing code where that is possible.
   - For new code with real logic: a minimal set of tests, backend and frontend.

6. **If a doubt comes up while you write the plan, stop and ask the user.** Do not make a large assumption.

## Phase 3 — Skeptical Independent Plan Review

7. **Start at least one independent subagent** to review the plan against the requirements and the existing
   code. Use the Agent tool with a read-only agent type, such as `Plan`, if one is available. Otherwise, use a
   general-purpose agent and tell it not to edit. For a complex task, start several in parallel:
   - one for the frontend part of the plan;
   - one for the backend part;
   - optionally, one for strategy and architecture, when the logic is new, abstract or complex.

   A subagent starts with no knowledge of this conversation. Give each one:
   - the path of the plan file, with the instruction to read all of it;
   - the requirements, in the user's words;
   - the instruction to verify each assumption of the plan against the real code;
   - the role: a skeptical reviewer, whose job is to find problems before implementation;
   - the report format below.

   Each subagent must report:
   - **(A) Verdict:** `sound`, `sound-with-caveats` or `has-blocking-issues`.
   - **(B) Blocking issues,** each with `file:line` evidence.
   - **(C) Non-blocking caveats and risks.**
   - **(D) Confirmations:** what it checked against the code and found correct.
   - **(E) Concrete suggestions.**

   Note: this phase uses subagents with instructions written here, not the `skeptical-review` skill. That skill
   reviews finished code, not plans.

8. **Update the plan** from the reports.
   - Fix each blocking issue. If you disagree with one, write the reason in the Decisions section of the plan.
   - Run the review again if a fix changes the files, the order of the steps or the scope.
   - Do at most two review rounds. If a blocking issue is still open after the second round, show it to the
     user in Phase 4.

## Phase 4 — Present & Get Approval

9. **Present the final plan to the user.** Put the full plan in your reply, not only the path. Add each reviewer
   point that is still open. The plan file stays in place.

10. **Wait for explicit approval.** End your turn after you present the plan.
    - Approval is the user saying "go", "implement", "OK" or an equivalent about this plan.
    - A question or a comment is not approval. Answer it, update the plan, and ask again.
    - The approval covers the plan as shown. A later change of scope needs a new approval.

## Phase 5 — Implement

11. **Implement the plan, step by step, in its order.** Load the `surgical-developer` skill with the Skill
    tool, if it is not loaded in this session. Follow it for the code and for the tests. Use the existing patterns and conventions of the code. Add no abstraction and no feature that
    the plan does not ask for. Example: if an existing component already does the job, or needs only a small
    refactor, use it; do not write a new one.

12. **Keep changes additive where possible.** If shared code must change, do the test-first regression guard of
    step 5 before the change.

13. **Add tests** for new code with real logic. Follow the project's test conventions: names, location, harness.
    Apply `surgical-developer` to the tests too: add no test for code that the change does not touch, and do
    not move or rename an existing test.

14. **If the plan proves wrong, stop.** The plan is wrong when a step cannot be done as written, or when the work
    needs a file or a behavior that the plan does not name. Tell the user what changed, update the plan, and get
    approval for the change. A deviation that keeps the same files and the same behavior needs no approval:
    continue, and name it in the report.

## Phase 6 — Verify & Self-Review

15. **Run every verification step** before you say that the work is complete:
    - the full test suite, with the project's own command (`mvn test`, `npm test`, `pytest`, `go test ./...`);
    - the build or compile step, to find type errors and lint failures;
    - each verification step of the plan.

    Report the real output. If the project has no test suite, say so, and run the checks that exist.

16. **Review the implementation.** Load the `skeptical-review` skill with the Skill tool, and follow it. Do not
    use the built-in `code-review` skill here: it does not check the code against the plan. The
    `skeptical-review` skill starts skeptical subagents. They review the finished code against the
    requirements, the conventions of the codebase and the plan. Give the skill the path of the plan file and
    the list of changed files. Use at least one subagent; use several for a complex task (a frontend reviewer
    and a backend reviewer).

17. **Fix each confirmed issue** that the review reports. Run the tests and the build again after the fixes.
    If the same check fails twice after a fix, stop and show the user the failure with its output.

## Phase 7 — Report

18. **Report to the user:**
    - a summary of what was implemented;
    - the main changes, as a reading path in the order the code runs: `path:line` and one sentence for each
      change (the format of "Explain code" in the `explain-as-asd-ste100` skill);
    - the test results, backend and frontend, with the commands that gave them;
    - caveats, known limitations and deferred items;
    - the skills that you loaded during the work;
    - the path of the plan file.

## Stop and ask when

- A requirement has two readings that give different plans.
- A step deletes data, rewrites git history, deploys or publishes, or touches a file that the project's rules
  protect.
- No subagent tool is available. Then say so, do the review yourself as a separate pass, and label it
  "not independent".

## Key Principles

- **Extension over modification.** Do not change shared code when you can add new code beside it.
- **No silent assumptions.** If something is unclear, stop and ask.
- **Test-first on shared-code changes.** Fix the existing behavior with tests before you change it.
- **Independent review at two checkpoints.** The plan review comes before the code; the code review comes after
  the implementation.
- **User approval gate.** Write no code before the user approves the plan.
- **Surgical changes.** Minimal code, no speculative abstraction, no feature that nobody asked for. The
  `surgical-developer` skill gives the rules.
