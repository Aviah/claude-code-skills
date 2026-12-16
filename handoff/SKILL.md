---
name: handoff
description: Write HANDOFF.md and a kickoff prompt for the next session
disable-model-invocation: true
---
0. Location: default to `.work/`. If it exists, check `git check-ignore .work/`; if it is not ignored, warn me that the files would be committed. If it doesn't exist, recommend creating it, and ask before adding `/.work/` to `.gitignore`. Outside a git repo, just use `.work/`. Don't ask about the location unless I named another one.
1. Ask me clarifying questions first (AskUserQuestion), max 5.
2. HANDOFF.md must contain: Background (my intro and context, what already exists, and which of it is binding and which is not), Goals, Decisions made, Open questions WITH options, Rules/specs to follow, File structure freedom, Entry point for next session.
3. Write a short KICKOFF prompt that points at HANDOFF.md.
4. Plain language, no jargon. Do not edit other files, except `.gitignore` with my OK (step 0).
