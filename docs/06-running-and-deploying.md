# 6. Running locally and deploying

## What you need

* **Python 3.10 or newer** (the engine uses only the standard library; `pytest` is needed for the tests).
* **Node.js 20 or newer** and npm (for the web app).
* Git.

## 1. Get the code

```bash
git clone https://github.com/samyakbansal5-eng/mrta_mapf.git
cd mrta_mapf
```

The repository is public, so cloning needs no account. To push changes you must be the owner or a collaborator (see [the main README](../README.md#access-for-collaborators)).

## 2. Run the engine from Python (no browser)

```bash
cd python
python3 -m pip install pytest
python3 -m pytest -q                      # 114 tests, a few seconds
```

Run one scenario from a Python shell:

```python
import json
from bench.core import api

scenario = json.load(open("../scenarios/small_factory_events.json"))
request = {
    "scenario": scenario,
    "mode": "integrated",                  # or "mrta_only" / "mapf_only"
    "mrta": {"name": "rmca", "params": {}},
    "mapf": {"name": "pbs", "params": {}},
    "options": {"seed": 1, "time_limit_s": 60},
}
result = json.loads(api.run_json(json.dumps(request)))
print(result["ok"], result["metrics"])
print("\n".join(result["log"]))
```

`api.catalogue_json()` lists every algorithm with its parameters.

## 3. Run the web app

```bash
cd web
npm install
cp .env.example .env.local                # optional: add ANTHROPIC_API_KEY for the Claude converter
npm run dev                               # open http://localhost:3000
```

`npm run dev` and `npm run build` first run `scripts/sync.mjs`, which copies `python/bench`, `scenarios/` and the Pyodide runtime into `web/public/` (those copies are git-ignored). The browser then loads everything from your own site, with no CDN.

Pages: `http://localhost:3000/` (all tabs), `/mrta` (MRTA window), `/mapf` (MAPF window).

## 4. Environment variables

Set these in `web/.env.local` locally, or in Vercel under Project → Settings → Environment Variables. **Never commit a key to the repository.**

| Name | Needed? | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | only for the Claude converter | Server-side key for `/api/convert`. Without it the route answers 501 and the normal importers (`.py`, `.json`, ASCII) still work. |
| `ANTHROPIC_MODEL` | no | Defaults to `claude-haiku-5-5`, the cheapest model. |
| `ANTHROPIC_EFFORT` | no | `low` (default), `medium` or `high`. |
| `APP_ACCESS_CODE` | no | If set, converting an upload requires this code, so strangers cannot spend your API credit. |
| `CONVERT_RATE_LIMIT` | no | Conversions per IP per 10 minutes (default 10, in memory, best effort). |

Getting a key: platform.claude.com → sign in → Billing (add a small amount, e.g. $5) → API keys → Create key. A typical conversion costs well under one US cent with the defaults.

## 5. Deploy on Vercel

The app is deployed on Vercel as project `mrta-mapf` (production URL https://mrta-mapf.vercel.app).

To deploy a fresh copy:

1. Vercel dashboard → Add New → Project → import this GitHub repository.
2. Set **Root Directory to `web`**. The framework (Next.js) is detected automatically.
3. Add the environment variables above (at least `ANTHROPIC_API_KEY` if you want the converter).
4. Deploy. Every push to `main` redeploys production; every pull request gets a preview URL.

After changing an environment variable, use Deployments → ⋯ → **Redeploy**, because variables are read at build/start time.

Notes:

* `/api/convert` has `maxDuration = 60` seconds; check that your Vercel plan allows it.
* Uploads to the converter are limited to about 3 MB (serverless request bodies are limited to about 4.5 MB).
* Preview deployments may be behind Vercel's Deployment Protection (a Vercel login page); production is public.
