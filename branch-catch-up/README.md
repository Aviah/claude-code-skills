# branch-catch-up

A Claude Code skill for bringing a long-lived branch up to date with a main branch that has moved far ahead. It
treats the catch-up as engineering: analyse what main changed, map what the branch must fix, agree a plan, then
rebase or merge, align the code, review and verify.

## Install

Copy the `branch-catch-up/` folder into a skills folder:

- for yourself, in every project: `~/.claude/skills/branch-catch-up/`
- for one repo: `<repo>/.claude/skills/branch-catch-up/`

## Use

On the branch to be caught up, with a clean working tree:

```
/branch-catch-up            # with the repo's main branch
/branch-catch-up develop    # with another branch or a commit
```

It first asks whether to merge, rebase, or let it decide. It asks before every step that changes git state, and
stops for your approval of the plan before the rebase or merge. All work happens on a separate working branch,
`<branch>-catch-up`; your original branch is never touched. It never pushes: adopting the result is your step.

Working notes go to a `.catch-up/` folder in the repo, ignored by git, so an interrupted run can be continued.

## Files

| File | Holds |
|---|---|
| `SKILL.md` | The steps, the ground rules and the approval points |
| `analysis.md` | Reading main's changes; the fix map and how to verify it |
| `conflicts.md` | Rules for resolving conflicts during the rebase or merge |
| `alignment.md` | Code alignment after the integration, and its review |
