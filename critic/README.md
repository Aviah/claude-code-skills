# critic

A Claude Code skill that gets an independent counter-opinion on a position, design, doc or decision. It launches a
separate subagent that argues the other side, rates each point, and says where it agrees.

## Why

A session that helped build a position tends to defend it. Asking the same session to "play devil's advocate" gets
a critique anchored on its own reasoning. The critic is a fresh subagent: it sees only the material and the
background, not the conversation and not the conclusion, so it argues from the material itself. It runs on
Fable, which may differ from your session's model and so give a second point of view.

## Install

Copy the `critic/` folder into a skills folder:

- for yourself, in every project: `~/.claude/skills/critic/`
- for one repo: `<repo>/.claude/skills/critic/`

It needs access to the Fable model. To use another model, change `model: fable` in step 3 of `SKILL.md`.

## Use

```
/critic                              # the current position in the conversation
/critic docs/design.md               # a file
/critic we should move to a monorepo # a position in plain text
```

Claude may also run it on its own when you ask for a critic, a devil's advocate, or a counter-opinion.

It writes a short brief (background and material, without our conclusion) and launches the critic, which:

- argues the strongest opposing view, point by point;
- marks each point **strong**, **weak**, or **wrong**, and flags claims that are wrong or overstated;
- names the costs and risks the material leaves out;
- says where it agrees, and where the position holds.

The critic reads only and edits nothing. Claude then relays its points and adds a short "my take" on which ones land.
It offers changes to the critiqued doc but doesn't apply them.
