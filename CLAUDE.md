# CLAUDE.md

## What this is

ManeuverGPT (Azdam, Doma, Arab, IROS 2025): three LLM agents (query enricher, driver, validator; CrewAI) write the
parameters of a five-phase J-turn, which a client executes in CARLA 0.9.14. Repo at v1.5.0. No neural network is trained.

## Layout

- `src/maneuvergpt/carla/orchestrator.py` - agents -> JSON file -> Redis list. `ai.py` - single-agent version.
- `src/maneuvergpt/carla/drive.py` - CARLA client (manual control + J-turns from Redis). `iterations.py` - near copy of it.
- `src/maneuvergpt/carla/maneuvers.py` - `JTurnManeuver` (phases, trajectory CSV) and the offline mode.
- `src/maneuvergpt/carla/common/config.py` - prompt with the allowed ranges, pydantic schema.
- `src/maneuvergpt/carla/logs/` - 99 recorded J-turns (28/29 July 2025) and three maneuver files.
- `src/maneuvergpt/carla/scripts/analyze_velocity.py` - Fig. 3 of the paper; run from the repository root.

## Docker (replication)

- `Dockerfile` - client image, Python 3.10, CARLA client 0.9.15, package versions of 31 July 2025. CPU only.
- `docker/run_carla_demo.sh` - public image `carlasim/carla:0.9.14` (9.2 GB download) plus the client.
- `docker/demo/`: `run_demo.sh` (all checks, `[demo] RESULT`), `recount_logs.py`, `scripted_llm.py` (scripted answers,
  no LLM), `check_chain.py`, `jturn_sim.py` (J-turns with a simulated-time clock; `--fps`, `--example`, `--random`),
  `with_carla_fix.py` (runs an upstream script after adding the missing `current_angular_velocity`).

```bash
docker build -t maneuvergpt:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void maneuvergpt:demo   # recount + agent chain
bash docker/run_carla_demo.sh results                                          # plus J-turns in CARLA (GPU)
```

The recorded logs give 59.6 % of runs within 10 deg, Table I says 86 % (criterion B, not met); all other checks pass. The exit code covers A, C and D only (`-e STRICT=1`: all). Below 10 frames/s the maneuvers fail: they follow the wall clock.
