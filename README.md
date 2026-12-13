# MDIS: Membrane Distillation Intelligent Supervision (TRL 6 pilot plant)

Monitoring and supervision software for a **TRL 6 pilot plant** for **Air Gap Membrane Distillation (AGMD)**, driven by turbine waste heat. It reads process data from the plant's **PLC**, runs a **Self-Organizing Map (SOM)** with Mahalanobis distance to detect anomalies in real time, and publishes the data on a web dashboard.

This is the pilot-scale counterpart of [`mdistrl4`](https://github.com/smartsenseia/mdistrl4), which runs the lab-scale (TRL 4) rig.

## What it does

- **PLC data acquisition** (`connection_clp.py`), converting raw values into engineering units with the same ranges the PLC uses.
- **Anomaly detection**: `SOM.py` runs as its own service. It loads the trained model from `ALGORITHMS_AND_DATA/MODEL/`, scores each new sample, and renders the SOM map with its status (`som_frame.png`, `som_status.json`).
- **REST API** (FastAPI) for storing and querying measurements, with token authentication.
- **Web dashboard** (React + TypeScript) with telemetry, alerts and login.
- **Remote access** through a Cloudflare Tunnel (`cloudflared_config.yml`).

## Repository layout

| Path | Content |
|---|---|
| `main.py` | Orchestrator: acquisition loop, SOM service, API, frontend and tunnel |
| `ALGORITHMS_AND_DATA/` | PLC connection, SOM inference, trained model, tests |
| `FASTAPI/` | Backend API (`app/api`, `app/db`, `app/core`) |
| `REACT/frontend/` | Dashboard source code |
| `DOCKER/` | Dockerfile and docker-compose |
| `tmux.sh`, `readme_tmux.txt` | Starting the services in a tmux session |

## Running

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cd REACT/frontend && npm install && npm run build && cd ../..
python main.py
```

Or, on the edge computer:

```bash
chmod +x tmux.sh && ./tmux.sh
tmux attach -t conexao_monstrinho
```

Environment variables: `ASSET_ID` (default `MD01BR01`) and `LOOP_SECONDS` (default `1.0`).

## Related

- [`trl6`](https://github.com/smartsenseia/trl6): data analysis and article for the TRL 6 campaign
- [`mdistrl4`](https://github.com/smartsenseia/mdistrl4): the lab-scale version

## Author

Ramon de Paoli Mendes, PEM/COPPE/UFRJ
