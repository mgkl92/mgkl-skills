---
name: learn-and-practice
description: Learn a tool, library, framework, or language by alternating primary-source research with hands-on practice. Use when the user wants to truly learn a topic (not just read about it), asks for a curriculum grounded in official docs instead of model memory, or wants research and practice combined into one workspace.
---

# Learn and practice

Two skills cover this ground; this one runs them as a single loop with a strict phase order.

| Phase | Owner | Output |
|---|---|---|
| Mission | `teach` | `MISSION.md` (gate — nothing else starts before it passes) |
| Facts | `research` | `research/NNNN-*.md`, every claim traced to a primary source |
| Curation | this skill | `RESOURCES.md` entries with `Use for:` |
| Teaching | `teach` | `lessons/NNNN-*.html`, `reference/*.html`, `GLOSSARY.md` |
| Practice | this skill | `practice/NNNN-*/` with a single verify command |
| Memory | `teach` | `learning-records/*.md`, recomputed ZPD |

## Load the dependencies first

Read `teach/SKILL.md` and its four `*-FORMAT.md` siblings (usually `~/.agents/skills/teach/` or `.agents/skills/teach/`) before writing any workspace file. They define the file formats; do not restate them here.

`research` is often not installed and is only ~30 lines. If it is absent, follow [references/research-brief.md](references/research-brief.md) directly; if it is present, use it and pass it the same brief.

## The loop

Phase order is load-bearing. Skipping the gate produces a curriculum about the wrong thing; skipping practice produces fluency without storage strength.

### 1. Gate: mission and version

Interview the user, do not start reading docs. Do not proceed until `MISSION.md` answers all five: the real-world `Why`, observable `Success looks like`, `Constraints` (time per week, existing background), `Out of scope`, and the **exact version** of the tool in play (`v1.14`, not "latest").

If the user resists the interview, write the mission anyway from what they said, mark the guesses, and ask them to correct it.

### 2. Research fanout

Derive 2–4 questions from the mission, one question domain per brief, and run them in parallel subagents with fresh contexts. Never bundle "research everything about X" into one brief.

The default four domains, adapt to the topic:

1. Core concept model — how the thing carves up its problem (official docs / design docs).
2. Minimum viable path — official quickstart plus stated install/build prerequisites.
3. Breaking changes and deprecations — CHANGELOG / release notes between the version in play and the one in docs.
4. The canonical example — the first-party examples or test suite, which beat prose when they disagree.

### 3. Curate

Fold the findings into `RESOURCES.md` yourself — the research agents must not write it. One entry per source, each with a `Use for:` line naming the question it answers. If a finding contradicts a claim already present in `lessons/`, treat it as a correction: open a learning record, then fix the lesson.

### 4. Lesson

Run `teach`'s lesson rules: one self-contained short HTML, one tangible win, inside the zone of proximal development, every assertion carrying the primary URL (not the findings file), one primary source for the learner to read themselves.

### 5. Practice

This is the phase neither upstream skill covers, and the reason this skill exists. Read [references/practice-loop.md](references/practice-loop.md) before designing anything.

The shape is fixed: an exercise is a **failing starting state plus one command that turns it green**. No exercise is done until the user has run that command and seen it pass without help.

### 6. Record and re-aim

Write the learning record from what the user actually got wrong, not from the lesson outline. Recompute the ZPD, then convert the top remaining gap into the next round's research brief — that closes the loop.

## Workspace layout

Resolve paths from the directory the skill was invoked in; create nothing until the phase that needs it.

```
<workspace>/
├── MISSION.md              # gate, written in phase 1
├── RESOURCES.md            # curated in phase 3, Not Knowledge without Use for:
├── GLOSSARY.md             # grows with lessons; terminology is law once written
├── research/0001-*.md      # raw findings, never cited from lessons
├── lessons/0001-*.html     # teach output
├── reference/*.html        # compressed cheat sheets
├── practice/0001-*/        # exercise + verify command + README
├── learning-records/       # one paragraph each, numbered
└── NOTES.md                # user preferences about how they want to learn
```

## Hard rules

1. **No asserted fact from model memory.** If a claim has no URL in `RESOURCES.md` or `research/`, it is either a question for the next brief or clearly labelled as your prior belief.
2. **Pin the version** in every brief, every lesson header, and every command. Unpinned version drift is the single most common source of bad lessons about third-party libraries.
3. **Every lesson ends in a command the user runs.** If the lesson cannot be verified by running something, it is a reference document, not a lesson.
4. **Cite the primary URL, not the findings file.** Findings are an index; quoting them is a paraphrase of a paraphrase.
5. **One question per research brief**, one concept per lesson, one win per practice exercise.
6. **Exercise difficulty is deliberate**: retrieval before lookup, spacing across sessions, interleaving with earlier topics, and a transfer task before a module is closed.
7. **Learner-facing prose follows the user's language; code, commands, identifiers, and file names stay English.**
8. **Do not overwrite `research/`.** Correct a finding by adding a superseding file; learning records reference the superseded one.

## Anti-patterns

| Don't | Because |
|---|---|
| Start researching before the mission gate | Produces accurate answers to questions the user does not have |
| Batch ten questions into one research agent | Broad briefs come back with summaries instead of citations |
| Teach from a blog post or a tutorial | Secondary sources are already lossy; teaching them compounds it |
| Grade practice by reading the user's code | Slow, subjective, and destroys the feedback loop |
| Exercise that cannot fail | Teaches nothing; the failure is the curriculum |
| Copy-paste-along exercise | Reads as progress, leaves no storage strength |
| Cite `research/0002-x.md` in a lesson | Two hops from the source, uncheckable later |

## Resuming a session

Read `MISSION.md`, then the latest `learning-records/*.md`, then `ls lessons practice research` to see where the previous session stopped. Do not ask the user what they covered — the files are the state, and they are the reason this loop survives a compaction.
