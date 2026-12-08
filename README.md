# Local LLM Stack (Ollama + Open WebUI + Continue)

This project sets up a local Large Language Model (LLM) environment using **Ollama** for the backend and **Open WebUI** for the frontend interface and Configure Continue for code assistance.

## Prerequisites
- **Docker** and **Docker Compose** installed.
- **NVIDIA Drivers** (required for the GPU configuration in `docker-compose.yml`).

## Privacy & Isolation

In this configuration:

- **Ollama** and **Open WebUI** are both attached only to `isolated-network`, which is `internal: true` (no internet gateway). Neither can send anything out, even if it wanted to.
- A small **nginx gateway** is the only container on a host-facing network. It publishes `127.0.0.1:3000` (Open WebUI) and `127.0.0.1:11434` (Ollama API) and only forwards your requests inward (`nginx/default.conf`). It is needed because Docker does not publish ports for containers that are only on an internal network.
- Open WebUI also runs with `OFFLINE_MODE`, `HF_HUB_OFFLINE` and telemetry disabled, so it does not even try to reach the internet.
- Your code leaves your browser or VS Code -> gateway -> Open WebUI / Ollama. From there, it has nowhere to go.

To verify the isolation, both of these should fail (time out):
```bash
docker exec ollama bash -c "timeout 5 bash -c 'exec 3<>/dev/tcp/1.1.1.1/443' && echo REACHABLE || echo blocked"
docker exec open-webui bash -c "timeout 5 bash -c 'exec 3<>/dev/tcp/1.1.1.1/443' && echo REACHABLE || echo blocked"
```

### Architecture Diagram

```mermaid
flowchart TD
    subgraph Host ["Host Machine"]
        Browser["Browser"]
        VSCode["VS Code / Continue"]
    end

    subgraph Docker ["Docker Environment"]
        Gateway["nginx gateway"]
        subgraph Isolated ["isolated-network (internal, no internet)"]
            WebUI["Open WebUI"]
            Ollama["Ollama"]
        end
    end

    Browser -- "http://localhost:3000" --> Gateway
    VSCode -- "http://localhost:11434" --> Gateway
    Gateway --> WebUI
    Gateway --> Ollama
    WebUI --> Ollama
```

## Getting Started

### 1. Start the Services
Pull images and start the containers:
```bash
docker compose up -d
```

### 2. Download a Model
Ollama cannot download models while isolated. To download one: comment out `internal: true` in `docker-compose.yml`, run `docker compose down && docker compose up -d`, pull the model, then uncomment it and run `docker compose down && docker compose up -d` again. (`down` is needed because Docker can't change an existing network's `internal` setting.)
To run a model (e.g., `qwen2.5-coder:3b`, recommended for VRAM < 4GB):
```bash
docker exec -it ollama ollama run qwen2.5-coder:3b
```
VRAM (Est.) 1.3 GB

```bash
docker exec -it ollama ollama run qwen2.5-coder:1.5b
```
No VRAM 

```bash
docker exec -it ollama ollama run qwen2.5-coder:0.5b
```


### 3. Access the Web Interface
Open your browser to:
http://localhost:3000/

### 4. Testing API

```bash
curl http://localhost:11434/api/tags
```
or

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "qwen2.5-coder:1.5b",
  "prompt": "Write a hello world in Python",
  "stream": false
}'
```

## Install Code assitant extention

```bash
code --install-extension Continue.continue
```
Go to Continue extention local config file `%USERPROFILE%\.continue\config.yaml` and add this suggested configuration

```yaml
models:
  - name: "Ollama - Qwen 2.5 Coder 1.5B"
    provider: ollama
    model: "qwen2.5-coder:1.5b" # The this value from curl http://localhost:11434/api/tags
    apiBase: "http://localhost:11434"

  - name: "Ollama - Qwen 2.5 Coder 3Bs"
    provider: ollama
    model: "qwen2.5-coder:3b"
    apiBase: "http://localhost:11434"

tabAutocompleteModel:
  title: "Fast Autocomplete"
  provider: ollama
  model: "qwen2.5-coder:1.5b" # The this value from curl http://localhost:11434/api/tags
  apiBase: "http://localhost:11434"

# Configurações extras para performance em GPUs de entrada
completionOptions:
  temperature: 0.1
  maxTokens: 512 # Reduzir um pouco ajuda a evitar picos de VRAM

allowAnonymousTelemetry: false
```

## Troubleshooting

If you cannot connect to `localhost:3000`:
1. **Try using the IP directly:** http://127.0.0.1:3000
2. **Check if the container is running:**
   ```bash
   docker compose ps
   ```
3. **View application logs:**
   ```bash
   docker compose logs -f open-webui
   ```