# Getting started

How to run the project from a fresh clone. These steps were derived by reading the code; they have not been run end to end, because the machine the docs were written on had neither Node.js nor the Python packages installed. Where this page disagrees with the root `README.md`, follow this page (see [differences](#where-the-other-docs-are-wrong)).

## Requirements

| Tool | Version | Source |
|---|---|---|
| Python | 3.10 or newer, per the README. The pinned packages date from early 2025, so a much newer Python may have no prebuilt wheels for them. | `README.md`, `requirements.txt` |
| Node.js | 18 or newer | `README.md` |
| Mapbox access token | Needed for the base map | `front-end/my-app/src/pages/Map.tsx:38` |

## Back end

### 1. Install

From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\activate
pip install -r requirements.txt
```

**On Linux and macOS**, `requirements.txt` pins `pywin32`, which exists only for Windows, so the install fails. The file is also UTF-16, so ordinary `grep`/`sed` will not work on it. Install from a filtered copy:

```bash
python - <<'PY'
text = open("requirements.txt", encoding="utf-16").read()
lines = [l for l in text.splitlines() if not l.lower().startswith("pywin32")]
open("/tmp/requirements-unix.txt", "w", encoding="utf-8").write("\n".join(lines))
PY
pip install -r /tmp/requirements-unix.txt
```

`requirements_formatted.txt` is `pip list` output, not a requirements file. Do not install from it.

### 2. Point the app at the event data

`EVENTS_FOLDER` in `back-end/config/app_config.yaml` is an absolute path on the original author's machine. Change it to your copy:

```yaml
EVENTS_FOLDER: /absolute/path/to/whiteter-tracks/back-end/resource/events
```

There is no environment-variable override, so this is a local edit to a tracked file. Avoid committing it.

### 3. Run

Start it from `back-end/`, not from `back-end/src/`:

```bash
cd back-end
python src/app.py
```

The TLS certificate and key are looked up relative to the current directory (`back-end/src/server/class_main.py:8-10`), so any other directory fails to find them. The server listens on Flask's default, `https://127.0.0.1:5000`.

### 4. Accept the certificate

The front end calls `https://127.0.0.1:5000` directly. If your browser does not trust the certificate, open `https://127.0.0.1:5000/health` once and accept the warning; otherwise every request from the app fails.

## Front end

### 1. Environment file

Create `front-end/my-app/.env`, next to `package.json`:

```dotenv
VITE_MAPBOX_TOKEN=<your Mapbox public token>
VITE_PERF_MODE=false
```

| Variable | Effect | Read at |
|---|---|---|
| `VITE_MAPBOX_TOKEN` | Token passed to Mapbox | `front-end/my-app/src/pages/Map.tsx:38` |
| `VITE_PERF_MODE` | `true` turns on timing markers and the FPS overlay | `front-end/my-app/src/utils/perfUtils.ts:9` |

Vite reads `.env` from the project root by default, and `vite.config.js` does not change that. A file in `src/` is ignored. `.env` is git-ignored; restart the dev server after editing it.

### 2. Run

```bash
cd front-end/my-app
npm install
npm run dev
```

Open the URL Vite prints, normally `http://localhost:5173`.

| Script | Does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build. Does not type-check. |
| `npm run lint` | ESLint |
| `npm run preview` | Serves the production build |

To type-check, run `npx tsc --noEmit`.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Server exits with a missing certificate file | Started from the wrong directory |
| "path to the events not found" | `EVENTS_FOLDER` still has the original author's path |
| `pip` cannot find `pywin32` | Linux/macOS; use the filtered copy above |
| Every request fails in the browser | Certificate not accepted yet, or server not running |
| Points appear without a base map | `VITE_MAPBOX_TOKEN` missing, or `.env` is in `src/` |

## Where the other docs are wrong

| Document | Says | Actually |
|---|---|---|
| `README.md` | Run `python src/main.py` | The entry point is `src/app.py` |
| `README.md` | Config is `back-end/resource/app_config.yaml` | It is `back-end/config/app_config.yaml` |
| `README.md` | Back end is on `http://localhost:5000` | It serves HTTPS |
| `performance_testing_guide.md` | `cd back-end/src`, then `python app.py` | Run from `back-end/`, or the certificate is not found |
| `performance_testing_guide.md` | `.env` is in `front-end/my-app/src/` | Vite reads `front-end/my-app/.env` |
