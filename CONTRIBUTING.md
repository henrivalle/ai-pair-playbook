# Contributing to ai-pair-playbook

This is a docs repo, so contributions are text. The bar is: **is it true, and is it useful to someone writing code with an assistant tomorrow?**

## What's welcome

- **Real failures** for the [failure log](docs/06-failure-log.md): what happened, how you caught it, what you do now. Only things that actually happened to you.
- Corrections. If something here is wrong, outdated or too confident, say so.
- Templates that you've used on real work (`templates/`).
- Translations. Open an issue first so we agree on the structure (a `pt-BR/` folder is the first one I'd like to see).
- Fixing typos and broken links.

## What's not

- Generic "top 50 prompts" lists.
- Tool advertising.
- Claims with no source or experience behind them.
- Anything encouraging people to hide AI use. See [chapter 04](docs/04-disclosing-ai-use.md).

## How

1. Open an issue for anything bigger than a typo.
2. Keep the tone plain and specific. Examples beat adjectives.
3. Check links locally: `npx github:srmatheusbr221/mdlinks .`. CI runs the same check.
4. Open a PR. If an AI tool helped write your text, say so in the description, same as everywhere else in this repo.
