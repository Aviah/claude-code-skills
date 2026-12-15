# Resolving conflicts

A rebase replays the branch's commits one at a time on top of the pinned commit, and stops at each commit whose
change does not apply cleanly. A merge combines both sides at once, and stops once with every conflict.

## Main's side

"Ours" and "theirs" swap between the two methods, so name main's side explicitly:

| Method | Main's side | Take main's version of a file |
|---|---|---|
| Rebase | `HEAD`: main plus the branch commits already replayed | `git checkout HEAD -- <path>` |
| Merge | `MERGE_HEAD`: the pinned commit | `git checkout MERGE_HEAD -- <path>` |

In a rebase, never take the file from the pinned commit itself: that drops what the commits replayed before this
one did to it. Both commands also stage the file.

## Simple or complex

Sort each conflict before resolving it.

- **Simple:** a line or two, and mechanical. Adjacent edits, import lists, a rename main made, formatting, or a
  conflict that a mechanical fix-map entry covers. Resolve it under the approved plan, and add one line to "Simple
  resolutions" in `status.md`: the commit, the file, what was resolved.
- **Complex:** stop and ask the user, with options. A conflict is complex when:
  - **the two sides contradict each other:** they pursue goals that cannot both be met. This holds however small
    the conflict is;
  - the intent of either side is unclear;
  - the resolution would drop or rewrite logic of the branch;
  - no fix-map entry covers it, or its entry is marked "needs a decision";
  - main removed or moved the code;
  - it spans more than a few lines.

  Record the user's decision under "Decisions" in `status.md`.

When in doubt, it is complex.

## Rules

- **Main's version is the base.** Start from main's side of the conflicting lines.
- **Re-apply what the branch added on purpose,** in the form main's current code requires. If main renamed the
  function the branch calls, the re-applied call uses the new name. Resolve toward the state the fix map describes,
  not toward the branch's old state: restoring the old lines only to change them again later does the work twice
  and, in a rebase, leaves a broken commit in between.
- **Stay inside the conflict.** Fix-map items that are not in the conflicting lines wait for alignment. A resolution
  that also rewrites nearby code hides changes inside a replayed commit or the merge commit, where no one will look.
- **One conflict at a time.** In a rebase, finish each stop before the next; do not resolve several stops from
  memory of the first.
- **Use the fix map.** Find the entry for this conflict. If there is none, this is something the analysis missed:
  read main's code for these lines, add the entry, and treat the conflict as complex.
- **Keep the history.** In a rebase, do not squash, drop or reorder commits unless the agreed plan says so.

## Finishing a stop

Stage the resolved files by path, and check with `git diff --cached --name-only` that only they are staged, and
nothing under `.catch-up/`. Then, without opening an editor:

- **Rebase:** commit the resolution with the original commit's message and author,
  `git commit -C REBASE_HEAD`, then `git rebase --continue`.
- **Merge:** `git commit --no-edit`, which keeps git's prepared merge message.

## Special cases

- **The commit became empty** (rebase). Its change is already on main. Skip it (`git rebase --skip`) and note it
  under "Decisions". Skipping a commit that is not empty needs the user's approval.
- **Main deleted or moved the file the branch changes.** Find where the code went on main and apply the branch's
  change there. If the code is gone because main removed the feature, stop and ask the user.
- **Both sides added the same thing differently,** for example the same helper with two implementations. Keep
  main's, and adapt the branch's callers to it.
- **The same lines conflict again in later commits** (rebase). This is the cost of keeping every commit. Resolve
  each on its own merits; the earlier resolution is usually the starting point. If it happens many times, tell the
  user: git can record and reuse resolutions (`rerere`), which is a git setting for them to turn on, or the plan can
  change to a merge, with their approval.
- **A conflict in a generated or lock file.** Do not resolve it by hand. Take main's version (see the table above)
  and regenerate the file with the project's tool after the integration.

## When it is done

Record the integrated tip in `status.md`. The branch may not build yet, and after a rebase, commits in the middle of
it may not build at all: they were written against the old main. That is expected. Alignment commits on top make
the tip correct.
