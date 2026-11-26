# Luna

A **strategy-aware mental health support chatbot**, built as a **student research prototype**.

Before each reply, Luna checks the message for crisis words, asks a small AI classifier which **support strategy** fits (Validation, Reflection, Reassurance or Advice), reads the emotion, intensity and conversation stage, and then builds a detailed prompt for an open-source **Qwen** model. The strategy it used is shown on screen, so the reasoning is visible. Around the chat there are optional check-ins (a one-time setup, a daily mood, the PHQ-9 every two weeks) and a short reflection after each session.

> **Not therapy, diagnosis or an emergency service.** In an emergency call **112** or **Tele-MANAS 14416** (free, 24x7). Use it with **synthetic or role-played** conversations unless you have ethics approval, consent (and guardian consent for under-18s) and a named adult for follow-up. See `docs/SAFETY.md`.

---

## Run Luna locally

Extract the ZIP or clone your Luna repository. Open a terminal in the project
folder. Install Python 3.10+ and [Ollama](https://ollama.com/download), then run
the following in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
ollama pull callistro/qwen3-counselor:latest
uvicorn backend.main:app --reload
```

On macOS or Linux use `source .venv/bin/activate` and `cp .env.example .env`.
Start the Ollama app, or run `ollama serve` in a separate terminal if the
service is not already running.

Open **http://localhost:8000**, enter a demo participant code such as
`P001`, and choose **Skip to chat** or start with the check-ins. Use the
header’s **Night / Day** button to switch skies.

### Model settings

- Luna uses `callistro/qwen3-counselor:latest` through Ollama by default.
  The model download is about 5 GB. Allow extra memory for inference and
  time for the initial model load.
- For a smaller local model, run `ollama pull qwen3:4b`, then set
  `LLM_MODEL=qwen3:4b` in `.env`. Classification uses the reply model
  unless you set `CLASSIFIER_MODEL` to another installed model.
- To preview the interface without a model, set `MOCK_MODE=true` in `.env`.
- For a hosted provider, set `LLM_BASE_URL`, `LLM_API_KEY`, and `LLM_MODEL`
  to the provider's values. Restart Uvicorn after changing `.env`.

### GitHub

Commit the source files with the supplied `.gitignore`. Keep `.env`,
local databases, participant exports, and model weights out of the repository.
GitHub stores the source. Running Luna requires the FastAPI backend and a
reachable model service. See [Deployment](docs/DEPLOYMENT.md) for hosting.

## What's in the folder

```
Luna/
├── README.md            this file
├── flow.md              how the app flows: users, sign-in, journey, chat pipeline, safety
├── handoff.md           start here if you are taking over the project
├── mentoring.md         16-session teaching plan (one hour each)
├── requirements.txt     Python packages
├── .env.example         all settings, copy to .env
├── frontend/            index.html, styles.css, app.js
├── backend/
│   ├── main.py          FastAPI app: serves the page and the API
│   ├── config.py        reads .env
│   ├── safety.py        crisis-word check, fixed crisis reply, PHQ item-9 rule
│   ├── classifier.py    AI call → strategy, emotion, intensity, stage, risk
│   ├── strategy_policy.py  requested vs classified → used strategy
│   ├── prompt_builder.py   builds the messages for the reply model
│   ├── llm.py           one function that talks to any OpenAI-compatible model
│   ├── mock.py          offline replies and keyword classifier
│   ├── checkins.py      PHQ-9 scoring and what's due
│   ├── db.py, db_connect.py  SQLite (local) or Postgres/Supabase (online)
│   ├── ratelimit.py     message and sign-in limits (online)
│   ├── routes/          the API endpoints
│   └── data/            strategy files, crisis words, prompts (.txt), schemas, consent text
├── eval/                30 classifier test messages, 30 safety test messages
├── scripts/             evaluation, export, codes, safety report, delete participant
├── docs/                SETUP, ARCHITECTURE, SAFETY, TROUBLESHOOTING, DEPLOYMENT, mockup
└── student_starter/     the same app with the five "brain" functions left as TODOs
```

## Documentation

| Read this | When |
|---|---|
| `docs/SETUP.md` | Installing everything on a new computer (beginner friendly, Windows first) |
| **`handoff.md`** | **Taking over the project (mentor): start here** |
| `flow.md` | Understanding who does what and what happens behind each click |
| `docs/ARCHITECTURE.md` | Understanding the code, the pipeline and the database |
| `docs/SAFETY.md` | Before any testing with people; what to do if a real disclosure happens |
| `docs/TROUBLESHOOTING.md` | Something doesn't work |
| `docs/DEPLOYMENT.md` | Putting it online (Supabase + Railway/Render) and the pre-launch checklist |
| `mentoring.md` | Teaching a student to build it in 16 one-hour sessions |

## Who can use it

- **On your laptop** (`APP_ENV=local`): any code works. Use this for development, testing and teaching.
- **Online** (`APP_ENV=production`): **invite-only**. The research team creates codes with `python scripts/create_codes.py --count 20` and gives one to each consented participant. There is no public sign-up, on purpose: it is a supervised study, and safety follow-up, guardian consent and withdrawal all depend on knowing who has which code. Details, and what a public version would need: `docs/DEPLOYMENT.md` §2.

## Privacy in one paragraph

Data is stored in a local SQLite file (or your own Supabase project when deployed). Nothing is sent anywhere **except the chat text to the AI provider you configure** (none in mock mode; your own computer with Ollama), and that provider's data policy applies. PHQ-9 answers and dates of birth are never sent to the AI. The database, exports and `.env` are git-ignored. PHQ-9 and date of birth are health and personal data under India's DPDP Act 2023. **Each participant only ever reaches their own data:** the code is typed once, then every request carries an expiring sign-in token from which the server identifies the person (`backend/auth.py`, D-60).

PHQ-9 developed by Drs. Robert L. Spitzer, Janet B. W. Williams, Kurt Kroenke and colleagues.
