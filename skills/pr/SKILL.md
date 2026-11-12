---
name: pr
description: Write or update a pull request body after the human has reviewed the branch. Use when asked to open, describe, or refresh a PR from a reviewed change.
license: MIT
metadata:
  adapted-from: "mattpocock/skills pr"
  source-commit: "a496f5513d4a4cf889bc48e189e579f4b0bdf6aa"
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

Start only after the human has read the diff and asked for the pull request. When you are asked to ship without that review, stop and say the diff is waiting for review.

Read the diff (`git diff <base>...HEAD`) and the task behind it, then fill this template. Prose carries intent; the diff carries detail.

```markdown
## Context

<why this task exists, max 2 lines>

## What changed

<what changed, max 2 lines>

## Why it changed

<the rationale for this shape, max 2 lines>

## Visual

<visualization of the diff, built with the show-me skill>
```

## Sections

- **Context**: the situation before this PR, such as the bug, the request, or the failing metric.
- **What changed**: the change in behaviour or module terms, named by the module that owns it.
- **Why it changed**: the decision behind the shape, meaning the constraint that ruled out the alternatives and why the boundary sits where it does.
- **Visual**: read the `show-me` skill and aim it at the diff instead of the conversation. Pick the view that shows what the raw lines hide (structure, flow, layout), and use real file names, symbols, and numbers from the diff. Its form follows the diff:
  - **Code change**: a fenced block (code or Mermaid) GitHub displays inline.
  - **UI change**: a before and an after screenshot. Reference each by its local path (`![Before](./before.png)`), then attach those same paths with alt text after `#`: `gh pr create --attach './before.png#Before: <state>' --attach './after.png#After: <state>'` (`gh pr edit` when updating). gh uploads each file and rewrites the matching reference to the uploaded asset.

Write in plain language: ISO 24495-1 when the body is English (or the latest adoption for the locale); a non-English body follows the standard only when the request requires it.

Plain language means the reviewer and their decision (whether to merge) come first, one idea per sentence, active voice, and the reader's words, meaning the domain language of the repository's `GLOSSARY.md` when it has one.

## Done

The body is done when every check holds:

- It is exactly the four headings above, in order, with nothing before or after.
- Context, What, and Why each fit in two lines, one plain-language sentence per line that serves the reviewer's decision.
- Each section says only what its intent above covers: What gives no reason, Why restates no change.
- Every name in the Visual appears in the diff.
- A UI change's Visual holds a before and an after screenshot, each referenced by the path its `--attach` uploads.
