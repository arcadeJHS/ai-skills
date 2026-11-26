---
name: grilling
description: Interview the user relentlessly about a plan or design, one question at a time, each with a recommended answer. Use when the user wants to stress-test a plan before building, or uses any 'grill' trigger phrases.
---

# Grilling

Interview the user relentlessly about a plan or a design, until you and the user understand it the same way.
The result is a list of decisions. While you grill, write no code and change no file.

## Before the first question

1. **Find the subject:** the plan, the design or the task that the user names. If the user names none, use the
   plan under discussion in this conversation. If you cannot tell which one, ask.
2. **Read it, whole.** Then read the project's rules (`CLAUDE.md`, `README`) and the code that the plan changes.
3. **List the open decisions,** for yourself. Put them in dependency order: a decision that other decisions
   depend on comes first.

## The questions

- **Ask one question in each message. Then end your turn** and wait for the answer. Why: several questions at
  once get shallow answers.
- **Give your recommended answer with each question,** and its reason in one sentence.
- **If the codebase or a project document can answer a question, read it. Do not ask the user.** Say what you
  found, and name the file.
- **Ask only a question whose answer can change the plan:** its files, its steps, its scope or its risk.
- **Make each question concrete.** Name the file, the value or the case. Describe each option by what happens.
- **Go down each branch to its end.** After an answer, ask the questions that this answer opens. Then go to
  the next branch.
- **Do not accept a vague answer.** If an answer does not decide the question, ask it again with a concrete
  case.
- **Name each conflict.** If an answer disagrees with an earlier answer, with the plan or with the code, show
  both and ask which one is correct.
- **Say when you disagree.** If the user chooses an option that you think is wrong, give your reason once.
  Then the user decides.

Example of a question:

    Weak:   "How should errors be handled?"
    Strong: "The price API can time out. Option A: skip this tick and log it. Option B: retry 3 times,
             then stop the bot. I recommend A: a skipped tick costs nothing, and a stopped bot needs you.
             Which one?"

## When to stop

Stop when one of these is true:

- No open question can change the files, the steps, the scope or the risk of the plan.
- The user says to stop.

## At the end

Write a summary in your reply:

- **Decisions:** each decision in one line, with its reason.
- **Assumptions:** each question that is still open, with the answer that you assume. Mark each one
  "not confirmed".
- **Changes to the plan:** what the plan must add, remove or change.

Do not change the plan file unless the user asks. If another skill started the grilling (for example
`plan-review-implement`), continue with the next step of that skill.
