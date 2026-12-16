# fake-tests

A Claude Code skill that does a quick sanity check, while you code, that the tests are real. It finds "test theater": tests that look
and run like tests but would still pass if the code they claim to cover were wrong or gone.

## Why

Agents often write tests that look right, run green, and check nothing. Green tests then stand for progress that
is not there, and the work goes on from ground that isn't sound. This skill is a quick read of the tests right after
they were written or changed, so the fakes show up early.

It is not a quality gate. A clean report means "no obvious fakes", not "the tests are good". Once the code is
ready, the tests still need a real examination, mostly with a mutation testing package.

## Install

Copy the `fake-tests/` folder into a skills folder:

- for yourself, in every project: `~/.claude/skills/fake-tests/`
- for one repo: `<repo>/.claude/skills/fake-tests/`

## Use

```
/fake-tests                      # the test files the current change added or touched
/fake-tests tests/test_billing.py
/fake-tests tests/               # the test files under a folder
/fake-tests all                  # every test file in the repo
```

Claude may also run it on its own, after writing or changing tests, or when you ask whether the tests are real.

For each test it asks one question: what would have to be wrong in the real code for this test to fail? If the
answer is "nothing", it names the pattern:

1. Asserts nothing.
2. An assertion that cannot fail.
3. Checks the mock instead of the code.
4. Repeats the implementation.
5. The name promises more than the body checks.
6. Errors swallowed, or skipped without a reason.
7. Exercises code defined in the test file, never the real code.
8. Checks the language, the standard library or a framework.
9. Checks a behaviour the real code does not have.

It reads only: it runs no tests and changes no files. It reports only the clear cases, one line each, worst first:

```
tests/test_billing.py:41  test_charge  - 3, checks the mock - asserts 42, the value the patch returns; billing.charge never runs
```

Thin tests that still fail when the code breaks, specific `pytest.raises`, and mocks at real boundaries are not
reported. It doesn't fix anything unless you ask afterwards.
