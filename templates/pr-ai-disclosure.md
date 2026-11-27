# PR description block: AI assistance

Paste this into the description of a pull request where an AI tool wrote or shaped a meaningful part of the change. Fill it in with specifics, and delete lines that don't apply.

```markdown
## AI assistance

- **Tool:** <e.g. Claude Code, Copilot, ChatGPT/Codex>
- **Used for:** <e.g. first draft of the parser, test cases, README wording>
- **Not used for:** <e.g. design decisions, the public API>
- **How I verified it:** <e.g. ran the full suite, broke the code on purpose to see the new tests fail, compared with the official spec>
- **I have read and understand all of the changes:** yes
```

Why the "not used for" line? It tells the reviewer where a human made the decisions, and where to look hardest.
