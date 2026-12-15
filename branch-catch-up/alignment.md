# Aligning and reviewing the code after the integration

The rebase or merge resolved what git could see. Alignment fixes what it could not: code that merged cleanly and no
longer fits main.

## Align

Work through the fix-map entries marked "after the integration".

- **Adapt the branch to main.** Change the branch's code to use main's current imports, signatures, field names
  and data shapes. Do not change main's code to suit the branch.
- **Keep what the branch added.** Check the list of branch additions to shared files from the fix map: each one
  must still be present and still be reached.
- **Follow main's way of doing the same thing.** Where main has an established way to perform an operation (the
  same helper, the same call, the same data flow), the branch's equivalent code uses it.
- **Commit in small, named steps** on top of the integrated tip, one per fix-map entry or per group of closely
  related entries, with the entry's id in the message. Do not fold alignment into the replayed commits or the merge
  commit.
- **Stage by path only,** and check with `git diff --cached --name-only` before each commit that nothing under
  `.catch-up/` is staged. Give the message with `-m`, so no editor opens.
- **Stop at contradicting intent.** If the text merged cleanly but the two sides' behaviors clash, it is a decision
  for the user: add a "needs a decision" entry to the fix map and ask, with options.
- **Mark each entry done** in `fix_map.md` as you go.
- **Regenerate** generated and lock files with the project's tools.
- **Update tests** together with the code they test. A test that fails because it still expects the old main is
  updated; a test that fails because behavior changed is a finding.

## Check main's new features

Main may have gained features that pass through code the branch replaced or extended. For each one found in the
analysis, check whether it works on the branch's path: a new option that the branch's alternative implementation
ignores, a new method the branch's adapter lacks, a feature switch with no counterpart. Add what is missing, or
list it as open if it needs a decision.

## Review

Review every alignment change, and the conflict resolutions, against three things:

- **The specs recorded in `status.md`,** if any: main's specs at the pinned commit win. Otherwise the tests and the
  fix map. Is behavior preserved, or changed exactly as main changed it?
- **Main's code for the same operations.** Does the branch now match main's names, calls and data flow?
- **The branch's own consumers.** For every piece of data whose name, format or type changed, check each place on
  the branch that reads it: field names, id formats, return types, at every call site.

Rely on the code. Read the diffs:

- `git diff <pinned>...HEAD`: the branch's whole change on the new base.
- After a rebase, `git range-diff <merge-base>..<reference> <pinned>..<integrated tip>`: how each commit changed.
  The reference is the tidied tip if the user tidied, otherwise the original branch.
- After a merge, `git show --remerge-diff <merge commit>`: how the conflicts were resolved (git 2.36 or later).

A reviewer with a fresh context finds more, because it is not anchored on the reasoning that produced the fixes.
If subagents are available, give one the pinned commit, the reference, the integrated tip, the fix map and these
three checks, and ask for findings only.

Write findings to `review.md`, most serious first, each with the file and line, what is wrong, the evidence, and a
suggested fix. Fix them, then verify.

## Pitfalls

- **Declaring success when the type checker is clean.** Renamed strings, keys, configuration entries, templates and
  prompts are invisible to it. Search for the old names.
- **Losing a branch addition silently.** Taking main's version of a shared file drops whatever the branch had
  added to it, with no error until the feature is used.
- **Fixing main.** If main's code looks wrong, report it; it is not part of this work.
- **Improving things on the way.** Cleanup that the catch-up does not require makes the result harder to verify
  against the original branch.
