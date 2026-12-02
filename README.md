# Sotto · case study

A copilot for the Even Realities G2 smart glasses that shows what to say in under two seconds. Site: [sottolens.com](https://sottolens.com). The source is private.

![sottolens.com](img/sotto-site.png)

**The problem.** In a fast class or meeting you think of the right point five minutes too late, and your notes end up scattered.

**What I built.** A plugin for the glasses, a backend, a web app and a markdown memory. The glasses listen. The backend transcribes and decides what is worth showing. Every night the memory is updated with the people, projects and classes of the day. My personal version runs on my Mac and I use it in every class. Sotto is the version for other G2 owners.

**How it works.** G2 plugin (TypeScript) → backend in Docker on Railway with Postgres → speech-to-text (Deepgram) → language models (OpenRouter, OpenAI) → markdown memory in git.

**Numbers** (source: git and the GitHub API, 1 Dec 2026)

- 868 commits on main, 15 Jul → 30 Nov 2026
- 400 pull requests, 336 merged
- ~166k lines of code (tokei), 376 test files

**Status.** Personal version in daily use since summer 2026. The product site is live; the product has not launched yet.
