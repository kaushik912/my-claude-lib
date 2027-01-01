---
name: code-lessons
description: >-
  Use when the user wants to understand or revisit how a repo's code works:
  asks a few questions, then writes a neat tutorial document explaining the
  project from its real code. Triggers: "lessons", "teach me this repo",
  "explain this project in a doc".
license: MIT
compatibility: "Requires Read/Grep/Glob/Write-equivalent tool access"
metadata:
  author: kaushik912
  version: "1.0.0"
  category: learning
  tags: ["learning", "tutorial", "code-reading", "documentation"]
---

Write a document so that one read lets the user explain what the code does and
recognise its coding patterns. An optional "Test it" section lets them practise;
they check themselves, without scores.

Arguments: project path (ask once if missing), optional topic.

## 1. Skim

Find the entry points, the main flows and the patterns the project shows. Tests
show intent; docs may be stale, so code wins.

Done when you can offer the user real choices by name.

## 2. Ask

Two or three short rounds, one question per round, each with 2-4 options drawn
from this repo and a recommended one:

1. **Focus**: whole project, or a named flow or pattern.
2. **Background**: which of the project's technologies are new to the user.
3. **Depth**: overview only, or code walkthrough; with or without "Test it".
   Skip if already clear.

Stop asking when the user says to just generate; use the recommendations.

## 3. Write

Default is one file, `<project>/lessons/lesson1.md`. Past about 200 lines,
split into `lesson1.md`, `lesson2.md`, ... (at most 5), one topic each, in
reading order. If `lessons/` exists, ask before overwriting.

Structure:

```markdown
# <Project>: how it works

## The problem
<3-5 sentences, everyday words, a concrete example with real values>

## The picture
<small ASCII or mermaid diagram, at most 8 boxes>

## File map
<table: file, its one job>

## One request, start to finish
### Step 1: <what happens>
`path/File.java:42-55`
<snippet>
<what it does and why, 2-4 bullets>

## Patterns
### <pattern name>
<the problem it solves, what breaks without it, the code that does it,
the reusable skeleton in at most 10 lines of pseudocode>

## In short
<the whole project as you would say it aloud in 60 seconds>
```

Writing rules:

- Snippets are copied from the source, at most 15 lines; mark cuts with `// ...`.
- Explain each annotation, library call or term the first time it appears,
  in more detail for technologies the user marked as new.
- Follow one example (same ids, same amounts) throughout.
- Mention boilerplate (config, DTOs, getters) once at most.
- State a "why" only when code, tests or docs support it; otherwise label it
  "likely".

## 4. Test it (if chosen)

End the last file with this section: 5 items, exactly 3 questions and 2 coding
exercises.

```markdown
## Test it

### Q1: <why or what-happens-if question>
<details><summary>Answer</summary>...</details>

### Exercise 1: <a use case this project does not handle yet>
**Goal:** <behaviour, with example input and expected output>
**Add:** `path/NewFile.java`

#### TODO
<skeleton: real package, imports and signatures; one `// TODO` per step,
each with a hint naming the existing class or method to copy from>

**Check it:** <a test to add, or command and expected result>
<details><summary>Extra hint</summary>...</details>
```

Exercises only add code: new files or new methods, leaving existing behaviour
as it is. Each reuses a pattern from the document and takes about 30 minutes;
the second is harder. The skeleton lives in the document, and the user types it
into the repo.

## 5. Verify

Open every cited `path:line` and compare it with the snippet. Fix mismatches.
For exercises, confirm each class, method and command they name exists, and
that the use case is not already implemented.

Done when every snippet, line range and reference matches the source. Reply
with the files written and anything you could not confirm.
