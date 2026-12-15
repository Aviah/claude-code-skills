# Resolving conflicts

A rebase replays the branch's commits one at a time on top of the pinned commit, and stops at each commit whose
change does not apply cleanly. A merge combines both sides at once, and stops once with every conflict.

**Mind "ours" and "theirs".** They swap between the two methods. In a rebase, "ours" is main and "theirs" is the
branch's commit being replayed; in a merge, "ours" is the branch and "theirs" is main. To take main's version of a
file, name the commit instead: `git checkout <pinned> -- <path>`.

## Rules

- **Main's version is the base.** Start from main's side of the conflicting lines.
- **Re-apply what the branch added on purpose,** in the form main's current code requires. If main renamed the
  function the branch calls, the re-applied call uses the new name. Resolve toward the state the fix map describes,
  not toward the branch's old state: restoring the old lines only to change them again later does the work twice
  and, in a rebase, leaves a broken commit in between.
- **Stay inside the conflict.** Fix-map items that are not in the conflicting lines wait for alignment. A resolution
  that also rewrites nearby code hides changes inside a replayed commit or the merge commit, where no one will look.
- **One conflict at a time.** Resolve it and stage it by path. In a rebase, continue to the next stop; do not
  resolve several stops from memory of the first.
- **Stage by path only.** Never `git add -A` or `git add .`. Before `git rebase --continue`, or before committing
  the merge, check with `git diff --cached --name-only` that only the intended files are staged and nothing under
  `.catch-up/`.
- **Use the fix map.** Find the entry for this conflict. If there is none, this is something the analysis missed:
  read main's code for these lines before deciding, and add the entry.
- **Keep the history.** In a rebase, do not squash, drop or reorder commits unless the agreed plan says so.

## Special cases

- **The commit became empty** (rebase). Its change is already on main. Skip it (`git rebase --skip`) and note it in
  `status.md` under "Decisions".
- **Main deleted or moved the file the branch changes.** Find where the code went on main and apply the branch's
  change there. If the code is gone because main removed the feature, stop and ask the user.
- **Both sides added the same thing differently,** for example the same helper with two implementations. Keep
  main's, and adapt the branch's callers to it.
- **The same lines conflict again in later commits** (rebase). This is the cost of keeping every commit. Resolve
  each on its own merits; the earlier resolution is usually the starting point. If it happens many times, tell the
  user: git can record and reuse resolutions (`rerere`), which is a git setting for them to turn on, or the plan can
  change to a merge.
- **A conflict in a generated or lock file.** Do not resolve it by hand. Take main's version
  (`git checkout <pinned> -- <path>`) and regenerate the file with the project's tool after the integration.

## Record what was not planned

For each resolution that was not covered by a fix-map entry, add a line under "Decisions" in `status.md`: the
commit, the file, and what was decided. These lines are reported to the user at the end and explain differences
that the final comparison will show.

## When it is done

Record the integrated tip in `status.md`. The branch may not build yet, and after a rebase, commits in the middle of
it may not build at all: they were written against the old main. That is expected. Alignment commits on top make
the tip correct.
