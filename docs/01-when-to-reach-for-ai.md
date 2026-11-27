# 01 - When to reach for AI (and when not to)

An assistant is good at some jobs and bad at others, and the dividing line is mostly *how easy it is for you to check the answer*.

## Good fits

**Things where the output is cheap to verify.**
- Boilerplate with a known shape: CLI argument parsing, a `package.json`, CI workflow, issue templates.
- Translating a spec into code when the spec is precise. The alphanumeric CNPJ rule in brdocs is a good example: the algorithm is published, and a known example (`12.ABC.345/01DE-35`) confirms the result in one line.
- Writing the *boring* tests: table-driven cases, edge cases you listed.
- Explaining unfamiliar code or an error message. You can cross-check with the docs.
- First drafts of README sections, which you then rewrite in your own voice.

**Things where you're stuck on syntax, not on thinking.** Regexes, `jq` filters, shell one-liners, SQL window functions. Ask, then test the result on three inputs.

## Bad fits

**Anything where being wrong is silent.**
- Security-sensitive code (auth, crypto, input sanitising) unless you can review it against a real reference.
- Concurrency and ordering bugs. The code looks right and fails once a week.
- Money, dates and time zones.

**Decisions.** "Should we use a queue here?" gets a confident answer either way. Use it to list trade-offs, not to pick.

**Anything you don't understand and don't plan to.** The first bug in that code becomes your problem, with nothing to reason from.

## A quick test before you start

Ask yourself:

1. If the result is subtly wrong, **how would I find out?** (A test, a known example, the type checker, a reviewer.)
2. If I can't answer, can I add that check *before* asking?
3. Could I write this myself in a reasonable time? If yes, AI saves typing. If no, it's saving me from learning, and I should at least read the result as if it were a tutorial.

If you have no answer to question 1, slow down. That's where the expensive mistakes come from.
