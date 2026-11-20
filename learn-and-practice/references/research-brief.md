# Research brief

The whole of `mattpocock/skills@research`, plus the extra constraints this loop needs. `research` is ~30 lines; if it is installed, reuse it and hand it the brief below. If it is not, dispatch the subagent yourself with this text.

## Rules

- **One question domain per brief.** Write it as a sentence that a single document could answer. "How does DuckDB's optimizer decide join order" is a brief; "research DuckDB" is not.
- **Dispatch in parallel**, each with a fresh context window, so reading time overlaps. Collect paths, not prose, back into the main session.
- **Pin the version** in the brief and repeat it in every answer that depends on it.
- **Return a path plus a short digest**, never the full text into the main context.

## Primary sources, in priority order

1. Official documentation for the pinned version (check for a version selector; `next`/`latest` docs are a different version than the user's).
2. Source code and the repository's own tests/examples — these outrank prose whenever they disagree.
3. CHANGELOG, release notes, migration guides, breaking-change lists.
4. Specs, RFCs, and API references owned by the project.
5. Issue threads only when authored by maintainers, and only for "why", never for "what".

Not primary: blog posts, tutorials, Stack Overflow, YouTube, LLM write-ups, and the project's own marketing pages. Read them to find the primary source, cite only the primary.

## Brief template

```
You are a research subagent with a fresh context window. Answer exactly one question.

Question: <one question domain>
Version in play: <name> <exact version> (docs for other versions do not count)
Workspace: <absolute path>

Rules:
- Primary sources only, in the priority order given. Follow every claim back to the
  source that owns it.
- Every claim gets its URL plus the exact quote or code excerpt that backs it.
- Anything you cannot source goes under "UNVERIFIED" — never fill a gap from memory.
- Record the doc version you actually read if the site offers more than one.
- Write ./research/NNNN-<dash-case-slug>.md (next free number). Create nothing else.
  Do not touch MISSION.md, RESOURCES.md, lessons/, or practice/.

Return, and nothing more:
1. the path you wrote
2. 3-8 bullet takeaways, each marked CITATION or UNVERIFIED
3. open gaps the question exposed that need a follow-up brief
```

## File shape

```md
# <Question, as asked>

- Version: <name> <version>
- Researched: <date>
- Sources read: <n> primary, <n> rejected as secondary

## Findings

### <Claim as a one-line assertion>
<The mechanism, in 1-3 sentences.>
> "<exact quote or code excerpt>"
Source: <url> (docs version: <version>)

## UNVERIFIED
- <What could not be sourced, and which single source would settle it>

## Follow-ups
- <Question this opened>
```

## Failure modes to check before accepting a digest

- Docs version differs from the pinned version.
- Answer cites the project's blog announcing a feature that the pinned version does not have.
- "Deprecated" page read as current.
- Example taken from `main` while the user runs a release tag.
- A gap silently filled with plausible-sounding detail — this is what `UNVERIFIED` exists to prevent.
