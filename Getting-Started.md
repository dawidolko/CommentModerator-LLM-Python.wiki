# Getting Started

Full step-by-step instructions for every system are in [`docs/setup.md`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/docs/setup.md).

## Prerequisites

- **Docker path**: Docker with Compose v2. The README estimates about 12 GB of disk for the models.
- **Host path**: Python 3.11 or newer and [Ollama](https://ollama.com/download).

## Run with Docker

```bash
git clone https://github.com/dawidolko/CommentModerator-LLM-Python.git
cd CommentModerator-LLM-Python
docker compose -f .tools/docker/docker-compose.yml up --build
```

This starts Ollama, pulls the three models on the first run and serves the app at http://localhost:7860.

Start scripts do the same in the background and wait until the app answers:

```bash
./start.sh        # macOS / Linux
start.bat         # Windows
```

On macOS, if a native Ollama is running on port 11434, `start.sh` pulls any missing models into it and starts only the app container pointed at it:

```bash
OLLAMA_HOST=http://host.docker.internal:11434 \
  docker compose -f .tools/docker/docker-compose.yml up --build --no-deps app
```

CLI inside the container, and stopping:

```bash
docker compose -f .tools/docker/docker-compose.yml exec app moderator check
docker compose -f .tools/docker/docker-compose.yml down
```

## Run on the host

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e .
ollama pull qwen2.5:7b && ollama pull gemma3:4b && ollama pull nomic-embed-text
moderator check
```

## Commands

| Command | What it does |
| --- | --- |
| `moderator check` | Checks the Ollama connection and that the models are pulled |
| `moderator classify "text" [--mode zero-shot\|few-shot\|rag]` | One comment, one verdict |
| `moderator rag "text"` | Verdict with the cited paragraph and the retrieved paragraphs |
| `moderator image data/images/meme_03.png` | Reads the image, then moderates its text |
| `moderator bert "text"` | toxic-bert baseline scores |
| `moderator batch data/comments.csv -o out/moderated.csv` | File in, CSV, `report.txt` and `chart.svg` out |
| `moderator chat data/comments.txt` | Chat about a file |
| `moderator evaluate` | Compares the variants and the retrievers |
| `moderator web` | Gradio app (default `--host 127.0.0.1 --port 7860`) |
| `python scripts/parameter_experiment.py` | The parameter experiment for [`docs/parameters.md`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/docs/parameters.md) |

## Tests and lint

```bash
pytest            # uses a fake model, no Ollama needed
ruff check .
```

Ruff is configured in `pyproject.toml` (line length 120, target Python 3.11).
