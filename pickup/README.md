# pickup

A Claude Code skill that starts a fresh session from a handoff written by its partner,
[handoff](../handoff/README.md). It reads the handoff, confirms what it understood, checks that the repo still
matches, and then waits for you.

## Why

A handoff is a snapshot: by the time a new session reads it, branches may have moved and checks may fail. A new
session also tends to start working right away, sometimes on the wrong question. Pickup makes the start deliberate:

- You see in a few lines what the session understood, and can correct it before any work starts.
- Drift between the handoff and the repo shows up first, not halfway through the task.
- Gaps in the handoff come up while you still remember the answers.

See the [handoff README](../handoff/README.md#why) for when a handoff and a fresh session are useful.

## Install

Copy the `pickup/` folder into a skills folder:

- for yourself, in every project: `~/.claude/skills/pickup/`
- for one repo: `<repo>/.claude/skills/pickup/`

## Use

In a new session:

```
/pickup                          # reads .work/HANDOFF.md
/pickup path/to/HANDOFF.md       # reads another handoff
```

It runs only when you type it. It then:

1. Reads the handoff and the files its entry point names. If the handoff is missing, it says so and stops.
2. Sums up its understanding in at most 6 points: the goal, what is binding and what is not, the open questions, and
   the most important rules.
3. Checks the repo against the handoff with read-only commands, and reports any drift: a branch merged or missing,
   uncommitted changes, failing checks, or a different commit.
4. Lists anything in the handoff that is unclear or missing.
5. Asks what to start with.

It doesn't edit files, run commands that change state, or settle open questions on its own.
