---
name: handoff
description: Write HANDOFF.md and a kickoff prompt for the next session
disable-model-invocation: true
---
0. Location: default to `.work/`. If it exists, check `git check-ignore .work/`; if it is not ignored, warn me that the files would be committed. If it doesn't exist, recommend creating it, and ask before adding `/.work/` to `.gitignore`. Outside a git repo, just use `.work/`. Don't ask about the location unless I named another one.
1. Ask me clarifying questions first (AskUserQuestion), max 5. If older notes or an earlier handoff exist in that folder, one of the questions is whether they are still binding.
2. HANDOFF.md must contain: Background (my intro and context, what already exists, and which of it is binding and which is not), Goals, Decisions made, Open questions WITH options, Rules/specs to follow, File structure freedom, Entry point for next session.
3. HANDOFF.md stands on its own. Carry over what still holds from older notes into it, instead of pointing the next session at them, and say which older files not to read. Don't edit those files.
4. The Entry point must hold everything `/pickup` needs, so the next session asks for nothing that could have been written down:
   - the files to read, in order, and that nothing else is needed;
   - the exact read-only commands that check the state, each ready to copy, with what to expect from each (branch, newest commit, clean tree, test count, the output of each check);
   - what cannot be checked from the session, and the line to give me to run instead;
   - how commits are handled: any permission I gave in this session, and whether it carries over or must be asked again;
   - what to ask me first.
5. Write a short KICKOFF prompt that points at HANDOFF.md.
6. Before finishing, go through `/pickup`'s steps against HANDOFF.md, one by one, and fix what is missing. Then tell me what you decided yourself, so I can check it.
7. Plain language, no jargon. Do not edit other files, except `.gitignore` with my OK (step 0).
