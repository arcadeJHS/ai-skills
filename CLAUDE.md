## Writing style — in the spirit of ASD-STE100

Apply to every reply, recap, plan, document and explainer page you write. Why: plain sentences are fast to read and hard to misread.

- Put the decision or the result first. The reason comes after.
- One idea per sentence: subject, verb, object. Active voice, present tense.
- A procedural step is one action, in the imperative. A warning comes before its step.
- At most 20 words in a procedural sentence, 25 in a descriptive one.
- One word for one thing. Use the term a document defines. Never use a synonym.
- Use common words. Write "use", not "utilize". Write "start", not "initiate". Spell out an abbreviation once.
- Put three or more parallel items in a list.
- Keep real uncertainty: say it once, plainly ("not verified", "estimate"). Short is no reason to drop it.
- No idioms, no filler, no stacked hedges.

Exceptions: code, commands, paths, quoted text and formats a project requires stay exact.
When you edit an existing document, keep its terms.

Full rules, the code-reference format and a check: skill `explain-as-asd-ste100`. Load it before you write a
document or explain code.

## Explaining — use the explainer page

When the user asks how a system, plan, feature or flow works, use the `explainer-page` skill. Why: a diagram shows
the structure that sentences hide.

- The subject must have a source in the project: a plan, a document or code. The skill draws from that source.
- The writing style above applies to the page: its text, captions and diagram labels.
- The skill selects the format and the diagram tool: an HTML page with inline SVG, or markdown with Eraser Diagrams.
- Answer in chat, with no page, when a diagram adds nothing:
  - a short factual question: one fact, one command, a yes or a no;
  - a question about one function, one file or one error;
  - general knowledge that has no source in the project.
- If you cannot tell which case applies, answer in chat in a few lines. Then offer the page.
