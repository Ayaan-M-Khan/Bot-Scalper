# Scalper Engine

> **Retail task dashboard and concurrency simulator**  
> Created and maintained by **[Ayaan Khan](https://github.com/Ayaan-M-Khan/Bot-Scalper)**

[Source release v0.1.0](https://github.com/Ayaan-M-Khan/Bot-Scalper/releases/tag/v0.1.0) · [Package metadata](package.json)

---

## Quick start

Run Scalper locally in an **isolated, standalone desktop application format** without manual dependency debugging:

### Local desktop app

#### 1. Clone the repository

```bash
git clone https://github.com/Ayaan-M-Khan/Bot-Scalper.git
cd Bot-Scalper
```

#### 2. Set up the environment

The setup script automatically checks Python 3.10–3.12, creates an isolated `.venv`, installs modern pinned packages, installs Playwright Chromium drivers, and provisions frontend dependencies:

* **macOS / Linux**:
  ```bash
  chmod +x setup.sh
  ./setup.sh
  ```
* **Windows**:
  ```cmd
  setup.bat
  ```

#### 3. Launch the desktop app

```bash
python run_app.py
```
> **What happens?** `run_app.py` automatically detects your `.venv`, concurrently boots the FastAPI backend daemon (port 8000) and Vite React dashboard (port 3000), and presents the interface in a dedicated desktop application window (via `pywebview` or standalone browser application mode). Closing the window gracefully terminates all background processes.

---

### Docker Compose

If you prefer containerized execution with pre-configured Playwright dependencies:

```bash
docker compose up --build
```
Open **http://localhost:3000** in your browser.

---

## Project structure

| Path | Purpose |
| --- | --- |
| [`bot/`](bot/) | FastAPI backend, telemetry, and Python requirements |
| [`src/components/`](src/components/) | Dashboard, task simulator, and architecture lab |
| [`src/data/`](src/data/) | Store monitors, products, and profiles |
| [`src/types.ts`](src/types.ts) | TypeScript contracts |
| [`run_app.py`](run_app.py) | Desktop launcher |
| [`setup.sh`](setup.sh) and [`setup.bat`](setup.bat) | macOS/Linux and Windows setup |
| [`docker-compose.yml`](docker-compose.yml) | Container configuration |

---

## Monitors and telemetry

Scalper includes three monitor views.

1. **Live Retailer Health & Ping Radar:** Real-time sub-second latency meters (<200ms Fast, 200–500ms Normal, >500ms Error) across Pokémon Center, Target, Best Buy, Walmart, Amazon, and Shopify.
2. **Product Watcher Grid:** Track high-demand SKUs, target MSRPs, real-time in-stock badges, and instant restock simulation.
3. **Live Streaming Telemetry Console:** Dark-mode terminal streaming cycle events, TLS handshakes, and restock alerts with log filtering.

---

## Attribution

- **Creator:** [Ayaan Khan](https://github.com/Ayaan-M-Khan)
- **Repository:** [https://github.com/Ayaan-M-Khan/Bot-Scalper](https://github.com/Ayaan-M-Khan/Bot-Scalper)
