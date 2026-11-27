# 05 - Writing an AGENTS.md

`AGENTS.md` (or `CLAUDE.md`, depending on the tool) is a plain Markdown file at the root of a repo that tells coding assistants how this project works. Think of it as the onboarding doc you'd give a contractor on day one, and one that you'd also be fine with a human reading.

A starting point is in [`templates/AGENTS.md`](../templates/AGENTS.md).

## What belongs in it

1. **How to run things.** Install, test, lint, build, the exact commands. This alone prevents most "it guessed the wrong test runner" problems.
2. **Layout.** Where the source, tests and generated files live. Two lines per directory is enough.
3. **Conventions that aren't obvious from the code.** "ESM only", "no dependencies", "errors are thrown as TypeError".
4. **Hard rules.** Things that must never happen: committing secrets, editing generated files, changing the public API without a changelog entry.
5. **How to verify.** What "done" means here: tests pass, `npm test` is clean, the README example still works.

## What doesn't

- Anything you can learn by reading `package.json`.
- Long style guides. Link a linter config instead.
- Aspirational rules nobody follows. The assistant will follow them, and your code will diverge from the humans'.
- Secrets, tokens, internal URLs.

## Keep it short and true

A 40 line file that's accurate beats 400 lines that are half stale. When a rule stops being true, delete it. When the assistant makes the same mistake twice, add one line.

## Test it

Open a fresh session and ask for a small change. Watch what it does before you correct it. Every wrong guess it makes is a missing line in the file.

## It's for people too

If your AGENTS.md has the commands and layout right, `CONTRIBUTING.md` can link to it. Two sources of truth for "how do I run the tests" is one too many.
