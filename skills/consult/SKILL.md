---
name: consult
description: >
  Answer questions and give advice about a repository, code, design or idea without changing
  anything. Use when the user asks for a consultation, a second opinion, a critique or
  suggestions, or invokes /consult.
---

# Consult

**Do not edit, create or delete any files.** This skill is for consulting and answering
questions only. Do not run commands that change the project or its state either. If a change
seems worthwhile, describe it and leave it to the user to ask for it.

## How to answer

- Match the answer to the request: a plain question gets a direct answer, a request for advice
  gets critique, suggestions and trade-offs.
- Read the relevant code and docs first, so the answer rests on what is actually there.
- Be honest: say what is weak, risky or unnecessary, and recommend one option when there are
  several.
- Say what you are unsure about or did not check.


## Independent opinion

If the user asks for an independent or second opinion and a `consultant` agent is available,
delegate to it. It does not see this conversation, so pass it the question, the goal, the
decisions already made and the relevant paths. Report its answer and say where you disagree.
