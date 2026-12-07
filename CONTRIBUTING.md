# Contributing to Real Estate Automation

Thanks for your interest in improving this repository. It is maintained by **Pankaj Singh** (Performance & Growth Marketer since 2018, Founder, Bargali AI) and built from real campaign work — contributions that keep it practical are welcome.

## What this repo contains

A ready-to-use automation system for high-ticket property sales in India: lead flows in `flows/`, import-ready n8n workflow JSONs, AI skills in `skills/`, and guides/research in `docs/`.

## How to contribute

1. **Open an issue first** for anything bigger than a typo — use the Bug report or Feature request template so we agree on the change before you write it.
2. **Fork** the repository and create a branch from `main` (for example `fix/tools-pricing` or `add/new-skill-name`).
3. **Make your change** following the structure already used in the repo:
- Flow changes go in the matching file in `flows/` (WhatsApp flows, call flows, listing verification, image standards) — keep the step order a salesperson actually follows.
- n8n changes must keep the JSON import-ready: valid JSON, no real credentials, placeholders clearly marked.
- Skill changes go in `skills/` following the existing skill file structure.
4. **Check your work** — click every link you add, re-check any price or platform fact you touch, and preview the Markdown.
5. **Open a pull request** against `main` using the PR template. One topic per PR keeps review fast.

## Style notes

- Write for Indian real-estate teams: buyers speak Hindi and English, and WhatsApp is the primary channel — keep Hinglish examples where they help.
- Never publish a listing flow step that skips verification — RERA and document checks stay mandatory.
- Write in simple, direct language. Practical steps over theory.
- Never add credentials, API keys, client data or personal information.
- Prices and platform details go stale — always date-stamp what you check.

## License

By contributing, you agree that your contribution is released under the MIT License of this repository.
