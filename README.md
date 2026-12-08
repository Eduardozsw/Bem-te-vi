# 🐦 Bem-te-vi

> Your news intelligence assistant. It reads tech and financial-market RSS feeds, analyzes them with AI and sends you a daily digest on Telegram.

The bem-te-vi (great kiskadee) is a Brazilian bird whose name literally means *"I saw you well"*, and that's what it does: it watches the news for you and tells you what matters.

![Python](https://img.shields.io/badge/python-3.11+-blue)
![License](https://img.shields.io/badge/license-MIT-green)
[![CI](https://github.com/Eduardozsw/Bem-te-vi/actions/workflows/ci.yml/badge.svg)](https://github.com/Eduardozsw/Bem-te-vi/actions/workflows/ci.yml)

## ✨ Features

- 📥 Collects RSS feeds (tech and financial markets), configured in `config.yaml`
- 🧠 AI analysis and relevance scoring
- 🔗 Semantic deduplication (the same story from several sources becomes a single item)
- 📱 Lean daily report on Telegram: only the best items, each linked to its source
- ☁️ Runs for free on GitHub Actions (scheduled)
- 🔌 AI in the **cloud** (OpenAI, Anthropic, OpenRouter…) or **local** (Ollama and similar): your choice
- 🔁 Retries with backoff and timeouts on AI calls; partial failures show up in the report
- 📊 Every run is recorded in SQLite (status, volumes, failed batches, tokens, cost)
- 👤 Optional profile: tags **which of your projects or assets** each story affects

## 🔍 How it works

```
RSS  →  deduplication  →  analysis (AI)  →  Telegram report
```

News processing keeps no state between runs. The only persisted state is the run log
(`runs`), used for monitoring; see [📊 Monitoring](#-monitoring).

## 🚀 Quick start

```bash
git clone https://github.com/Eduardozsw/Bem-te-vi.git
cd Bem-te-vi
pip install -r requirements.txt
cp .env.example .env   # fill in your keys
python main.py
```

## ⚙️ Configuration (`.env`)

| Variable | Required | Description |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | yes | Bot token (from @BotFather) |
| `TELEGRAM_CHAT_ID` | yes | Your Telegram chat id |
| `LLM_MODEL` | no | Model in LiteLLM format (default: `gpt-4o-mini`) |
| `LLM_API_KEY` | for cloud | AI provider key (OpenAI, Anthropic, OpenRouter…) |
| `LLM_API_BASE` | local only | Local provider endpoint (e.g. `http://localhost:11434`) |
| `USER_PROFILE` | no | Profile in YAML (used as a secret on Actions; locally use `profile.yaml`) |
| `LLM_NUM_RETRIES` | no | Extra attempts on transient AI errors (default: `3`) |
| `LLM_TIMEOUT` | no | Timeout per AI call, in seconds (default: `60`) |
| `RUNS_DB` | no | Path to the SQLite run log (default: `data/runs.db`) |
| `REPORT_MIN_RELEVANCE` | no | Minimum score (0–10) for an item to make the report (default: `7`) |
| `REPORT_MAX_HIGHLIGHTS` | no | How many items appear with the full analysis (default: `5`) |

## 📱 The report

The bot writes the report in Portuguese; the report text quoted in this README is translated.

- Items scoring ≥ `REPORT_MIN_RELEVANCE` are sorted by score. The first `REPORT_MAX_HIGHLIGHTS`
  come with the full analysis (summary, why it matters, impacts, actions).
- The other relevant items appear under **➕ Also relevant**, one line each (up to 10).
- Items below the cut are only **counted** in the header, not listed.
- Every title links to the original article.
- On a day with nothing relevant, the report says so in one line instead of filling the message.

## 🧠 Choosing a model

It uses [LiteLLM](https://docs.litellm.ai/), so any provider LiteLLM supports
works (OpenAI, Anthropic, OpenRouter, Gemini, local Ollama…). Just point
`LLM_MODEL` at the right string and put the key in `LLM_API_KEY`.

**Cloud: default `gpt-4o-mini` (OpenAI), good value for money:**
```
LLM_MODEL=gpt-4o-mini
LLM_API_KEY=sk-...
```

**Cloud: Anthropic (alternative):**
```
LLM_MODEL=claude-haiku-4-5-20251001
LLM_API_KEY=sk-ant-...
```

**Local (Ollama): free, no API key:**
```bash
# 1. install Ollama: https://ollama.com
# 2. pull a model
ollama pull qwen2.5:7b
```
```
LLM_MODEL=ollama/qwen2.5:7b
LLM_API_BASE=http://localhost:11434
```

## 👤 Custom profile (optional)

By default the analysis is generic. If you tell the bot about your projects and
investments, it starts tagging **which of them each story affects**
(`🏷️ Affects: …`) and writes "why it matters" and the actions from your point of view.

> ⚠️ **Personalization only happens when a profile is set.** Without `profile.yaml`
> (local) or the `USER_PROFILE` secret (on Actions), the bot runs normally, but
> **without the `🏷️ Affects` tags and without tailored actions**: the analysis stays generic.
> Want a personalized report? The profile is required.

The profile is a **free-form nested dictionary**: each project or asset is a named entry
with whatever fields you want. The entry's name is what shows up in the tag.

```yaml
# profile.yaml
projects:
  MyApp:
    description: "what the project does"
    stack: "relevant technologies, e.g. depends on local LLMs"
    what_i_care_about: "inference cost, good small models"
investments:
  fixed_income:
    positions: "daily-liquidity CDBs, RDB"
    what_i_care_about: "Selic, CDI, IPCA: they drive the yield"
```

A relevant story then arrives like this (translated):

```
🔴 [8/10] New Qwen 3B model beats Llama 8B
🏷️ Affects: MyApp
📌 Source: Hacker News

Why it matters: runs on your current hardware with less VRAM.
Possible actions:
• Try qwen3:3b in MyApp
```

**Local:** copy `profile.example.yaml` to `profile.yaml` and edit it. The file is
ignored by Git, so your data stays on your machine.

**On GitHub Actions:** paste the profile's contents into the `USER_PROFILE` secret.

Without a profile (no file and an empty secret), nothing changes: the analysis stays
generic, identical to the behavior without this feature.

## 💻 Hardware

Pick the model for your machine:

| Hardware | `LLM_MODEL` | `LLM_API_BASE` | Note |
|---|---|---|---|
| Cloud (any machine) | `gpt-4o-mini` *(default)* or `claude-haiku-4-5-20251001` | — | needs `LLM_API_KEY` |
| CPU only | `ollama/qwen2.5:3b` | `http://localhost:11434` | works, slow |
| 6–8 GB GPU | `ollama/qwen2.5:7b` | `http://localhost:11434` | recommended for most |
| 12–16 GB GPU | `ollama/qwen2.5:14b` | `http://localhost:11434` | better quality |
| 24 GB+ GPU | `ollama/qwen2.5:32b` | `http://localhost:11434` | closest to the cloud |

## 💬 Telegram setup

1. Talk to [@BotFather](https://t.me/BotFather), send `/newbot` and follow the steps → you get the `TELEGRAM_BOT_TOKEN`.
2. Send any message to your bot (required so it can reply to you).
3. Find your `TELEGRAM_CHAT_ID` by talking to [@userinfobot](https://t.me/userinfobot).

## 🤖 Running on GitHub Actions

The `.github/workflows/daily.yml` workflow runs daily (10:17 UTC). Set these repository *secrets*:

- `LLM_API_KEY` (your AI provider key: OpenAI, Anthropic…)
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`
- `USER_PROFILE` (optional: the contents of your `profile.yaml` for personalized analysis)

> ⚠️ In public repositories, GitHub **disables scheduled workflows after 60 days without activity**
> in the repository. If the report stops arriving, check the *Actions* tab and re-enable the workflow
> (`gh workflow enable daily.yml`).

The `.github/workflows/ci.yml` workflow runs the tests on every push and pull request (no secrets:
every external call is mocked).

## 📊 Monitoring

**In the report:** partial failures (a feed that's down, a deduplication that failed, an analysis batch
that failed) show up in the message's ⚠️ footer, e.g. `Analysis: 1 of 3 batches failed (10 articles not
analyzed)` (translated). A pipeline crash sends a 🚨 alert on Telegram and exits with code 1.

**Run log:** every run writes one row to the `runs` table of a SQLite database
(hand-written schema in [`sql/schema.sql`](sql/schema.sql)):

| Column | Contents |
|---|---|
| `started_at` / `finished_at` | start and end (UTC, ISO 8601) |
| `status` | `success`, `partial` (there were warnings or failed batches) or `failed` (crash or delivery failed) |
| `articles_collected` / `articles_after_dedup` | volume before and after deduplication |
| `batches_total` / `batches_failed` | batches sent to the AI and how many failed |
| `prompt_tokens` / `completion_tokens` / `cost_usd` | usage and cost estimated by LiteLLM |
| `model`, `warnings` (JSON), `error` | context for diagnosis |

On Actions, `runs.db` is versioned on the **`data`** branch (one commit per run) and is also uploaded
as a run artifact. To see the metrics:

```bash
git fetch origin data && git show origin/data:runs.db > runs.db
sqlite3 runs.db < sql/queries.sql
```

[`sql/queries.sql`](sql/queries.sql) gives the number of runs, success rate, % of failed batches,
deduplication reduction, cost and average duration.

**Known limitations:**
- Retries are handled by LiteLLM (`num_retries`) and only cover transient errors (timeout, connection,
  5xx, rate limit). The tests check that the parameters are passed, not LiteLLM's internal behavior.
- `cost_usd` is an estimate from LiteLLM's price table; it is `NULL` when the model has no known
  price (e.g. local models) and is never written as 0.
- The history starts with the first run of this version; earlier runs weren't recorded.

## 🤝 Contributing

PRs and issues are welcome. Run the tests before opening a PR:
```bash
python -m pytest
```

## 📄 License

MIT.
