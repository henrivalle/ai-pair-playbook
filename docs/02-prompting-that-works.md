# 02 - Prompting that works

Nothing clever here. Most of the gain comes from giving the assistant what a new teammate would need.

## 1. Say what "done" looks like

Weak: *"Add support for the new CNPJ."*

Better: *"`isValidCnpj` must accept alphanumeric CNPJs. Each character is worth `charCode - 48`; weights and modulo 11 stay the same; the last two characters are always digits. `12.ABC.345/01DE-35` must be valid and `12.ABC.345/01DE-36` must not. Don't change the public API."*

The second version contains the algorithm, two examples (one passing, one failing) and a constraint. Examples are the single most useful thing you can add.

## 2. Point at the code, don't describe it

Say which files matter ("see `src/cnpj.js`, tests are in `test/brdocs.test.js`") instead of summarising them from memory. Summaries drift from reality, and the assistant will trust yours.

## 3. State the constraints that aren't obvious

Things the assistant can't guess:
- "No new dependencies."
- "Must run on Node 20."
- "Keep the output format, other tools parse it."
- "Don't touch the lockfile."

## 4. Ask for tests before code

1. "Write failing tests for X. Don't implement it yet."
2. You read them. Fix the wrong ones.
3. "Now make them pass without editing the tests."

Step 3's last sentence matters: otherwise a stuck assistant may quietly weaken the test.

## 5. One behaviour per request

A prompt that says "add flag A, rename B, and fix C" returns a diff that mixes three changes. Review quality drops fast with diff size. Split it, commit between steps.

## 6. Ask for the plan on anything non-trivial

"Before editing, tell me which files you'd change and why." Takes ten seconds and catches the wrong approach before it's 200 lines long.

## 7. When it goes in circles

If the third attempt at the same bug fails, stop prompting. Read the code yourself, add a print or a debugger, find the actual cause, and then tell the assistant what you found. Repeated "still doesn't work" messages tend to produce increasingly creative wrong fixes.

## 8. Ask it to argue against itself

After a design suggestion: "What would make this a bad idea? What did you assume?" Cheap, and it surfaces things like "this assumes the input fits in memory".

## Things that add little

- Long role-play preambles ("You are a world-class senior engineer..."). Concrete requirements and examples do more.
- Pasting a whole repo. A focused excerpt is easier for the assistant to use and for you to check.
- Accepting "all tests pass" without running them yourself.

See also the prompt templates in [`templates/prompts`](../templates/prompts).
