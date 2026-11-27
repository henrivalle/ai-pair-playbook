# 06 - Failure log

Things that went wrong, or nearly did, while building the projects in this account. Kept here because they teach more than the successes. Add yours with a PR, as long as it really happened to you.

Format: **what happened → how it was caught → what to do about it.**

---

### The URL with parentheses (mdlinks)

The first version of the link parser cut `https://en.wikipedia.org/wiki/Foo_(bar)` at the first `)`, so the link came out as `.../Foo_(bar`.
**Caught by** a test with a Wikipedia style URL, written on purpose. It failed on the first run. The regex looked reasonable when read.
**Now:** for any parser, write the "annoying real-world input" tests early (parentheses, spaces, unicode, CRLF).

### Working directory drift (scripting)

A `cd` inside one shell command changed the working directory for the commands after it, so the session's "current folder" silently moved into a sub-project.
**Caught by** the environment reporting the new directory.
**Now:** absolute paths in scripts, and move back at the end of any command that changes directory.

---

## Pitfalls I designed against (not failures yet, but common)

These come from how the formats work, not from an incident, and each has a test in the project.

- **Stripping non-digits from a CNPJ.** Since the alphanumeric CNPJ, `replace(/\D/g, '')` silently drops the letters, so new valid CNPJs fail validation. The fix is validating against `charCode - 48` values instead. See [brdocs](https://github.com/srmatheusbr221/brdocs).
- **Repeated characters pass the maths.** `00000000000000` and `111.111.111-11` satisfy the check-digit arithmetic but aren't real documents. "Correct per the algorithm" still accepts them unless you add the rule.

---

Have one of your own? See [CONTRIBUTING.md](../CONTRIBUTING.md).
