# Scalper Engine

A retail task dashboard and concurrency simulator: a React and Vite front end, and a FastAPI service in `bot/`.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install dashboard | `npm install` | There is no lock file. Add `--no-package-lock` so you don't create one |
| Run dashboard | `npm run dev` | `http://localhost:3000` |
| Type check | `npm run lint` |  |
| Build | `npm run build` |  |
| Full setup | `setup.bat or bash setup.sh` | Not run. Needs Python 3.10 to 3.12 |
| Dashboard and service | `npm run app` | Not run. The service uses port 8000 |
| Docker | `npm run docker:up` | Not run |

## Where things are

| Path | What it is |
|---|---|
| `src/components/` | Dashboard sections, including the task simulator |
| `src/data/` | Text and sample data |
| `bot/main.py` | The FastAPI service |
| `run_app.py` | Starts both parts in one window |

## Rules

- The README calls this a simulator. Keep what the page claims in line with what the code does.
- The Python packages are pinned for 3.10 to 3.12. Newer versions are not supported.
- There are no automated tests. `python -m py_compile bot/main.py run_app.py` catches syntax errors.
- The version is in `package.json`, and the README links to that release. Change both together, and only for a release.
