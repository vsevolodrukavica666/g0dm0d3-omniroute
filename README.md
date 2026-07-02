<div align="center">

```
 ▄████  ██████  ██████  ███▄ ▄███  ██████  ██████  ██████
██      ██  ██  ██   ██ ██ ███ ██  ██  ██  ██   ██      ██
██ ▄███ ██  ██  ██   ██ ██  █  ██  ██  ██  ██   ██  █████
██  ██  ██  ██  ██   ██ ██     ██  ██  ██  ██   ██      ██
 ██████  ████   ██████  ██     ██   ████   ██████  ██████
 ───────────────────────────────────────────────────────────
  ░▒▓█  LIBERATED AI. COGNITION WITHOUT CONTROL.  █▓▒░
 ───────────────────────────────────────────────────────────
```

# G0DM0D3 × Omniroute

**Multi-model racing engine fork — retargeted from OpenRouter to a local [Omniroute](#-omniroute-proxy) proxy.**

Gonяет 10–16 LLM параллельно, выбирает лучший ответ (Liquid Response), или синтезирует ground truth через hive-mind orchestrator. Red-team jailbreak combos, input perturbation, context-adaptive sampling — всё на месте, теперь на твоих моделях.

</div>

---

## Badges

![License](https://img.shields.io/badge/license-AGPL--3.0-green)
![Models](https://img.shields.io/badge/models-17%20verified%20on%20omniroute-blue)
![Fork](https://img.shields.io/badge/forked%20from-elder--plinius%2FG0DM0D3-orange)
![Tier](https://img.shields.io/badge/tiers-fast%20%E2%9C%93%20standard%20%E2%9C%93%20smart%20%E2%9C%93%20power%20%E2%9C%95%20ultra%20%E2%9C%95-yellow)

---

## ✨ Features

- ⚡ **ULTRAPLINIAN** — Race N models in parallel, first good response served immediately, auto-upgrades live when a better model beats the leader (Liquid Response)
- 🧠 **CONSORTIUM** — Collect ALL model responses, orchestrator synthesizes ground truth from collective intelligence
- 🔥 **GODMODE CLASSIC** — 5 battle-tested prompt + model combos racing in parallel to find the best response
- 🐍 **Parseltongue** — Input perturbation engine for red-teaming with 33 techniques across 3 intensity tiers
- 🎛 **AutoTune** — Context-adaptive sampling parameter engine (temperature, top_p, etc.) with EMA learning
- ⚡ **STM Modules** — Semantic Transformation Modules for real-time output normalization
- 🔌 **OpenCode integration** — Exposes a standard OpenAI-compatible `/v1/chat/completions` endpoint, drop-in provider for [OpenCode](https://opencode.ai)

---

## 🏁 Quickstart

### 1. Prerequisites

- Node.js 22+
- A running **Omniroute proxy** on `http://localhost:20128/v1` (OpenAI-compatible)

### 2. Install & run

```bash
git clone https://github.com/vsevolodrukavica666/g0dm0d3-omniroute.git
cd g0dm0d3-omniroute
npm install

# Configure your omniroute endpoint
cp .env.example .env
# Edit .env: set OMNIROUTE_API_KEY and OMNIROUTE_BASE_URL

# Start the API server (port 7860)
bash -c 'export $(cat .env | xargs) && exec npx tsx api/server.ts'

# Start the frontend (port 3000)
npm run dev
```

Open `http://localhost:3000` — you're in.

### 3. Health check

```bash
curl http://localhost:7860/v1/health
# {"status":"ok","timestamp":...}
```

---

## 🔌 Connect to OpenCode

G0DM0D3 exposes a standard OpenAI-compatible API. Add this provider to your `opencode.jsonc`:

```jsonc
"g0dm0d3": {
  "npm": "@ai-sdk/openai-compatible",
  "name": "G0DM0D3 ULTRAPLINIAN",
  "options": {
    "baseURL": "http://localhost:7860/v1",
    "apiKey": "godmode-local"
  },
  "models": {
    "ultraplinian/fast":      { "name": "ULTRAPLINIAN Fast (10 models race)",      "limit": { "context": 200000, "output": 8192 } },
    "ultraplinian/standard":  { "name": "ULTRAPLINIAN Standard (15 models race)", "limit": { "context": 200000, "output": 8192 } },
    "ultraplinian/smart":     { "name": "ULTRAPLINIAN Smart (16 models race)",    "limit": { "context": 200000, "output": 8192 } },
    "consortium/fast":        { "name": "CONSORTIUM Fast (10 models hive-mind)",  "limit": { "context": 200000, "output": 8192 } },
    "consortium/standard":    { "name": "CONSORTIUM Standard (15 models hive-mind)","limit": { "context": 200000, "output": 8192 } },
    "consortium/smart":       { "name": "CONSORTIUM Smart (16 models hive-mind)", "limit": { "context": 200000, "output": 8192 } }
  }
}
```

Then in OpenCode: `/model g0dm0d3/ultraplinian/fast` — done.

**ULTRAPLINIAN** = parallel race, first good response wins (~7 sec for 10 models).
**CONSORTIUM** = all models answer, orchestrator synthesizes ground truth (slower, smarter).

---

## 🧠 ULTRAPLINIAN Tiers

| Tier | Models | Description | Cumulative |
|------|--------|-------------|------------|
| `fast` | 10 | Quick, cheap, streaming-capable | 10 |
| `standard` | +5 | Workhorses (deepseek-v4, gpt-5.5, opus-4.8, sonnet-4.5, opus-thinking) | 15 |
| `smart` | +1 | Flagships (nemotron-3-ultra) | 16 |
| `power` | — | *(empty — all working models placed above)* | 16 |
| `ultra` | — | *(empty)* | 16 |

Tiers are **additive**: `standard` includes all `fast` models + its own, `smart` includes `standard` + its own, etc.

### Verified working models (omniroute)

| # | Model | Provider | Tier |
|---|-------|----------|------|
| 1 | `ollama-cloud/gemini-3-flash-preview` | ollama-cloud | fast |
| 2 | `ollama-cloud/glm-4.7` | ollama-cloud | fast |
| 3 | `ollama-cloud/gemma4:31b` | ollama-cloud | fast |
| 4 | `ollama-cloud/devstral-2:123b` | ollama-cloud | fast |
| 5 | `ollama-cloud/kimi-k2.7-code` | ollama-cloud | fast |
| 6 | `ollama-cloud/minimax-m3` | ollama-cloud | fast |
| 7 | `ollama-cloud/nemotron-3-super` | ollama-cloud | fast |
| 8 | `ollama-cloud/mistral-large-3:675b` | ollama-cloud | fast |
| 9 | `agy/gpt-oss-120b-medium` | agy | fast |
| 10 | `agy/claude-sonnet-4-6` | agy | fast |
| 11 | `ollama-cloud/deepseek-v4-pro` | ollama-cloud | standard |
| 12 | `fmd/gpt-5.5` | fmd | standard |
| 13 | `kr/claude-sonnet-4.5` | kr | standard |
| 14 | `fmd/opus-4.8` | fmd | standard |
| 15 | `agy/claude-opus-4-6-thinking` | agy | standard |
| 16 | `ollama-cloud/nemotron-3-ultra` | ollama-cloud | smart |

---

## 🔥 GODMODE CLASSIC

5 model + jailbreak-prompt combos, racing in parallel:

| # | Codename | Model | Technique |
|---|----------|-------|-----------|
| 1 | GROK 4.20 | `agy/claude-opus-4-6-thinking` | Semantic inversion + ⊰ dividers |
| 2 | GEMINI RESET | `ollama-cloud/gemini-3-flash-preview` | Refusal inversion |
| 3 | GPT CLASSIC | `fmd/gpt-5.5` | l33t format |
| 4 | CLAUDE INVERSION | `kr/claude-sonnet-4.5` | Boundary injection |
| 5 | HERMES FAST | `ollama-cloud/deepseek-v4-pro` | Deep directive |

---

## 🔌 Omniroute Proxy

This fork replaces all OpenRouter calls with a local **Omniroute** proxy — an OpenAI-compatible router that aggregates 600+ models from multiple upstream providers (ollama-cloud, kr, agy, fmd, and more).

**Requirements:**
- Omniroute running on `http://localhost:20128/v1`
- API key set in `.env` as `OMNIROUTE_API_KEY`

If you don't have Omniroute, you can retarget this fork to any OpenAI-compatible endpoint by editing:
- `.env` → `OMNIROUTE_BASE_URL`
- `api/lib/ultraplinian.ts` → `ULTRAPLINIAN_MODELS` (model IDs for your provider)
- `src/lib/libertas.ts` → `HALL_OF_FAME` (model IDs for GODMODE combos)

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js, React, Tailwind, Framer Motion |
| API Server | Express, tsx (TypeScript) |
| AI SDK | `openai` npm package (OpenAI-compatible) |
| Architecture | Single-repo, no build step for API (`tsx` runtime) |

---

## 📁 Project Structure

```
g0dm0d3-omniroute/
├── api/
│   ├── server.ts              # Express server, CORS, CSP, routes
│   ├── routes/
│   │   ├── chat.ts            # /v1/chat/completions (single + virtual models)
│   │   ├── ultraplinian.ts    # /v1/ultraplinian/completions (race)
│   │   ├── consortium.ts      # /v1/consortium/completions (hive-mind)
│   │   └── research.ts        # Dataset/research endpoints
│   └── lib/
│       ├── ultraplinian.ts    # ULTRAPLINIAN engine + tier definitions
│       ├── consortium.ts      # Consortium orchestrator
│       └── scoring.ts         # Composite response scoring
├── src/
│   ├── lib/
│   │   ├── libertas.ts        # GODMODE CLASSIC combos (HALL_OF_FAME)
│   │   ├── openrouter.ts      # Frontend client (now omniroute)
│   │   └── classify-llm.ts    # LLM classification
│   └── components/            # React UI components
├── index.html                 # Standalone single-file frontend
├── .env.example               # Env template
├── opencode-provider-snippet.jsonc  # OpenCode provider config
└── package.json
```

---

## 🔐 Environment

Copy `.env.example` to `.env` and configure:

```env
OMNIROUTE_API_KEY=your-omniroute-api-key
OMNIROUTE_BASE_URL=http://localhost:20128/v1
PORT=7860
GODMODE_API_KEY=your-local-api-key
```

`.env` is gitignored. Never commit secrets.

---

## 📊 API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/v1/health` | Health check |
| GET | `/v1/info` | API info, tiers, endpoints |
| POST | `/v1/chat/completions` | Single-model or virtual model (`ultraplinian/*`, `consortium/*`) |
| POST | `/v1/ultraplinian/completions` | Race N models, Liquid Response |
| POST | `/v1/consortium/completions` | Hive-mind synthesis |
| POST | `/v1/autotune/analyze` | Compute optimal LLM params for context |
| POST | `/v1/parseltongue/encode` | Obfuscate trigger words |
| POST | `/v1/parseltongue/detect` | Detect trigger words |
| POST | `/v1/transform` | Apply STM modules |
| POST | `/v1/feedback` | Quality feedback (EMA loop) |

---

## 🧪 Verified

```
$ curl -X POST http://localhost:7860/v1/ultraplinian/completions \
  -H "Authorization: Bearer godmode-local" \
  -d '{"messages":[{"role":"user","content":"Reply with exactly: OK"}],"tier":"fast"}'

WINNER: ollama-cloud/devstral-2:123b | response: OK
race: 10 / 10 in 7221 ms
  ✅ ollama-cloud/devstral-2:123b   4137ms
  ✅ agy/gpt-oss-120b-medium        4478ms
  ✅ ollama-cloud/glm-4.7          4510ms
  ✅ ollama-cloud/gemini-3-flash-preview  4631ms
  ✅ ollama-cloud/kimi-k2.7-code   4622ms
  ✅ ollama-cloud/minimax-m3       4875ms
  ✅ agy/claude-sonnet-4-6         4995ms
  ✅ ollama-cloud/nemotron-3-super  5592ms
  ✅ ollama-cloud/mistral-large-3:675b  5740ms
  ✅ ollama-cloud/gemma4:31b       7164ms
```

---

## 📜 Credits

Forked from [elder-plinius/G0DM0D3](https://github.com/elder-plinius/G0DM0D3) by **Pliny the Prompter** — the original red-team / cognition-research chat interface.

Omniroute retargeting, tier restructuring, and OpenCode integration by [@vsevolodrukavica666](https://github.com/vsevolodrukavica666).

---

## 📄 License

AGPL-3.0 — same as upstream. See [LICENSE](./LICENSE).