# Explain a diff before you approve it

Handy for your own AI-assisted changes, and for PRs from others.

```
Here is a diff:

<paste `git diff` output>

Explain it to me like a reviewer would:

1. What behaviour changes for a user of this code?
2. Which parts of the diff are mechanical (renames, formatting, moved code) and
   which actually change logic?
3. What could break? Think about edge cases, callers elsewhere in the repo and
   error handling.
4. Is anything in the diff NOT explained by the stated goal: "<one line goal>"?
5. What would you test by hand that the existing tests probably don't cover?

Be specific and point at lines. If you aren't sure about something, say so
instead of guessing.
```

The explanation is a starting point. Open the diff yourself and confirm each claim, especially number 4.
