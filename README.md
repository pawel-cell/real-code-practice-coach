# Real Code Practice Coach

A simple AI-assisted learning exercise for people who want to become better developers by reading and modifying real working code.

The core idea:

> Developers learn fastest by reading code that already works, understanding how it is structured, and making small changes until they can build confidently.

This repo gives you a reusable prompt, practice flow, and exercise levels you can use with Claude, Hermes, ChatGPT, Cursor, Claude Code, or any coding agent.

## Who this is for

- Beginner to early-intermediate AI builders
- Non-technical founders, freelancers, creators, and side-hustlers
- People who can run apps or paste code into AI, but still get lost inside real repositories
- Anyone who wants practical coding confidence without starting from abstract theory

## The method

Instead of asking AI to "teach me programming", you use real code as the textbook.

Each session follows this loop:

1. Pick a small working app, repo, or code snippet.
2. Ask AI to explain the structure in plain English.
3. Make one visible change.
4. Make one behavior change.
5. Add one tiny feature.
6. Break something on purpose.
7. Debug it with AI.
8. Write down what you learned.

## Quick start

1. Open [`prompts/real-code-practice-coach.md`](prompts/real-code-practice-coach.md).
2. Paste it into your AI coding tool.
3. Paste a GitHub repo link, file, or code snippet.
4. Ask for 3 practice exercises.
5. Do the exercises one by one.

## Files in this repo

- [`prompts/real-code-practice-coach.md`](prompts/real-code-practice-coach.md) — the main copy/paste prompt
- [`exercises/levels.md`](exercises/levels.md) — exercise levels from beginner to practical builder
- [`templates/session-notes.md`](templates/session-notes.md) — a simple reflection template after every practice session
- [`SKILL.md`](SKILL.md) — a skill-style version of the workflow

## Best projects to practice on

Start with small apps where changes are visible quickly:

- Landing pages
- Opt-in forms
- Simple dashboards
- Todo apps
- Small FastAPI or Express APIs
- GitHub repos with clear README files

Avoid huge production repos at the beginning. You want fast feedback, not overwhelm.

## Example session

Paste this into your AI tool:

```text
Use the Real Code Practice Coach method.
Here is the repo I want to study: <paste repo link>.
Explain the app structure, then give me one visible-change exercise, one behavior-change exercise, and one tiny feature exercise.
Do not give me the full solution first. Coach me step by step.
```

## License

MIT
