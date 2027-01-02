---
name: code-lessons
description: >-
  Use when the user wants to learn or revisit how a repo's code works: gets the
  app running, has the user fire real requests, then explains what happened
  inside, and saves the lessons. Triggers: "lessons", "teach me this repo",
  "explain this project in a doc".
license: MIT
compatibility: "Requires Read/Grep/Glob/Bash/Write-equivalent tool access"
metadata:
  author: kaushik912
  version: "2.7.0"
  category: learning
  tags: ["learning", "tutorial", "code-reading", "test-driven-learning"]
---

Test-driven learning: the user learns by running the app, firing a request,
seeing the result, and only then reading what happened inside. Teach in chat,
one step at a time, and save the same material as lessons.

Style, in chat and in lessons: short bullets over paragraphs, one idea per line,
with commands and queries the user can run.

Arguments: project path (ask once if missing), optional topic.

## 1. Prepare

Find the entry points, main flows, how the app is configured and started, and
what data it needs. Tests show intent; docs may be stale, so code wins.

Check every run command and request yourself before handing it over. Use
throwaway data (temporary schema, database or directory), clean it up, and stop
what you started. Ask before starting Docker or other heavy services.

Pick 2-3 happy scenarios, simplest first. Done when you have seen each one's
real response.

## 2. Ask

At most two short rounds, each with 2-4 options drawn from this repo and a
recommended one:

1. **Focus**: which flow or scenarios.
2. **Background and debugging**: which technologies are new, and whether the
   user wants to step through with breakpoints (IDE or command line).

Stop asking when the user says to just start; use the recommendations. If the
user asks for a document only, skip the waiting in steps 3 and 4.

## 3. Get it running

Give only the bare minimum to get running, copy-pasteable:

- prerequisites, one line (point to existing setup docs);
- one way to start, preferring the IDE's one-click debug when the user wants
  breakpoints, plus one terminal command;
- one request that proves the app is up, with its expected output;
- the reset command, if runs leave data behind.

Prefer a config profile or env file over a block of exports. Leave out
troubleshooting, alternative setups and background. Wait until the user has it
running; if they paste an error, help with that one.

## 4. One scenario at a time

For each happy scenario:

1. **Fire**: give the exact request (`curl` or the stack's equivalent), and ask
   the user to run it and paste the response. Ask for a one-line prediction
   first. With breakpoints, name `path:line` and what to inspect there.
2. **Wait.** Explain only after the user replies. Give no internals beforehand.
3. **Behind the hood**: compare with their prediction, then show the path as
   pseudocode with a `path:line` on each step.
4. **Look**: one command that shows the effect (a query, a read request, a log
   line).

Pseudocode, not source code: plain verbs, real names, indentation for control
flow, at most 15 lines. Quote a real line only when its exact syntax is the
lesson.

```text
POST /orders
  controller            api/OrderController:21
    service, in one transaction      OrderService:30
      insert order                   :32
      for each item:
        claim stock only if enough   StockRepository:18
      any claim failed -> roll back, 409
```

Explain each framework feature or term the first time it appears, in more
detail for technologies the user marked as new. Keep one example (same ids,
same values) throughout.

## 5. More scenarios worth testing

List 4-6 for the user to try alone, each with the request, a question to
predict, and a collapsed answer with its pseudocode path. Favour those that
change the path: rejected input, conflicts, all-or-nothing, repeats,
concurrency. Where timing matters, say how to force it (a breakpoint that holds
one request while the other is sent).

Report a bug you find as a bug, with the request that shows it. Leave app code
unchanged.

## 6. Save

Write `<project>/lessons/lesson1.md` (run it), then `lesson2.md`, ... (at most
5), one flow each; split past about 200 lines. Ask before overwriting. Put
explanations and answers inside `<details>` so the file can be replayed: fire
first, then open.

```markdown
# <Project>: learn by running it

## Get it running
<the bare minimum from step 3, nothing else>

## Experiment 1: <scenario>
**Fire:** <request>
**Predict:** <question>
**Breakpoint (optional):** `path:line`, inspect <what>
<details><summary>What happened</summary>
<expected response, pseudocode path, command to look>
</details>

## More to try

## In short
<3-5 bullets: how the project works>
```

If the code has SQL (migrations, schema files or queries), add one short lesson
on it: bullet points summarising each table, its foreign keys and its indexes.
Text only, no diagrams. Then let the user try the tables: how to connect to the
project's database (its own client and settings), and a few queries to run.

The final lesson is testing exercises:

- basics of how the project's tests run (runner, app and data setup, commands);
- a few simple exercises, each a test case that is missing, disabled or not yet
  implemented, written as Given/When/Then bullets with a collapsed hint;
- skeleton test code that compiles, fails until implemented, and can pass;
  exercises that need app changes are marked as stretch.

## 7. Verify

Open every cited `path:line` and check it does what the pseudocode says. Run
every command and request once more against fresh data, and compare with the
expected output. Solve each exercise in a throwaway copy to prove it can pass.
State a "why" only when code, tests or docs support it;
otherwise label it "likely".

Done when both checks pass. Reply with the files written and anything you could
not confirm.
