# 03 - Reviewing AI-written code

AI-written code is usually well formatted, confidently named and plausible. That's exactly why it deserves a slower review than code from a colleague: the surface is polished, so your instincts relax.

## The checklist I actually use

**Does it do what I asked, and only that?**
- [ ] Diff touches only the files I expected
- [ ] No drive-by renames, reformatting or "improvements" in unrelated code
- [ ] No new dependency I didn't approve

**Are the tests real?**
- [ ] I deliberately broke the code (flip a condition, off-by-one) and a test failed. If nothing failed, the tests don't protect that line.
- [ ] Tests don't just repeat the implementation (`expect(add(2,2)).toBe(2+2)`)
- [ ] Edge cases: empty, null/undefined, very large, unicode, Windows paths, trailing slash
- [ ] No test was weakened, skipped or deleted in the same diff

**Is it honest about failure?**
- [ ] Errors are surfaced, not swallowed by a broad `catch {}` that returns a default
- [ ] No `TODO: implement` hiding behind a function that returns a fake value
- [ ] Exit codes and error messages make sense

**Does it match the codebase?**
- [ ] Same style and patterns as the neighbouring code
- [ ] No second helper doing what an existing one already does
- [ ] Names mean what they say

**Would I notice if it were wrong?**
- [ ] I ran it, not only the tests
- [ ] For parsing/regex code: I tried at least three inputs the tests don't cover
- [ ] For anything with an external spec: I compared against the spec, not against the assistant's explanation

## Smells specific to generated code

- **Invented APIs.** A method that doesn't exist in that library version. Check the docs for any call you haven't seen before.
- **Confident comments that describe intent, not behaviour.** `// validates the input` above a function that returns `true`.
- **Over-engineering.** A class hierarchy for a 20 line job. Ask for the simplest version.
- **Tests that mock the thing under test.**
- **Fixes that silence the error** (`try/catch`, `?.`, `|| ''`) instead of fixing the cause.

## Mutation check in 30 seconds

You don't need a tool. After the tests pass:

1. Change one operator or constant in the new code.
2. Run the tests.
3. They should fail. If they don't, add a test until they do.
4. Revert.

It's a poor man's mutation test, and it exposes tests that pass no matter what the code does.

## When to throw the whole thing away

If you can't explain the approach after reading it twice, delete it and ask for something smaller. The cost of regenerating is low. The cost of maintaining code you don't understand isn't.
