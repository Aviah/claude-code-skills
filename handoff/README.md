# handoff

A Claude Code skill that ends a session by writing a handoff for the next one: a `HANDOFF.md` with everything a
fresh session needs, and a short kickoff prompt to start it with. Its partner, [pickup](../pickup/README.md), starts
the next session from that handoff.

## Why

A long session builds up context: the reasoning behind each decision, dead ends, and assumptions nobody wrote down.
That context helps while you build, and gets in the way when you want a clean start. A handoff keeps what matters
and drops the rest:

- **Unbiased audit or review.** A fresh session reviews the work without the reasoning that produced it, so it
  doesn't take the same decisions for granted.
- **Second opinion.** Have a fresh session question the decisions and open questions in the handoff.
- **Context limits.** Restart cleanly before automatic compaction drops detail on a long task.
- **Plan here, build there.** Plan in one session and build in another, or the other way round. Each can use a
  different model.
- **Parallel work.** Several sessions or worktrees start from the same handoff, one per open question or approach.
- **Pausing.** Stop for the night or for a week, and come back to a written record of where things stood.
- **Handing to someone else.** A teammate, or a cloud or background session.

## Install

Copy the `handoff/` folder into a skills folder:

- for yourself, in every project: `~/.claude/skills/handoff/`
- for one repo: `<repo>/.claude/skills/handoff/`

## Use

```
/handoff
```

It runs only when you type it. It asks up to 5 clarifying questions (if older notes or an earlier handoff are in
the folder, one of them is whether those still bind), then writes:

- `.work/HANDOFF.md` with Background, Goals, Decisions made, Open questions with their options, Rules and specs to
  follow, how free the next session is to change the file structure, and an entry point for the next session.
- A short kickoff prompt that points at `HANDOFF.md`. Paste it into a new session, or run `/pickup` there.

`HANDOFF.md` stands on its own: what still holds from older notes is copied into it, and it says which older files
not to read. The entry point gives the next session everything `/pickup` needs, so it doesn't have to ask:

- the files to read, in order;
- the exact read-only commands that check the repo, with the expected result of each;
- what the session can't check, and the command for you to run instead;
- how commits are handled, and whether any permission you gave carries over;
- what to ask you first.

Before it finishes, it walks through `/pickup`'s steps against the handoff and fills any gaps, then tells you which
choices it made on its own, so you can check them.

By default the files go to `.work/` in the current folder. To use another folder, name it when you run `/handoff`. If `.work/` is not ignored by git, it warns you. If `.work/` doesn't
exist, it suggests creating it, and asks before adding `/.work/` to `.gitignore`. It doesn't edit any other files.
