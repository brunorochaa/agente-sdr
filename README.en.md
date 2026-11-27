# SDR Agent (ERP360)

[Português](README.md) · **English**

An AI-powered pre-sales (SDR) agent for ERP360, a fictional ERP. A web chat talks to the visitor, qualifies their interest, registers the lead in Pipefy and books the meeting on Cal.com. It started as a technical challenge for a job application (2025), built on Lovable, and was reorganized in 2026.

**Live demo:** https://brunorochaa-agente-sdr.vercel.app

![Landing page with the chat button](docs/imagens/pagina-en.png)

> **Full documentation:** the [system map](docs/MAPA_DO_SISTEMA.md) (in Portuguese) explains where every piece lives, how the agent works and **what to do when something changes** (copy, prompt, database, AI provider, deploy).

## What it does

- ERP360 landing page with modules, highlights, steps, plans, FAQ and a privacy policy (`/privacidade`), plus a chat in the corner of the screen.
- The agent introduces itself, asks about the company, pain points and timeline, and directly asks whether the visitor wants to talk to the team.
- As soon as it knows the name and email, it saves the lead in the database and creates a Pipefy card (updating the card whenever it learns something new).
- With confirmed interest, it offers free time slots and books the meeting on Cal.com, returning the link.
- It keeps the conversation: visitors who come back continue where they left off.
- Site and chat in **English and Portuguese** (flag switch; the agent answers in the visitor's language, quoting prices in US dollars in English).
- Works with **Gemini, OpenAI (ChatGPT) or Claude**, chosen by an environment variable.

Without the Pipefy and Cal.com keys, the lead stays only in the database, and if booking is not configured the agent tells the visitor it could not schedule (no fake link). On booking, the chat transcript is added as a comment on the Pipefy card.

## Tech stack

- React 18, TypeScript, Vite and Tailwind CSS
- Supabase: Postgres and Edge Functions (Deno)
- Gemini, OpenAI or Claude (function calling / tool use)
- Pipefy (GraphQL) and Cal.com (API v2)

## Getting started

Frontend:

```bash
cp .env.example .env      # your Supabase project details
npm install
npm run dev               # http://localhost:8080
```

Database and Edge Functions (requires the [Supabase CLI](https://supabase.com/docs/guides/cli)):

```bash
supabase link --project-ref <your-project-ref>
supabase db push --remote                     # applies the migrations (CLI 3.x: without --remote it targets the local database)
cp supabase/.env.example supabase/.env        # fill in the keys
supabase secrets set --env-file supabase/.env
supabase functions deploy sdr-chat            # the import map comes from config.toml
```

If `db push` fails while creating the temporary user (`cli_login_postgres`), use the database password: `SUPABASE_DB_PASSWORD=... supabase db push --remote`. Inside agents and scripts, commands that change production need `--yes`.

To run the functions locally: `supabase start` and `supabase functions serve --env-file supabase/.env`.

### Deploy

The frontend is on Vercel, which publishes on every push to `main` (`vercel.json` sends all routes to `index.html`). The `.env` file is not in git, so set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` under **Settings → Environment Variables** in the Vercel project. Without them the page opens, but the chat is unavailable. **Edge Functions are deployed separately**, with `supabase functions deploy sdr-chat --yes`: changes to the prompt or tools only go live after that deploy.

## Tests and quality

```bash
npm test          # Edge Function tests (Deno)
npm run check     # typecheck + lint + frontend build
npm run format    # Prettier for the frontend and deno fmt for the functions
```

GitHub Actions (`.github/workflows/ci.yml`) runs `npm test` and `npm run check` on every push and pull request.

Tests use an in-memory database and mocked APIs, so they run without keys or internet. They cover the full flow (lead, time slots and booking) on all three AI providers, each API's format, Pipefy, Cal.com and the route validations.

## Configuration

Edge Function variables (template in `supabase/.env.example`):

| Variable                                       | Required | Notes                                                           |
| ---------------------------------------------- | -------- | --------------------------------------------------------------- |
| `LLM_PROVIDER`                                 | no       | `gemini` (default), `openai` or `claude`                        |
| chosen provider's key                          | yes      | `GEMINI_API_KEY`, `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`       |
| `GEMINI_MODEL`, `OPENAI_MODEL`, `CLAUDE_MODEL` | no       | defaults: `gemini-2.5-flash`, `gpt-5-mini`, `claude-sonnet-5-5` |
| `PIPEFY_API_TOKEN`, `PIPEFY_PIPE_ID`           | no       | without them, the lead stays only in the database               |
| `CAL_COM_API_KEY`, `CAL_COM_EVENT_TYPE_ID`     | no       | without them, the agent says it could not schedule              |

The default Claude model is Sonnet 5.5: much cheaper than Opus and enough for a short chat with tools. Haiku 5.5 is cheaper still, but it lacks the server-side fallback (below). Use `CLAUDE_MODEL` to change it.

**Usage limits:** the function is public and every message spends AI credits, so there is a cap of 40 messages per session per hour and 60 per minute overall (`sdr-chat/config.ts`). Past that, the function answers 429 with a message in Portuguese.

**Lead safety:** the email identifies the lead, but any visitor can type someone else's email. If the lead came from another conversation, the agent only fills empty fields and never replaces a meeting that is already booked. Booking only accepts one of the time slots offered in the conversation (stored in `chat_sessions.offered_slots`).

With Claude, the server-side fallback is on: if the model wrongly refuses a request, the API repeats the answer on a substitute model.

The Pipefy form field IDs live in `supabase/functions/_shared/pipefy.ts` (`FIELD_IDS`). Create fields with those IDs in the pipe or adjust the constant.

## When you change something

| What changed             | Do this                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| Page text, price or plan | Edit `src/lib/copy.ts` (pt and en) **and** `supabase/functions/sdr-chat/prompt.ts`; deploy the function |
| Agent prompt or tools    | `npm test` → commit/push → `supabase functions deploy sdr-chat --yes`                                   |
| Database tables          | New migration in `supabase/migrations/` → `supabase db push --remote`                                   |
| AI provider or model     | `supabase secrets set LLM_PROVIDER=...` (or `*_MODEL`); no code deploy                                  |
| Any code                 | `npm test` and `npm run check` before committing                                                        |

Step-by-step instructions for each case are in the [system map](docs/MAPA_DO_SISTEMA.md#6-receitas-mudei-x-o-que-faço) (in Portuguese).

## Project structure

```text
src/
├── pages/Index.tsx            # ERP360 landing page
├── pages/Privacidade.tsx      # privacy policy (/privacidade)
├── lib/copy.ts                # page and chat text (pt and en)
├── lib/i18n.tsx               # interface language (PT/EN)
├── components/LangSwitch.tsx  # language buttons (flags)
├── components/ChatWidget.tsx  # web chat
├── components/Logo.tsx        # ERP360 brand mark (same as public/favicon.svg)
└── lib/                       # utilities and the event that opens the chat
docs/MAPA_DO_SISTEMA.md        # full system map and maintenance recipes (Portuguese)
supabase/
├── migrations/                # chat_sessions, chat_messages and leads tables
└── functions/
    ├── sdr-chat/              # chat route, agent loop, tools and prompt
    │   └── llm/               # AI providers (Gemini, OpenAI, Claude)
    ├── _shared/               # Pipefy and Cal.com integrations
    ├── pipefy-integration/    # internal endpoint to test Pipefy
    ├── calcom-integration/    # internal endpoint to test Cal.com
    └── tests/                 # automated tests
```

The browser only talks to the `sdr-chat` function. The tables have RLS with no public policies: only the Edge Functions (service role) read and write.

`sdr-chat` function API:

- `POST { "sessionId": "...", "message": "..." }` → `{ "response": "..." }`
- `POST { "sessionId": "...", "action": "history" }` → `{ "messages": [...] }`

## License

[MIT](LICENSE) © 2026 Bruno Rocha do Amaral.
