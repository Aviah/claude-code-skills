---
name: fake-tests
description: A quick sanity check during coding that the tests are real - finds "test theater", tests that look and run like tests but check nothing meaningful (no real assertion, an assertion that cannot fail, checking the mock, repeating the implementation). Use while coding, right after tests were written or changed, and when asked whether tests are real, so that progress stands on sound ground. Reads only and reports only the clear cases. Not a quality gate and not part of a release pipeline - it does not replace mutation testing.
argument-hint: [a path, several paths, or "all"; default: the tests the current change added or touched]
---
Find tests that would still pass if the code they claim to cover were wrong or gone.

**What this is for.** Agents often write tests that look right, run green, and check nothing. Green tests then stand for progress that is not there. This is a quick check during coding that the tests are real, so the work goes on from sound ground.

**What this is not.** It is not a quality gate and not a step on the way to production. A clean report means "no obvious fakes", not "the tests are good". Once the code is ready, the tests need a real examination, mostly with a mutation testing package. Say so if someone takes this report for more than it is.

**How.** By reading only: run no tests, change no files. Report only what is clear at sight, the cases where you know it when you see it. If you have to argue for a finding, or would need to run something to be sure, it is not a finding: leave it out.

## What to scan

- A path or paths given: those test files, or the test files under them.
- `all`: every test file in the repo.
- Nothing given: the test files the current change added or touched. Find them with read-only git (`git status --short`, and `git diff --name-only` against the main branch). If there are none, say so and ask what to scan.

Skip vendored and generated code.

## How to read a test

For each test function:

1. Read the whole test, with the fixtures and helpers it uses. An assertion inside a helper or a fixture counts.
2. Find what real code it calls. Open that code when a pattern below needs it (3, 4, 7, 8, 9). Don't guess what the code does from the test's name.
3. Ask one question: **what would have to be wrong in the real code for this test to fail?** If the answer is "nothing", it is theater. Name the pattern.

## The patterns

**1. Asserts nothing.** No assertion, or the only check is that no error was raised.

```python
def test_export():
    export(report)          # nothing is checked
```

**2. An assertion that cannot fail.** It is true whatever the code does.

```python
assert True
assert result == result
assert result is not None        # the function always returns a list
assert len(items) >= 0
assert isinstance(load(), dict) or True
```

**3. Checks the mock instead of the code.** The real work is patched out, and the test asserts what the mock was told to return, or only that the mock was called.

```python
@patch("billing.charge", return_value=42)
def test_charge(charge):
    assert billing.charge(order) == 42      # 42 came from the test
```

**4. Repeats the implementation.** The expected value is computed with the same formula or the same call as the code, so a wrong formula is wrong on both sides.

```python
assert total(items) == sum(i.price * i.qty for i in items) * 1.17
assert slugify(title) == slugify(title)
```

**5. The name promises more than the body checks.** `test_rejects_expired_token` that only builds a token, or `test_saves_and_reloads` that never reloads.

**6. Errors swallowed, or skipped without a reason.**

```python
try:
    parse(text)
except Exception:
    pass                              # passes either way

with pytest.raises(Exception):        # any error at all, even a typo in the test
    parse(text)

@pytest.mark.skip                     # no reason, no condition
```

**7. Exercises code defined in the test file, never the real code.** The test calls a helper, a fake, or a copy of the logic that lives in the test, and nothing from the code base.

**8. Checks the language, the standard library or a framework.** That a dict holds what was put in it, that a dataclass stores its fields, that `json.dumps` then `json.loads` round-trips, that an ORM saves a row with no code of ours in between.

```python
def test_user():
    user = User(name="ada")
    assert user.name == "ada"         # a plain dataclass
```

**9. Checks a behaviour the real code does not have.** The test passes for a reason unrelated to the code: it expects an error the code never raises on that path but something else does, it covers an input the code never receives or handles, or it asserts on a field or branch that does not exist in the real code.

## What is not theater

Don't report these:

- `pytest.raises(SpecificError)`, with or without `match`: that is an assertion.
- A mock at a real boundary (network, clock, filesystem, another service) when the test then asserts what our own code did with it.
- A test that is openly a smoke test ("imports", "starts", "does not crash") and is named that way. Report it only if its name claims more (pattern 5).
- Parametrized tests, property-based tests and snapshot tests, when the property or the snapshot comes from the code's real output.
- A weak test that still fails when the code breaks. Thin is not fake.
- A skip or xfail with a reason or a condition.
- Anything you are not sure about. Only the clear cases are reported.

## The report

Report only. Don't fix, don't rewrite, don't add tests, unless asked afterwards.

Start with one line: how many test files and tests were read, and how many findings.

Then the findings, worst first: tests that can never fail (patterns 1, 2, 3, 7, 8), then 9, 4, 6, 5. One line each:

```
tests/test_billing.py:41  test_charge  - 3, checks the mock - asserts 42, the value the patch returns; billing.charge never runs
```

After the pattern, say in a few words why this test cannot fail or what it leaves unchecked. Point at the line that shows it.

If nothing was found, say so plainly and say what was read: "no obvious fakes in N tests". Don't pad the report with style remarks, missing coverage, or praise.

Plain language, no jargon.
