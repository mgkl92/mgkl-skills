# Public Skills

Skills listed here are maintained in upstream repositories and referenced rather than copied. Install and update them with the Skills CLI or their upstream instructions. Fields marked `unknown` have not been verified.

## General

| Skill | Description | Upstream | License | Install |
| --- | --- | --- | --- | --- |
| [`baton`](https://github.com/blader/baton) | Hand off or resume an in-progress session between agents. | [blader/baton](https://github.com/blader/baton) | MIT | `git clone https://github.com/blader/baton.git ~/.claude/skills/baton` |
| [`chief-of-staff`](https://github.com/mattpocock/skills) | Pursue a long-running goal in a single session by coordinating subagents. | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/chief-of-staff`) | unknown | unknown |
| [`cmake`](https://github.com/mohitmishra786/low-level-dev-skills) | CMake build system guidance for C/C++ projects. | [mohitmishra786/low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills) (`skills/build-systems/cmake`) | unknown | unknown |
| [`code-review`](https://github.com/mattpocock/skills) | Review changes against repo standards and spec along two axes. | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/code-review`) | unknown | unknown |
| [`cpp-pro`](https://github.com/jeffallan/claude-skills/tree/main/skills/cpp-pro) | Write, optimize, and debug modern C++20/23 code. | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) | MIT | unknown |
| [`dbs-goal`](https://github.com/dontbesilent2025/dbskill) | Turn vague wishes into actionable, verifiable delivery goals. | [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill) (`skills/dbs-goal`) | unknown | unknown |
| [`find-skills`](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) | Find and install agent skills. | [vercel-labs/skills](https://github.com/vercel-labs/skills) | MIT | `npx skills add vercel-labs/skills@find-skills` |
| [`generate-test-cases`](https://github.com/mavka-ai/unit-tests-skills) | Analyze code and list test cases needed without writing code. | [mavka-ai/unit-tests-skills](https://github.com/mavka-ai/unit-tests-skills) (`skills/generate-test-cases`, commit `66d5aa34`) | unknown | unknown |
| [`generate-tests`](https://github.com/mavka-ai/unit-tests-skills) | Generate unit tests for existing code. | [mavka-ai/unit-tests-skills](https://github.com/mavka-ai/unit-tests-skills) (`skills/generate-tests`, commit `66d5aa34`) | unknown | unknown |
| [`gf-review`](https://github.com/ricky-yosh/agent-workflows/tree/main/skills/greenfield/gf-review) | Gate the greenfield workflow on user verification after implementation. | [ricky-yosh/agent-workflows](https://github.com/ricky-yosh/agent-workflows) | unknown | unknown |
| [`git-commit`](https://github.com/github/awesome-copilot/tree/main/skills/git-commit) | Create Conventional Commits from the current diff. | [github/awesome-copilot](https://github.com/github/awesome-copilot) | MIT | `npx skills add github/awesome-copilot@git-commit` |
| [`grill-me`](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | Interview-driven review to sharpen a plan or design. | [mattpocock/skills](https://github.com/mattpocock/skills) | unknown | unknown |
| [`how`](https://github.com/poteto/how) | Explain how something works in this codebase, including runtime flows and architecture; optionally critique architecture. | [poteto/how](https://github.com/poteto/how) (`skills/how`) | MIT | `npx skills add poteto/how@how -g -y` |
| [`humanizer`](https://github.com/blader/humanizer) | Rewrite AI-sounding text so it reads more naturally. | [blader/humanizer](https://github.com/blader/humanizer) | MIT | `npx skills add blader/humanizer --global` |
| [`humanizer-zh`](https://github.com/op7418/Humanizer-zh) | Remove AI-writing traces from Chinese text. | [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | MIT | `npx skills add https://github.com/op7418/Humanizer-zh.git` |
| [`latency-critical-systems`](https://github.com/affaan-m/ecc) | Optimize and verify latency-sensitive systems using p50/p95/p99 metrics. | [affaan-m/ecc](https://github.com/affaan-m/ecc) (`skills/latency-critical-systems`) | MIT | unknown |
| [`reverse-engineer-anything`](https://github.com/morluto/rea) | Reverse engineer native, managed, Electron, firmware, and browser targets. | [morluto/rea](https://github.com/morluto/rea) (`.agents/skills/reverse-engineer-anything`) | unknown | unknown |
| [`session-handoff`](https://github.com/yuzushi-dev/session-handoff/tree/main/skills/session-handoff) | Create or resume handoff documents and migrate sessions between coding agents. | [yuzushi-dev/session-handoff](https://github.com/yuzushi-dev/session-handoff) | unknown | unknown |
| [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Create, modify, evaluate, and optimize skills. | [anthropics/skills](https://github.com/anthropics/skills) (commit `c82f95bc`) | Apache-2.0 | unknown |
| [`socratic-tutor`](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) | Structured Socratic tutoring with diagnostic placement and spaced review. | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | unknown | `npx skills add janestreet/agent_skills@socratic-tutor` |
| [`static-analysis`](https://github.com/mohitmishra786/low-level-dev-skills) | Static analysis guidance for C/C++ using clang-tidy, cppcheck, and scan-build. | [mohitmishra786/low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills) (`skills/build-systems/static-analysis`) | unknown | unknown |
| [`teach`](https://github.com/mattpocock/skills) | Teach a new skill or concept within the workspace. | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/teach`) | unknown | unknown |
| [`test-cases`](https://github.com/stellarlinkco/myclaude) | Generate structured test cases from PRDs or user requirements. | [stellarlinkco/myclaude](https://github.com/stellarlinkco/myclaude) (`skills/test-cases`, commit `f2e75c12`) | MIT | unknown |

## Lark / Feishu

All skills below are distributed as individual tarballs from `https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/<name>.tar.gz`. License and install command are unknown.

| Skill | Description |
| --- | --- |
| [`lark-approval`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-approval.tar.gz) | Query, handle, search, and initiate Lark/Feishu approvals. |
| [`lark-apps`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-apps.tar.gz) | Build and host Miaoda (Spark) apps. |
| [`lark-attendance`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-attendance.tar.gz) | Query personal Lark/Feishu attendance records. |
| [`lark-base`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-base.tar.gz) | Operate Lark/Feishu Base (multi-dimensional tables). |
| [`lark-calendar`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-calendar.tar.gz) | Manage Lark/Feishu calendar events and meeting rooms. |
| [`lark-contact`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-contact.tar.gz) | Resolve and search Lark/Feishu contacts. |
| [`lark-doc`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-doc.tar.gz) | Read and edit Lark/Feishu Docs and Wiki content. |
| [`lark-drive`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-drive.tar.gz) | Manage Lark/Feishu Drive and cloud storage. |
| [`lark-event`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-event.tar.gz) | Listen to and consume Lark/Feishu real-time events. |
| [`lark-im`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-im.tar.gz) | Send messages and manage chats in Lark/Feishu IM. |
| [`lark-mail`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-mail.tar.gz) | Draft, send, read, and search Lark/Feishu mail. |
| [`lark-markdown`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-markdown.tar.gz) | Manage native Markdown files in Lark/Feishu. |
| [`lark-meeting`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-meeting.tar.gz) | Query meeting records, minutes, and transcripts. |
| [`lark-minutes`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-minutes.tar.gz) | Alias; delegate minutes-related requests to `lark-meeting`. |
| [`lark-note`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-note.tar.gz) | Alias; delegate note-related requests to `lark-meeting`. |
| [`lark-okr`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-okr.tar.gz) | Manage Lark/Feishu OKR cycles, objectives, and key results. |
| [`lark-openapi-explorer`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-openapi-explorer.tar.gz) | Discover native Lark/Feishu OpenAPI endpoints. |
| [`lark-shared`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-shared.tar.gz) | Set up and authenticate `lark-cli`. |
| [`lark-sheets`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-sheets.tar.gz) | Create and operate Lark/Feishu Sheets. |
| [`lark-skill-maker`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-skill-maker.tar.gz) | Create custom skills for `lark-cli`. |
| [`lark-slides`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-slides.tar.gz) | Create and edit Lark/Feishu Slides. |
| [`lark-task`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-task.tar.gz) | Manage Lark/Feishu tasks and to-do lists. |
| [`lark-vc`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-vc.tar.gz) | Alias; delegate VC-related requests to `lark-meeting`. |
| [`lark-vc-agent`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-vc-agent.tar.gz) | Alias; delegate VC agent requests to `lark-meeting`. |
| [`lark-whiteboard`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-whiteboard.tar.gz) | Query and edit Lark/Feishu whiteboards. |
| [`lark-wiki`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-wiki.tar.gz) | Manage Lark/Feishu Wiki spaces, members, and nodes. |
| [`lark-workflow-meeting-summary`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-workflow-meeting-summary.tar.gz) | Summarize meeting minutes into structured reports. |
| [`lark-workflow-standup-report`](https://open.feishu.cn/lark-cli/skills/regular/.well-known/agent-skills/lark-workflow-standup-report.tar.gz) | Generate daily agenda and unfinished-task summaries. |

## OpenSpec

These skills are part of the OpenSpec suite and are managed by the OpenSpec CLI. Source: [`Fission-AI/OpenSpec`](https://github.com/Fission-AI/OpenSpec). License: MIT.

| Skill | Set | Description |
| --- | --- | --- |
| [`openspec-explore`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-explore) | Core | Explore ideas and clarify requirements before a change. |
| [`openspec-propose`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-propose) | Core | Propose a new change with design, specs, and tasks. |
| [`openspec-apply-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-apply-change) | Core | Implement tasks from an OpenSpec change. |
| [`openspec-update-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-update-change) | Core | Revise an OpenSpec change and keep its artifacts coherent. |
| [`openspec-sync-specs`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-sync-specs) | Core | Sync delta specs into main specs without archiving. |
| [`openspec-archive-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-archive-change) | Core | Archive a completed OpenSpec change. |
| [`openspec-new-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-new-change) | Optional | Start a new change as an empty scaffold. |
| [`openspec-continue-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-continue-change) | Optional | Create the next planning artifact one at a time. |
| [`openspec-ff-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-ff-change) | Optional | Create every required artifact in one pass. |
| [`openspec-verify-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-verify-change) | Optional | Verify implementation matches change artifacts. |
| [`openspec-bulk-archive-change`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-bulk-archive-change) | Optional | Archive multiple completed changes at once. |
| [`openspec-onboard`](https://github.com/Fission-AI/OpenSpec/tree/main/skills/openspec-onboard) | Optional | Guided end-to-end OpenSpec onboarding. |
| [`draft-openspec-docs`](https://github.com/Fission-AI/OpenSpec/tree/main/.agents/skills/draft-openspec-docs) | Maintainer | Draft OpenSpec docs pages collaboratively. |
| [`release-openspec`](https://github.com/Fission-AI/OpenSpec/tree/main/.agents/skills/release-openspec) | Maintainer | Run the OpenSpec release workflow. |
| [`verify-openspec-docs`](https://github.com/Fission-AI/OpenSpec/tree/main/.agents/skills/verify-openspec-docs) | Maintainer | Fact-check OpenSpec documentation claims. |
| [`write-openspec-docs`](https://github.com/Fission-AI/OpenSpec/tree/main/.agents/skills/write-openspec-docs) | Maintainer | Write and revise pages in the OpenSpec docs tree. |

Installation: use the OpenSpec CLI (`openspec init`, then `openspec update` to keep skills current). The optional and maintainer skills are not installed by default in every profile.

## pi-browser-use

Bundled with the `pi-browser-use` npm package (`0.12.13`). Source: [`0xPlayerOne/pi-browser-use`](https://github.com/0xPlayerOne/pi-browser-use). License: MIT.

| Skill | Description |
| --- | --- |
| [`auth-bootstrap`](https://github.com/0xPlayerOne/pi-browser-use) | Initialize or reauthenticate the managed persistent browser profile. |
| [`browser-policy`](https://github.com/0xPlayerOne/pi-browser-use) | Policy for agents before any `browser_*` tool call. |
| [`derive-client`](https://github.com/0xPlayerOne/pi-browser-use) | Turn observed browser traffic into a standalone API client. |
| [`dogfood`](https://github.com/0xPlayerOne/pi-browser-use) | Exploratory testing playbook for bug hunts and quality passes. |
| [`gmail-auth`](https://github.com/0xPlayerOne/pi-browser-use) | Verify Gmail authentication in the persistent browser profile. |
| [`playwright-handoff`](https://github.com/0xPlayerOne/pi-browser-use) | Hand off browser automation to a Playwright run when needed. |
| [`triage-console`](https://github.com/0xPlayerOne/pi-browser-use) | Diagnose broken pages via snapshots, console errors, and network requests. |
| [`visual-qa`](https://github.com/0xPlayerOne/pi-browser-use) | Screenshot discipline for visual checks and viewport coverage. |

## pi-subagents

Bundled with the `pi-subagents` npm package (`0.81.0`). Source: [`nicobailon/pi-subagents`](https://github.com/nicobailon/pi-subagents). License: MIT.

| Skill | Description |
| --- | --- |
| [`council-mode`](https://github.com/nicobailon/pi-subagents) | Run a bounded supervisor-mediated advisor council. |
| [`pi-subagents`](https://github.com/nicobailon/pi-subagents) | Guidance for delegation to builtin or custom subagents. |
