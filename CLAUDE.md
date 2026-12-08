# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

There is no application code here. The repo is configuration for a local, privacy-focused LLM stack: `docker-compose.yml` and `nginx/default.conf`. `README.md` is the user-facing setup guide. There is no build, lint, or test suite.

- **Ollama** (`ollama/ollama:latest`) is the model server. It publishes no ports itself.
- **Open WebUI** (`ghcr.io/open-webui/open-webui:main`) is the chat frontend. It reaches Ollama at `http://ollama:11434` and publishes no ports itself.
- **gateway** (`nginx:alpine`, container `llm-gateway`) publishes `127.0.0.1:3000` → `open-webui:8080` and `127.0.0.1:11434` → `ollama:11434` (for VS Code's Continue). It sets `Host: localhost` toward Ollama and disables buffering for streaming.
- **Continue** (the VS Code extension) is configured outside the repo in `%USERPROFILE%\.continue\config.yaml`. A suggested config is in the README.

## Network isolation model (the core design)

The privacy guarantee depends entirely on the two Docker networks:

- `isolated-network` is `internal: true`, which gives it no internet gateway. Ollama and Open WebUI are attached **only** to this network, so neither can reach the internet.
- `host-access` is a normal bridge network used **only** by the nginx gateway. Docker does not publish ports for containers that are only on internal networks, which is why the gateway exists.
- Both published ports are bound to `127.0.0.1`, so they are reachable only from the host.

Isolation was verified on 2026-12-06 by opening TCP connections from inside both containers to `1.1.1.1:443`, `huggingface.co:443` etc. (all blocked), while host → gateway → Ollama/Open WebUI worked. The README has the one-line check.

**Model download workflow:** with `internal: true` set, Ollama cannot pull models. To download one, comment out `internal: true`, run `docker compose down && docker compose up -d` (Docker cannot change `internal` on an existing network), pull the model, then uncomment it and run `down`/`up` again. Check the current state of that line before you assume the stack is isolated.

When you edit `docker-compose.yml`, keep these properties: don't attach Ollama or Open WebUI to `host-access` or any non-internal network, don't publish ports on them, keep the gateway a pure forwarder, and don't bind ports to `0.0.0.0`. Open WebUI env vars (`OFFLINE_MODE`, `HF_HUB_OFFLINE`, `ENABLE_WEB_SEARCH`, `SCARF_NO_ANALYTICS`, `DO_NOT_TRACK`, `ANONYMIZED_TELEMETRY`) stop it from trying to reach the internet; they are a second layer, not the guarantee. Most Open WebUI env vars only apply on first start, after which the values stored in its database win.

The Ollama service reserves NVIDIA GPUs (`deploy.resources.reservations.devices`), so it needs the NVIDIA drivers and container toolkit on the host.

## Data and git

Runtime state is bind-mounted into the repo directory: `./ollama_data` holds the models and `./open_webui_data` holds the WebUI database. Both are git-ignored by `*_data`. `.continue/*` is also ignored.

## Common commands

```bash
docker compose up -d                       # start the stack
docker compose ps                          # check container status
docker compose logs -f open-webui          # WebUI logs (or: ollama)
docker exec -it ollama ollama run qwen2.5-coder:1.5b   # pull and run a model
docker exec -it ollama ollama list         # list installed models
curl http://localhost:11434/api/tags       # verify the Ollama API and see model names
```

The README's recommended models are `qwen2.5-coder:3b`, `:1.5b` and `:0.5b`, chosen for GPUs with less than 4 GB of VRAM. Model names in the Continue config must match the names that `/api/tags` returns.
