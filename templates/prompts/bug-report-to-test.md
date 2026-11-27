# Turn a bug report into a failing test

Use this first, before any fix.

```
Here is a bug report:

<paste the issue>

Relevant files: <src/foo.js>, tests live in <test/foo.test.js>.

1. Write ONE test that reproduces this bug. It must fail right now, for the
   reason described in the report, not because of a typo or a missing import.
2. Don't change any source file yet.
3. Run the test and show me the failure output.
4. Tell me in one or two sentences where you think the cause is, and what you
   are unsure about.
```

After you've read the test and agree it captures the bug, continue with:

```
Now fix the bug with the smallest change you can. Don't modify the test I
approved. Run the full suite and show the result.
```
