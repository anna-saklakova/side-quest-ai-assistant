<div align="center">

# Sidequest ✳

**Turn a vague idea into a small project you can start building.**

**[Try Sidequest →](https://my-sidequest.vercel.app/)** · [Get started](#get-started) · [Run locally](#run-locally)

Working web MVP · English interface · Built for hobby builders

</div>

[![Sidequest: make it your thing. An illustrative card turns a small idea into a first version to build.](docs/preview.svg)](https://my-sidequest.vercel.app/)

An AI companion that helps hobby builders turn a vague idea into a small project they can start building.

## From a rough idea to a first build

| Clarify | Explore | Make |
| :--- | :--- | :--- |
| Answer a few questions and edit your mini-pitch. | Compare existing solutions and choose the features that fit. | Get a focused MVP plan and a prompt for your AI builder. |

## Get started

1. Describe an idea, an everyday annoyance, or an area you would like to explore.
2. Choose **Soft** for 2–4 questions or **Hard** for 8–10. Answer the questions and choose where you want to bring the idea to life.
3. Review and edit your mini-pitch, then confirm it to start research.
4. Explore the comparison and select individual features or ideas you would like to combine. Add a comment if you want to steer the result.
5. Get your MVP plan and copy its build prompt into your preferred AI builder.
6. Build the first version, try its main scenario, and use the suggested next steps to learn from a potential user.

The interface and AI responses are in English. You can enter your idea in any language. Sidequest prepares the brief; you build the resulting project in a separate tool.

## Why Sidequest exists

AI coding tools make it easier to build software, but deciding *what* to build can still be difficult. An idea may feel too vague, too big, or already covered by an existing product. Research can become another reason to postpone starting.

Sidequest helps people move through that uncertainty: clarify an idea, learn from existing solutions, choose the parts that matter to them, and leave with a concrete first version to make.

## Who it is for

Sidequest is for curious people building something of their own: a personal tool, a creative experiment, or a small side project. It is especially useful for people who want to work with an AI coding assistant but need help turning their interests into a focused brief.

The intended outcome is a project that feels worth trying and is small enough to begin in one evening. Commercial demand and business success still need separate evidence.

## What was built

A working web MVP takes users from an initial thought to a practical build brief:

- **Personalized discovery:** a short or detailed questionnaire generated from the user's idea.
- **An editable mini-pitch:** a clear description of the proposed product, audience, and everyday use.
- **Research with sources:** up to four relevant existing solutions, taking the intended location into account.
- **Feature-level comparison:** users can select individual features and suggested adaptations across solutions.
- **One focused MVP:** the selected ideas become a coherent first version scoped to an evening.
- **A ready-to-copy build prompt:** a self-contained brief for Codex, Claude, Lovable, or another AI builder.
- **A way to learn next:** concrete completion criteria, three practical steps to try the result with a potential user, and a roadmap tied to evidence.

### Product choices

The experience uses a guided flow so each decision informs the next. Users confirm the pitch before research and choose the elements they want before an MVP is generated.

Existing products serve as inspiration. Source-backed features and AI-generated opportunities are distinguished, and an unconfirmed feature gap is labeled. The final output keeps the first version small and moves larger ambitions into a separate roadmap.

The product hypothesis is that this combination can help people move from browsing and overthinking to trying a first version. This repository demonstrates the implemented experience; it does not report measured adoption or validation of that hypothesis.

## Hackathon context

Sidequest was created by **[Anna Saklakova](https://www.linkedin.com/in/anna-saklakova/)** for a hackathon with **[AI Builders Club](https://aibuilders.club/)**.

The result is a deployed, interactive MVP covering idea discovery, research, feature selection, and a handoff to an AI builder. The repository contains the application source, automated checks, and deployment instructions.

## Run locally

Requires Node.js 24. No dependencies need to be installed. Local progress is saved to `.sidequest-local/sessions.json` (gitignored) and survives server restarts; the browser keeps a per-tab session ID. Local sessions do not expire automatically. Local testing has no app-imposed request, search, or session-count quotas; OpenAI account limits still apply.

1. Copy `.env.example` to `.env`.
2. Configure your server-side environment variables locally.
3. Start the app:

```sh
npm start
```

Open [localhost:3000](http://localhost:3000). On Windows, `Start.cmd` is also available.

Never commit `.env` or put credentials in frontend code.

## Deploy

The project includes a Vercel configuration. Use the **Other** preset, the repository root, and the build settings from `vercel.json`.

Configure credentials in the hosting provider's environment settings as secrets. See [deployment instructions](DEPLOY.md) for setup details.

## Development

Built with Node.js, plain HTML/CSS/JavaScript, and the OpenAI Responses API with web search. No frontend framework, account system, or database is required.

```sh
npm test       # Automated checks; no live AI requests
npm run build  # Build the static frontend
npm run smoke  # Full live flow; requires a running app and uses API credits
```

## Sources and limitations

Source-backed claims, AI interpretations, and personal preferences are presented separately. Cards link to sources returned by web search; unsupported cards are excluded. If fewer than four solutions can be verified, the app shows partial results.

Source links establish provenance, not a guarantee that every AI interpretation is correct. A missing feature mention is not proof that the feature is absent. Check the original sources when a detail matters.

Sidequest is an MVP for personal projects, not a market validation platform. AI requests require an internet connection and may incur API charges.

---

Created by [Anna Saklakova](https://github.com/anna-saklakova) · [Explore more projects](https://github.com/anna-saklakova#selected-projects).
