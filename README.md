# MGKL's SKILL HUB

## Purpose

This repository collects the skills I use in my work and study, which can be divided into two categories: personal and public.

- **personal**: these skills are created with the assistance of `skill-creator` or some other tools, with each skill consisting of a `SKILL.md` and related documents.
- **public**: these skills are found with the assistance of `find-skills` or some other sources, and are included as submodules or references following their upstream licenses.

It's my pleasure if this repository is helpful to you.

## Skills

### Personal

| Skill | Description |
| --- | --- |
| [`learn-and-practice`](personal/learn-and-practice) | Learn a tool, library, framework, or language by alternating primary-source research with hands-on practice. |

### Public

| Skill | Description |
| --- | --- |
| `baton` | Hand off or resume an in-progress session between agents. |
| `chief-of-staff` | Pursue a long-running goal in a single session by coordinating subagents. |
| `cmake` | CMake build system guidance for C/C++ projects. |
| `code-review` | Review changes against repo standards and spec along two axes. |
| `cpp-pro` | Write, optimize, and debug modern C++20/23 code. |
| `dbs-goal` | Turn vague wishes into actionable, verifiable delivery goals. |
| `find-skills` | Find and install agent skills. |
| `generate-test-cases` | Analyze code and list test cases needed without writing code. |
| `generate-tests` | Generate unit tests for existing code. |
| `gf-review` | Gate the greenfield workflow on user verification after implementation. |
| `git-commit` | Create Conventional Commits from the current diff. |
| `grill-me` | Interview-driven review to sharpen a plan or design. |
| `how` | Explain how a codebase works and trace runtime flows; optionally critique architecture. |
| `humanizer` | Rewrite AI-sounding text so it reads more naturally. |
| `humanizer-zh` | Remove AI-writing traces from Chinese text. |
| `latency-critical-systems` | Optimize and verify latency-sensitive systems using p50/p95/p99 metrics. |
| `reverse-engineer-anything` | Reverse engineer native, managed, Electron, firmware, and browser targets. |
| `session-handoff` | Create or resume handoff documents and migrate sessions between coding agents. |
| `skill-creator` | Create, modify, evaluate, and optimize skills. |
| `socratic-tutor` | Structured Socratic tutoring with diagnostic placement and spaced review. |
| `static-analysis` | Static analysis guidance for C/C++ using clang-tidy, cppcheck, and scan-build. |
| `teach` | Teach a new skill or concept within the workspace. |
| `test-cases` | Generate structured test cases from PRDs or user requirements. |
| `lark-*` suite | 28 Lark/Feishu integration skills; see [`public/README.md`](public/README.md#lark--feishu). |
| `openspec` suite | 16 OpenSpec workflow, docs, and release skills; see [`public/README.md`](public/README.md#openspec). |
| `pi-browser-use` suite | 8 browser automation skills; see [`public/README.md`](public/README.md#pi-browser-use). |
| `pi-subagents` suite | 2 subagent orchestration skills; see [`public/README.md`](public/README.md#pi-subagents). |

See [`public/README.md`](public/README.md) for descriptions, upstream paths, install commands, and licenses.

## Install

The way to install the skills in the personal and public directories may differ, because some skills are not included in this repository directly but are referenced.

So please choose the best way following your AI agents' advice to fit your requirements.

```bash
# personal skill
npx skills add mgkl92/mgkl-skills --skill learn-and-practice -g -y
```

## Declaration

- Skills under `personal/` are maintained by me unless stated otherwise.
- Skills under `public/` are third-party works; all rights and licenses belong to their upstream repositories.
