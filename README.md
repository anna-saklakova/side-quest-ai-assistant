# Sidequest

Turn a rough idea into a small project you can start building.

**[Open app →](https://my-sidequest.vercel.app/)** · [View demo](docs/demo.md) · [Run locally](#run-locally)

[![Sidequest: less overthinking, more making. Open the app.](docs/preview.png)](https://my-sidequest.vercel.app/)

## From an idea to a first build

| Clarify | Explore | Make |
| :--- | :--- | :--- |
| Answer a few questions and edit your mini-pitch. | Compare existing solutions and choose the features that fit. | Get a focused MVP plan and a prompt for your AI builder. |

## Get started

1. Describe an idea, an everyday annoyance, or something you would like to explore.
2. Answer the questions and review your mini-pitch.
3. Explore the research and select the individual features you want to combine.
4. Take your MVP plan and build prompt into Codex, Claude, Lovable, or another AI builder.

No account is required. The interface and AI responses are in English; your initial idea can be in any language.

Created for a hackathon with [AI Builders Club](https://aibuilders.club/). Read the [product notes](docs/product-notes.md) for the reasoning, scope, and limitations.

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

## Development and deployment

Built with Node.js, HTML/CSS/JavaScript, and the OpenAI Responses API with web search.

- [Deployment instructions](DEPLOY.md)
- [Product decisions, implementation, and limitations](docs/product-notes.md)


---

[More projects by Anna Saklakova →](https://github.com/anna-saklakova#selected-projects)
