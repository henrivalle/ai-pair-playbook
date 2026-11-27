# Refactor without changing behaviour

```
I want to refactor <function / module> in <path>. Goal: <e.g. split into
smaller functions, remove duplication>. Behaviour must stay exactly the same.

Steps:
1. First check the existing tests cover the behaviour you are about to touch.
   List any gaps. Add characterization tests for the gaps and run them against
   the CURRENT code. They must pass before you change anything.
2. Do the refactor in small steps. After each step run the tests.
3. Don't change the public API, error messages or output format.
4. Don't change existing tests. If you think one must change, stop and ask.

At the end give me: the list of steps, the test results, and anything whose
behaviour you are not 100% sure stayed identical.
```

Afterwards, run the mutation check from [chapter 03](../../docs/03-reviewing-ai-code.md): break the refactored code on purpose and make sure a test notices.
