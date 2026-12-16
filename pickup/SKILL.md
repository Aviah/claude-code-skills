---
name: pickup
description: Start a session from a handoff - read .work/HANDOFF.md, confirm understanding, check the repo state, then wait
argument-hint: [path to the handoff, default .work/HANDOFF.md]
disable-model-invocation: true
---
1. Read the handoff: the path I gave, else `.work/HANDOFF.md`. If it's missing, say so and stop. Read the files its entry point names.
2. Confirm your understanding in at most 6 bullets: the goal, what is binding and what is not, the open questions, and the rules that matter most.
3. Check the real state against the handoff with read-only commands only (git status, branch, log, and the checks the handoff lists). Report any drift: a branch merged or missing, uncommitted changes, failing checks, a different commit.
4. List anything in the handoff that is unclear or missing.
5. Stop and ask what to start with. Don't edit files, don't run state-changing commands, and don't settle open questions.
6. Plain language, no jargon.
