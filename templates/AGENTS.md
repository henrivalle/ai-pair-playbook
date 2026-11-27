# AGENTS.md

<!-- Copy this to the root of your repo and replace everything in <angle brackets>.
     Delete sections that don't apply. Keep it short and true. -->

## What this project is

<One or two sentences. What it does, who uses it.>

## Commands

```sh
<install command>     # e.g. npm install
<test command>        # e.g. npm test
<lint command>        # e.g. npm run lint
<build command>       # e.g. npm run build
```

Run the tests before saying something is done. If a command fails, show the output instead of summarising it.

## Layout

- `<src/>`: <what's in it>
- `<test/>`: <how tests are organised>
- `<docs/>`: <...>

## Conventions

- <Language level / module system, e.g. "ESM only, Node 20+">
- <Dependency policy, e.g. "No new dependencies without an issue">
- <Error handling style>
- <Naming or formatting rules the linter doesn't enforce>

## Rules

- Do not edit <generated files / lockfile / vendored code>.
- Do not weaken, skip or delete a test to make a change pass. If a test looks wrong, say so.
- Keep diffs small and focused on the request. No unrelated refactors.
- Never commit secrets or `.env` files.
- Public API changes need a `CHANGELOG.md` entry and README update.

## Definition of done

1. Tests added or updated for the behaviour that changed
2. `<test command>` passes
3. Docs updated if users will notice
4. The PR description says what changed and how it was verified
