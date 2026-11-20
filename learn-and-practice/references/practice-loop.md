# Practice loop

`teach` optimises for knowledge and lessons. This file covers the other half: turning a lesson into a skill that survives the week.

## The shape of one exercise

An exercise is **a failing starting state plus one command that turns it green**.

- `practice/NNNN-<slug>/` holds real code in a real toolchain — not pseudocode, not a quiz.
- One `README.md` states the goal in the user's language, the command to run, and the expected failure before they start.
- One verify command: `npm test`, `pytest -k <name>`, `cargo test <name>`, or a tiny `verify.mjs` / `verify.py`. On Windows prefer a JS/Python verifier over a bash script so it is one command in either shell.
- The user runs it. You never declare it passed.

Sizing: 5–20 minutes, one concept, one visible win. If it needs two concepts, it is two exercises.

## Difficulty is the tool

Knowledge acquisition wants low difficulty; skill acquisition wants just enough friction. Apply these in order:

1. **Retrieval before lookup** — state the target and withhold the answer. "Which flag re-enables the cache?" beats "here is the flag".
2. **Spacing** — re-run an earlier exercise's verify command at the start of a later session, before new material.
3. **Interleaving** — once two topics exist, an exercise that needs both, without labelling which.
4. **Transfer** — close a module with the same idea in a shape the lesson never showed.

## Escalation ladder

Each rung is a different exercise type, and harder ones only make sense after the one below:

1. **Reproduce** — run the official example, change one input, predict the output first.
2. **Modify** — alter behaviour in a sandbox copy; verify with an assertion.
3. **Build from scratch** — smallest version of the thing, no reference open.
4. **Debug broken** — hand them a subtly wrong version with a failing test; they find it.
5. **Tradeoff** — two implementations, one command that measures both, they defend a choice in writing.

Rung 3 and up is where learning actually happens. Do not camp on rung 1 because it succeeds.

## Feedback must be automatic

Tight loop or no loop. Acceptable feedback: a test, a CLI exit code, a diff, a printed measurement. Unacceptable: "paste your code and I'll review it" — that trades the user's iteration speed for your latency.

When a check fails, give the smallest next question, not the fix. One hint per attempt.

## Capture the failures

A wrong answer, a wrong prediction, a compile error the user did not expect — that is the highest-value data in the whole workspace, and it is what makes the zone of proximal development computable. Write it into a learning record immediately, with what they predicted versus what happened.

## Anti-patterns

| Don't | Because |
|---|---|
| Exercise that cannot fail | The failure is the curriculum |
| Copy-paste-along tutorial | Reads as progress, leaves no storage strength |
| Graded by your opinion of their code | Slow, subjective, kills the loop |
| 100-line exercise | Working memory is smaller than you think |
| Quiz with unequal option lengths | Format leaks the answer |
| Explaining the mechanism before they attempt it | Removes the retrieval that builds storage strength |
