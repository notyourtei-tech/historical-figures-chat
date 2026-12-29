# Historical Figures Chat · 万古灵犀

**English**  ·  [日本語](README.ja.md)  ·  [简体中文](README.zh-CN.md)

Ask Confucius how to start learning a difficult subject, then put the same question to a scientist. Each character draws on a profile of ideas, works and personality traits. The replies are creative role-play, so check original sources before quoting anyone.

**[Open the app](https://historical-figures-chat-pi.vercel.app)**　·　Next.js 16 · TypeScript · Supabase · Jest · Playwright

## What changes between conversations?

- **Character.** [Profiles](src/data/celebrities.ts) supply the ideas and traits used by the [dialogue engine](src/lib/persona-dialogue.ts). The built-in mode uses scripted patterns and needs no external model key.
- **Delivery.** The [chat endpoint](src/app/api/chat/route.ts) streams replies as server-sent events. In online mode the [conversation layer](src/lib/ancient-chat.ts) trims older context before calling OpenRouter.
- **Consent and history.** The chat UI checks permission before sending messages. The browser stores local history. An optional Supabase account enables cross-device conversations, export and deletion.

The interface supports English, Japanese, Simplified Chinese, Vietnamese and Burmese. Try Simplified Chinese for the richest built-in dialogue. The default engine runs on the application server, so messages still travel to that server.

## Run without external services

Use Node.js 20.19+ and npm. Open [localhost:3001](http://localhost:3001), select a character and enable message processing to send a question.

```sh
git clone https://github.com/notyourtei-tech/historical-figures-chat.git
cd historical-figures-chat
npm ci
npm run dev
```

For model-backed replies, copy [.env.example](.env.example) to `.env.local`, set `HISTORICAL_CHAT_MODE=online` and supply `OPENROUTER_API_KEY` on the server. Restart the app. For account sync and optional monitoring, see the [production setup](docs/production-setup.md).

## Check the mobile experience

The [Playwright suite](e2e/critical.spec.ts) tests long messages at 320 px, keyboard focus in the history drawer, consent and recovery after rate limits. It also runs automated accessibility checks.

Jest reads [its TypeScript configuration](jest.config.ts) through `ts-node`. The current dependency list omits it, so the commands below install it locally without saving it to the project.

```sh
npm run lint
npm run typecheck
npm install --no-save --package-lock=false ts-node
npm test -- --runInBand
npm run build
npm run test:e2e:install
npm run test:e2e
```

[Architecture](docs/architecture.md) · [Device tests](docs/real-device-e2e.md) · [Operations](docs/operations.md) · [Analytics](docs/measurement-plan.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

No open-source license is provided. Please obtain permission before reusing code, assets or character profiles unless applicable law permits reuse.
