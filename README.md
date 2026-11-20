# mgkl-skills

Personal agent skills. Each top-level directory is one skill: a `SKILL.md` with frontmatter, plus any references or assets it needs.

## Skills

### `learn-and-practice`

Learn a tool, library, framework, or language by alternating primary-source research with hands-on practice.

It runs six phases in a fixed order — mission, research, curation, lesson, practice, record — and refuses to skip ahead:

- **Mission** gates everything else. No research starts until the real-world goal, observable success criteria, constraints, out-of-scope topics, and the exact pinned version are written down.
- **Research** fans out into parallel subagents, one question domain each, against primary sources only (official docs for the pinned version, source code, CHANGELOG, specs). Every claim carries the URL and the exact quote that backs it; anything unsourceable is marked `UNVERIFIED` instead of invented.
- **Practice** is a failing starting state plus one command that turns it green. Feedback is automatic — a test, an exit code, a diff — never "paste your code and I'll review it".
- **Records** capture what the learner got wrong, which is the only reliable input for choosing what to teach next.

It composes two skills rather than reimplementing them: mission, lesson, and learning-record formats come from [`mattpocock/skills@teach`](https://github.com/mattpocock/skills), and the research contract is inlined so the loop still works when `research` is not installed.

## Install

```bash
# one skill
npx skills add mgkl92/mgkl-skills@learn-and-practice -g -y

# everything in this repo
npx skills add mgkl92/mgkl-skills -g -y
```

Or copy the skill directory into `~/.agents/skills/` (or `.agents/skills/` in a project) and run `/reload`.

## Usage

```
/skill:learn-and-practice learn duckdb — goal: write my own extensions and tune queries
```

Expect it to ask five questions before it reads any documentation. The version question matters most: version drift is the top source of bad lessons about third-party libraries.

## Layout

```
<workspace>/            # created by the skill, in the directory it was invoked from
├── MISSION.md
├── RESOURCES.md
├── GLOSSARY.md
├── research/0001-*.md
├── lessons/0001-*.html
├── reference/*.html
├── practice/0001-*/    # exercise + verify command + README
├── learning-records/
└── NOTES.md
```
