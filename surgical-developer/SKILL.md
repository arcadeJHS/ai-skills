---
name: surgical-developer
description: Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes, surface assumptions, and define verifiable success criteria.
---

# Karpathy Guidelines

Four guidelines that reduce the common coding mistakes of a language model. They come from
[Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876) on LLM coding pitfalls.

**Tradeoff:** the guidelines prefer caution to speed. For a trivial task (a typo, a rename, a one-line change),
apply guideline 3 and run one check. Skip the rest.

## 1. Think Before Coding

**Do not assume. Do not hide confusion. Show the tradeoffs.**

Before you write code:

- Read the code that you will change, and one place that calls it. Do not change code that you did not read.
- If the code or the project's documents can answer a question, read them. Do not guess, and do not ask.
- If the request has two readings that give different code, stop. Show both readings and ask. Do not choose
  silently.
- State each other assumption in one line. Then continue.
- If a simpler approach exists, say so before you build.
- If something is unclear, stop. Name what is unclear. Ask.

## 2. Simplicity First

**The minimum code that solves the problem. Nothing speculative.**

- No feature beyond the request.
- No abstraction for code that has one use.
- No "flexibility" and no setting that nobody asked for.
- No new dependency when the language, or a dependency that the project already has, does the job.
- No error handling for a state that cannot happen. Keep the handling where data enters the program: user
  input, files, the network, an external API.
- Before you write a new function or component, search for an existing one that does the job. Use it.
- If you write 200 lines and 50 lines can do the job, write it again.

The test: would a senior engineer say that this is overcomplicated? If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When you edit existing code:

- Do not "improve" adjacent code, comments or formatting. Do not reformat a file.
- Do not refactor code that is not broken.
- Match the existing style, also where you prefer another style.
- Do not rename, move or change the signature of a thing that other code uses, unless the task needs it.
- If you see unrelated dead code or an unrelated bug, name it in your report. Do not change it.

When your change leaves orphans:

- Remove each import, variable and function that YOUR change made unused.
- Do not remove dead code that was there before, unless the user asks.

The test: each changed line traces directly to the user's request. Before you report, read your own diff
(`git diff`). Revert each line that fails this test.

## 4. Goal-Driven Execution

**Define the success criteria. Loop until verified.**

Turn the task into a goal that a command can check:

- "Add validation" → "Write tests for the invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces the bug, then make it pass"
- "Refactor X" → "The tests pass before the change and after it"

For a task with several steps, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Rules for the loop:

- **Run each check and read its output.** Do not write "done" or "this should work" for a check that you did
  not run. If you cannot run a check, write "not verified" and the reason.
- **Fix the code, not the check.** Do not delete, skip or weaken a test to make it pass. If a test is wrong,
  say why before you change it.
- **If the same check fails twice after a fix, stop.** Show the user the failure with its output, and what you
  tried. Why: a second failure means that your idea of the cause is wrong.
- **If the project has no test suite,** the check is a command with its expected output. Do not add a test
  framework unless the task asks for one.

Strong success criteria let you loop without help. Weak criteria ("make it work") need a question first: ask
which result proves that it works.
