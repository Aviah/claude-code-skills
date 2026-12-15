# Reading main's changes and mapping the fixes

This is the core of the preparation. It answers two questions before any conflict appears: what did main change,
and what must the branch do about each change?

## 1. Inventory

List the commits and the changed files between the divergence point and the pinned commit:

```
git log --oneline <merge-base>..<pinned>
git diff --stat <merge-base> <pinned>
```

Leave tests and docs out of the inventory; tests are updated together with the code they test. Group the changed
files by area of the system, in the project's own terms.

Then list what the branch changed (`git diff --stat <merge-base> <branch>`). The areas both sides touched are
where conflicts will come from. The areas only main touched are where silent breakage comes from, if the branch
uses that code.

## 2. Explore each area

For each area, read the actual code change on main: `git diff <merge-base> <pinned> -- <paths>`, and the files at
the pinned commit with `git show <pinned>:<path>`. Read the net change first; go to single commits only when the
net change is hard to follow.

If subagents are available, explore the areas in parallel, one agent per area, each returning the findings below
for its area. Give each agent the three commit ids and its paths, and the rule that only code counts as evidence.

For each change, find out:

- **What changed:** new or removed functions, changed signatures, renamed or moved modules, new or renamed
  fields, changed defaults, changed data shapes, swapped libraries.
- **Whether behavior changed,** or only the mechanism.
- **What it means for the branch:** does the branch import, call, subclass, extend or modify this code? Search
  the branch for the exact names. Decide: no effect, a conflict is likely, or the branch will break without a
  conflict.
- **What the specs say,** if `status.md` records any: which rules changed on main for this area. Main's specs at
  the pinned commit win.

Follow secondary effects. A renamed field is not only its definition: it is every reader and writer, and every
schema, serializer, query, configuration entry, string template and prompt that uses the old name.

## 3. Write `changes.md`

One section per area:

```markdown
## <area>

**What changed on main:** ...
**Interfaces that changed for callers:** ...
**Behavior:** changed (how) | mechanism only
**Effect on the branch:** none | conflict likely in <files> | breaks silently in <files>
**Specs that changed on main:** ... (if specs are recorded)
```

End with a section "To clarify" for anything that needs a closer look or a decision by the user.

This file is a map, not evidence. When a later step needs to know how main works, read main's code again.

## 4. Write `fix_map.md`

The fix map turns the analysis into actions. One entry per thing the branch must do:

```markdown
### F1: <short name>

- **Caused by:** <the change on main, with the commit or file>
- **Branch files:** <paths>
- **What to do:** <update the import path | pass the new argument | rename the field in readers and writers | ...>
- **When:** in conflict | after the integration
- **Kind:** mechanical | needs a decision
- **Why:** <one line>
```

- **In conflict** means the fix sits in lines both sides changed, so it is made while resolving that conflict.
- **After the integration** means git will merge the text without complaint and the fix is made as alignment.
- **Needs a decision** marks the few items where main's change forces a design choice on the branch: a new data
  flow, a feature of main that the branch's mechanism must now also support, or two sides whose intents
  contradict, with or without a conflict in the text. Design these against main's actual code, and take them to
  the user with options. Mechanical items need no design.

Also list the branch's own additions to shared files that must survive: guards, adapter calls, extra parameters,
registrations. They are easy to lose when main's version of a file is taken as the base.

## 5. Verify the fix map

Check every entry against four things: the code on the branch, the code on main at the pinned commit, the entries
in `changes.md`, and main's specs if `status.md` records any. Search for the exact import paths, field names and
function references the entry mentions. A claim of the form "X happens in function Y" is checked by reading Y.

Correct the map where it is wrong. An unverified fix map moves the guessing from the conflict to the document.

## Pitfalls

- **Analysing before pinning.** If main moves during the analysis, the diffs change and the map is stale.
- **Guessing how main works.** The plan must reflect main's actual implementation, not what seems logical.
- **Stopping at conflicts.** The dangerous changes are those in files the branch did not touch but depends on.
- **Treating the branch as the truth for shared code.** It was written against an older main.
