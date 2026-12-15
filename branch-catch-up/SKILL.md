---
name: branch-catch-up
description: Catch up a long-lived branch with a main branch that has moved far ahead. Analyses what main changed, maps what the branch must fix, then rebases or merges on a separate working branch, aligns the code and verifies.
argument-hint: [target branch or commit, default: the repo's main branch]
disable-model-invocation: true
---

# Catch up a long-lived branch

Target: $ARGUMENTS

Throughout this skill, *main* means the target: the repo's main branch, or the branch or commit given above.

A branch that has been apart from main for weeks cannot be caught up mechanically. Main has renamed fields, changed
interfaces and moved modules, and each conflict asks a question that the conflict markers alone cannot answer: what
did main intend here, and what does the branch still need? Some breakage produces no conflict at all: the text
merges cleanly and the code is wrong.

So the catch-up is treated as a piece of engineering with two halves. First understand what main changed and write
down what the branch must do about it. Only then integrate. The analysis is most of the work, and it is what makes
the conflicts easy.

Use this for a branch that works but whose base is stale. For a branch a few commits behind, a plain rebase or
merge is enough; say so and stop.

## Ground rules

- **The code is the only evidence.** Commit messages, pull request descriptions, comments and docs tell you where
  to look. They do not tell you what the code does. A commit titled "rename X to Y" may also have changed Z.
- **Main wins for shared code.** After the integration, main's version of anything both sides touched is the base.
  The branch adapts to main, never the reverse.
- **What the branch added on purpose is kept,** re-applied on top of main's version.
- **The target does not move.** All analysis is against one pinned commit.
- **The original branch is never touched.** All work happens on a working branch, `<branch>-catch-up`. The original
  branch is the backup and the way back. Moving the original branch to the result is the user's step.
- **Prefer the less destructive choice,** even when it costs more approvals or more steps for the user. A step that
  rewrites history or can discard work is offered to the user to run, not run.
- **Nothing leaves the machine.** Never push, and never force-push.
- **The user approves every step that changes git state.** The fetch and the setup in steps 1 and 2 are asked for
  as they come; the rebase or merge waits for the plan approved in step 7. The user's own rules about git commands
  apply throughout: if they require approval for each state-changing command, ask each time.
- **Stage by path.** Stage only the files you resolved or changed, by name. Never `git add -A`, `git add .` or
  `git commit -a`. Before each commit and each `git rebase --continue`, check with `git diff --cached --name-only`
  that nothing under `.catch-up/` is staged.

## Working files

You create and maintain four notes files during the run. They live in one folder at the repo root:
`.catch-up/<date>_<branch>/`, for example `.catch-up/2026-12-15_feature_queue/` (today's date, and the branch name
with `/` replaced by `_`).

| File | Created in | Holds |
|---|---|---|
| `status.md` | step 2 | The pinned commits, the decisions, and the checklist of steps. Update it after every step |
| `changes.md` | step 4 | What main changed, by area |
| `fix_map.md` | step 5 | What the branch must do about each change |
| `review.md` | step 10 | Findings of the review after alignment |

The folder must never be committed: commits made now would become part of the branch. It is kept out of git by an
ignore entry, set up in step 2. Untracked files survive a rebase and a merge.

`status.md` starts from this template:

```markdown
# Catch-up of <branch> with <target>

- Branch: <name>, tip <commit> (untouched; the backup)
- Working branch: <branch>-catch-up
- Pinned target: <commit> (<target name>)
- Diverged at: <commit>
- Commits ahead: <n> on the branch, <n> on the target
- Merges of main in the branch: <none | list>
- Remote: <no upstream | upstream, in sync or not | shared with others: yes/no/unknown>
- Specs: <paths, or none: tests and main's code are the reference>
- Checks before: <commands and results>
- Method: <merge | rebase | agent decides (step 7)>, chosen in step 1
- Integrated tip: <recorded in step 8, before alignment>

## Steps

- [ ] 1. Method chosen, target updated and pinned
- [ ] 2. Working branch and notes set up
- [ ] 3. Starting point recorded
- [ ] 4. Main's changes read (`changes.md`)
- [ ] 5. Fix map written and verified (`fix_map.md`)
- [ ] 6. Checked against the specs
- [ ] 7. Plan approved by the user
- [ ] 8. Rebased or merged
- [ ] 9. Code aligned
- [ ] 10. Alignment reviewed (`review.md`)
- [ ] 11. Verified
- [ ] 12. Reported

## Decisions

<decisions by the user, and conflict resolutions the fix map did not cover: commit, file, what was decided>

## Open

<what is left>
```

## Continuing an earlier run

Before step 1, check whether a run is already under way:

- **A rebase or merge is in progress** (`git status` says so): the run stopped in step 8. Find the working branch
  that `git status` names and its `status.md`, tell the user, and continue resolving as
  [conflicts.md](conflicts.md) describes.
- **A `.catch-up/*/status.md` names the current branch or its working branch,** and its checklist is not complete:
  tell the user, switch to the working branch if needed, and continue from the first unchecked step. Do not fetch
  or re-pin; the run keeps its pinned target.
- **`<branch>-catch-up` exists but no `status.md` names it:** it is left over from something else. Ask the user what
  to do. Never reuse or overwrite it.

Otherwise, start at step 1.

## Steps

Each step informs the next. Do them in order.

### 1. Choose the method, update and pin the target

- Ask the user how to integrate: merge main into the branch, rebase onto main, or let you decide. Many teams have
  a fixed convention, so the user's choice stands; if they leave it to you, you recommend one in step 7.
- If no target was given, find the repo's main branch: the remote's default branch
  (`git symbolic-ref --short refs/remotes/origin/HEAD`), otherwise `main` or `master` if one exists. If it is still
  unclear, ask.
- If the target is a branch with a remote counterpart, tell the user which branch will be updated and pinned, and
  ask to fetch and fast-forward it: `git fetch origin <target>:<target>`. This updates the local branch without a
  checkout. If it fails, because the local target has commits the remote lacks or is checked out in another
  worktree, stop and tell the user.
- If the target is a commit, or there is no remote, use it as it is and say so.
- Pin: resolve the target to a commit id (`git rev-parse <target>`). Find where the branch diverged
  (`git merge-base`) and count what is ahead on each side (`git rev-list --count`).
- If the branch is only a few commits behind and the two sides touch different areas, a plain rebase or merge is
  enough: say so and stop.

If the target moves later and the user wants the newer commit, re-pin, record it, and re-check the analysis
against the added commits.

### 2. Set up the working branch and the notes

- The working tree must be clean. If it is not, stop and tell the user.
- Create the working branch at the branch's tip and switch to it: `git switch -c <branch>-catch-up`.
- Create the notes folder. If git does not ignore it (`git check-ignore -q .catch-up/`), ask the user to approve
  adding `/.catch-up/` to `.gitignore`, and commit that change alone on the working branch. It becomes part of the
  branch like any other commit, and keeps the working tree clean for the rest of the run.
- Create `status.md` from the template above, with what step 1 found.

### 3. Record the starting point

Record in `status.md`:

- **Merges of main into the branch:** `git log --merges --oneline <merge-base>..<branch>`. If there are any, the
  divergence point is the last merged main commit, which is right for the analysis. They also work against a
  rebase: it drops merge commits, and every conflict resolved in them comes back.
- **The remote:** whether the branch has an upstream, and whether it is in sync. If the remote has commits the
  local branch lacks, stop and tell the user. Ask whether other people work on the branch, if it is not clear.
- **Specs:** ask the user whether there are specs or design documents (requirements, ADRs, API or schema
  definitions) that should govern the result, and where. Without any, the tests and main's code at the pinned
  commit are the reference.
- **Checks:** run the project's checks (tests, lint, type check) on the branch as it is, and record the results.
  Failures that exist before the catch-up must not be mistaken for damage done by it.

If the user chose a method in step 1 and these findings work against it, for example a rebase of a branch that
contains merges of main or that others work on, warn once, with the cost, and let the user confirm or switch.
Never override their choice.

### 4. Read what main changed

Follow [analysis.md](analysis.md). Create `changes.md` in the notes folder: for each area, what changed in the code
and what it means for the branch.

### 5. Write and verify the fix map

Also in [analysis.md](analysis.md). Create `fix_map.md` in the notes folder: every action the branch needs, each
marked as arising in a conflict or as alignment after the integration, and each checked against the code on both
sides.

### 6. Check against the specs

If step 3 recorded specs, the most recent ones win: the specs as they are on main at the pinned commit say what the
system must do, and the branch's code is aligned to them.

- Spec changes the branch made for its own feature are branch additions and are kept. If both sides changed the
  same rule, the user decides.
- If main's code and main's specs disagree, report it. Do not edit specs.

Read the fix map against those specs: a rule that changed on main can expose work the map missed.

Without specs, skip this step.

### 7. Agree the plan

Give the user a short plan and wait for approval:

- **Size:** commits on each side, the areas that collide, the number of fix-map items of each kind.
- **Method:** if the user chose one in step 1, confirm it. If they left it to you, recommend one for this branch
  from the table below, with the reason.

  | Method | When it fits | Cost |
  |---|---|---|
  | Merge main into the branch | The branch is shared, it already contains merges of main, or the conflicts would repeat across many commits. Recommend it when the case is unclear | A merge commit and a non-linear history. Conflicts are resolved once. The result can be pushed normally |
  | Rebase onto main | The branch is private, its history is linear, and the team wants a linear history | Rewrites the working branch's history. The same lines may conflict in several commits, and commits in the middle may not build until the alignment commits. Publishing it needs a force-push |

- **Tidying, if it would help:** when many small or fix-up commits touch the same lines, recommend that the user
  tidy the working branch before a rebase (`git rebase -i <merge-base>`). That is their step, since it rewrites
  history and needs their judgment on what belongs together. Pause, and continue once they are done. The original
  branch stays untouched.
- **Decisions needed:** fix-map items that require a design choice, with options.
- **What will be run:** the rebase or merge on the working branch, and commits for alignment. Nothing is pushed.

### 8. Rebase or merge

1. Start the agreed method on the working branch, against the pinned commit: `git rebase <pinned>` or
   `git merge <pinned>`.
2. Resolve each stop as [conflicts.md](conflicts.md) describes.
3. When it is done, record the integrated tip in `status.md`, before any alignment commit. Step 11 compares against
   it.

If it goes wrong beyond repair, `git rebase --abort` or `git merge --abort` returns the working branch to where it
was. Tell the user before abandoning the work that way.

### 9. Align the code

Follow [alignment.md](alignment.md): work through the remaining fix-map items in separate commits on top of the
integrated tip, and check whether main's new features need a counterpart on the branch.

### 10. Review the alignment

Also in [alignment.md](alignment.md). Ideally done with a fresh context (a subagent given the fix map and the diff,
not your reasoning). Create `review.md` in the notes folder with the findings, and fix them before the next step.

### 11. Verify

- Run the same checks as in step 3 and compare. Anything that passed before must pass now.
- Check that no commit of the branch was lost:
  - After a rebase, compare the original and the rebased commits with
    `git range-diff <merge-base>..<branch> <pinned>..<integrated tip>`. It lists each original commit as matched,
    changed or missing. Every change and every missing commit must trace to a fix-map item or a recorded decision.
    A commit that went missing was either already on main, which is fine and worth noting, or dropped by mistake.
  - After a merge, `git merge-base --is-ancestor <branch> HEAD` confirms that every original commit is kept.
    Review how the conflicts were resolved with `git show --remerge-diff <merge commit>` (git 2.36 or later).
- Run the system end to end if the project has a way to do so.

### 12. Report

Tell the user:

- the pinned target, the original branch (untouched) and the working branch's tip;
- the checks before and after;
- the decisions made in conflicts that were not covered by the fix map;
- behavior of main that the branch now supports, or does not yet;
- what is left open;
- how to adopt the result, which is theirs to do: move the original branch to the working branch's tip
  (`git branch -f <branch> <branch>-catch-up`) and push it. After a rebase, updating the remote branch needs a
  force-push (`git push --force-with-lease`); after a merge, a normal push is enough;
- how to discard it instead: delete the working branch. The original branch is as it was.
