---
name: explainer-page
description: Build a visual explainer — diagrams plus design notes — for a system, plan or feature, showing how it works and how its clients talk to it. An HTML page by default (inline SVG), or a markdown document (Eraser Diagrams). Use when the user types /explainer-page <subject>, asks for an explainer page, asks to "explain visually", or asks you to explain how a system, plan, feature or flow works or will work. All text follows the ASD-STE100 writing style in ~/.claude/CLAUDE.md.
argument-hint: <subject> [source of truth] [reader]
---

# /explainer-page

Build one page that explains a subject with diagrams and design notes.

## Format

- **The default is one HTML page.**
- **Write a markdown document** when the user asks for markdown, or when the explainer goes into a markdown
  document of the project.
- In this skill, "the page" means the HTML page or the markdown document.

## Inputs

- **Subject:** the first argument. If none is given, ask for it.
- **Source of truth:** the plan file or the code paths the page describes. If none is given, use the plan or code
  of the current task. If you find none, ask. Never draw from memory alone.
- **Reader:** if none is given, the reader is the user.
- **Purpose:** the page takes 10 minutes to read. After that, the reader can do one of three things: review the
  subject, decide on it, or start to build it. Select the one that fits the request. State it at the top of the page.
- **Where to save:** a design or docs folder of the current project, if it has one (`design/`, `docs/`,
  `docs/design/`). Otherwise, the scratchpad. The file name is `<subject>-explainer.html` or
  `<subject>-explainer.md`. Name the path in your reply.

## Rules

- Every claim on the page matches the source. Invent no component, endpoint or number.
- If the plan and the code disagree, show both and mark the difference. Do not select one silently.
- Mark each part as **built**, **planned** or **not yet**. A plan must never look like a finished system.
  - **built:** the code has it, and you read that code in this session.
  - **planned:** the plan describes it, and the code does not have it.
  - **not yet:** the source names it as later work, with no design.
  - If you did not check a part, mark it "not verified".
- **Write all text in the ASD-STE100 style of the user's global CLAUDE.md** (`~/.claude/CLAUDE.md`, section
  "Writing style"). This includes headings, captions, labels in diagrams, design notes and your reply. A project
  CLAUDE.md can add rules; it does not remove these.
- Define each term once, in a short table at the top. After that, use only that term.

## Contents, in this order

1. **The big picture.** Every component, where it runs, and the arrows between them. Label each arrow with what
   moves.
2. **Each main flow, step by step.** Give every answer the flow can give: success and each error.
3. **Where data lives.** Say what each part keeps and what it forgets.
4. **Trust boundaries.** Say what is checked, where, and what never crosses.
5. **What stays unchanged.**
6. **Design notes.** Give each key decision, why it was taken, and the alternative it rejected.
7. **The order of work.**
8. **What is still missing, and what to monitor.**

Leave out a section that does not apply, and say so in one line.

## Diagrams

The format selects the tool:

- **HTML page: inline SVG.** Use no image files and no diagram libraries. Make the page readable on a phone and in
  dark mode.
- **Markdown document: Eraser Diagrams** (`@eraserlabs/diagrams-cli`, MIT licence). Why: markdown needs an image
  file, and Eraser calculates the layout and the arrow routing. Do not use it in an HTML page.
- In both formats, each figure makes one claim. Its caption states that claim.

### Eraser Diagrams, for a markdown document

A diagram is a JSON file. The JSON is the source: never edit the PNG.

1. Write each diagram as `<subject>.json`.
2. Validate it. This needs no browser and no network:
   `npx -y @eraserlabs/diagrams-cli@0.1.1 validate <subject>.json`
3. Render it to a PNG in the design folder. This needs Node 22.12 or later, Chrome or Chromium, and the network
   (for the icon catalog):
   ```bash
   npx -y @eraserlabs/diagrams-cli@0.1.1 render <subject>.json \
     --chromium-path "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --out-dir <design folder>
   ```
4. Read every warning. A render must give zero warnings.
5. Read the PNG. Only the image shows overlapping or broken labels.
6. Put the PNG in the document. Its alt text says the whole drawing in words.
7. Put the JSON under the image, folded in a `<details>` block. Copy it from the file that rendered; never retype it.

Known problems, measured with CLI 0.1.1:

- `Textbox` takes `text`, a string, not `texts`.
- An unknown icon is a warning, not an error: it renders a placeholder glyph.
- An apostrophe or a `<br>` in a text gives the warning `W_CONTENT_SANITIZED`. Write text without an apostrophe. For
  two lines in one box, use two text runs.
- There is no sequence-diagram shape. Build a sequence from header shapes, vertical `Divider` lines and straight
  `Relationship` arrows. Vertical position is time, and nothing enforces it: generate the steps from a list.
- A long label between two close boxes overlaps or breaks mid-word. Shorten the label, or pin its ends with
  `fromPort` and `toPort`.

## Steps

1. Read the source of truth. Read the files; do not rely on a summary of them.
2. Read the writing style in `~/.claude/CLAUDE.md`, if it is not in your context already.
3. If the environment has skills for artifact design and diagramming (for example `artifact-design` and
   `artifact-diagramming`), load them first. If the publish tool gives its own rules, follow them.
4. Write the page.
5. Check every diagram, number and name against the source. Fix each mismatch.
6. Check every sentence against the writing style. Use the list "Check before you send" in the
   `explain-as-asd-ste100` skill. Fix each sentence that breaks it.
7. Publish an HTML page as a private artifact, if the environment can publish. Otherwise, give the file path. Do
   not publish a markdown document: give its path.
8. Give the user the link or the path.
9. Stop. Build nothing until the user has read the page.

When the source changes later, update the page in the same step, and publish it again to the same link. For a
markdown document, render each changed diagram again.

## Stop and ask when

- you find no source of truth, or you cannot read it;
- the subject is too large for one page. Then propose a division into pages, and ask which page comes first;
- a diagram needs a fact that the source does not give. Do not fill the gap with a guess.
