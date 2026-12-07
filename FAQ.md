# FAQ

**Do I need an API key?**
No. All models run in Ollama on your machine.

**Moderation is very slow in Docker on my Mac.**
Docker on macOS cannot use the Apple GPU, so Ollama in the container runs on the CPU. Install Ollama natively and run `./start.sh`; it detects the native Ollama on port 11434 and points the app container at it. The README reports one RAG verdict taking 37.8 s with Ollama in Docker and 4.8 s with native Ollama on the same Mac.

**The first start takes a long time.**
The `models` service pulls `qwen2.5:7b`, `gemma3:4b` and `nomic-embed-text` on the first run. The README estimates about 8 GB for the download and about 12 GB of disk in total.

**`moderator` is not found after `pip install -r requirements.txt`.**
The command comes from the package itself. Also run `pip install -e .`.

**The web app is not reachable from another machine.**
`moderator web` listens on `127.0.0.1` by default, and Compose publishes the port on `127.0.0.1` (`APP_BIND`). Change `--host` or `APP_BIND` if you need it on the network.

**Do the tests need Ollama?**
No. `pytest` uses a fake model (`tests/conftest.py`).

**Why is the default retriever `dense` and not hybrid?**
The README explains that English comments share few words with the Polish rules, so BM25 misses many paragraphs and RRF carries those misses into the hybrid ranking. Change `retrieval.method` in `config.yaml` to try the others.

**How reliable are the evaluation numbers?**
The README is explicit: the set is 40 synthetic, deliberately mild comments, one comment is 2.5 percentage points, and the prompt and retriever were tuned on the same set, so the RAG numbers are optimistic. toxic-bert only knows English, so its Polish results are shown for contrast, not as a fair comparison.

**Where do results go?**
To `out/` (`paths.output` in `config.yaml`), which Compose mounts from the repository folder.
