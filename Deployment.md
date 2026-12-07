# Deployment

The project runs locally only. There is no hosted instance and no CI workflow. Docker Compose is the packaged way to run it.

## Docker Compose

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/.tools/docker/docker-compose.yml) defines three services:

| Service | What it does |
| --- | --- |
| `ollama` | `ollama/ollama:0.32.6`, models kept in a volume, `OLLAMA_KEEP_ALIVE: 30m`, health check with `ollama list` |
| `models` | One-off container that pulls the text, vision and embedding models, then exits |
| `app` | Built from [`.tools/docker/Dockerfile`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/.tools/docker/Dockerfile) (`python:3.12-slim`, CPU-only PyTorch, non-root user), runs `moderator web --host 0.0.0.0 --port 7860`, mounts `out/` for results and a volume for the Hugging Face cache |

The app port is published on `127.0.0.1:7860` by default.

## Environment variables

App settings (`.env.example`, read by `src/moderator/config.py`; they override `config.yaml`):

| Name | Purpose |
| --- | --- |
| `OLLAMA_HOST` | Ollama address (`http://localhost:11434` on the host, `http://ollama:11434` in Compose) |
| `TEXT_MODEL` | Text model for verdicts and chat |
| `VISION_MODEL` | Model that reads images |
| `EMBED_MODEL` | Embedding model for dense retrieval |
| `HF_HUB_DISABLE_XET` | Hugging Face download setting used for the toxic-bert baseline |

Compose-only settings:

| Name | Purpose |
| --- | --- |
| `APP_BIND` | Address the app port is published on (default `127.0.0.1`) |
| `APP_PORT` | Host port for the web app (default `7860`) |
| `OLLAMA_DATA` | Volume or path for the Ollama models (default volume `ollama`) |

No secrets or API keys are needed.

## Course submission

`scripts/package.sh` packs every git-tracked file into the submission zip, and [`docs/report/build.sh`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/docs/report/build.sh) rebuilds the PDF and DOCX report from the LaTeX sources.
