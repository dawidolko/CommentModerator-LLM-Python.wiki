# Architecture

## Folder structure

```text
CommentModerator-LLM-Python/
├── src/moderator/
│   ├── config.py        # config.yaml + environment / .env overrides
│   ├── llm.py           # Ollama client: chat, stream, image, embeddings
│   ├── schema.py        # Verdict schema, also sent as Ollama's format
│   ├── prompts.py       # system, few-shot, RAG, vision and chat prompts
│   ├── classify.py      # zero-shot and few-shot verdicts with one retry
│   ├── rules.py         # forum rules split into paragraphs
│   ├── retrieval.py     # BM25, embeddings, Reciprocal Rank Fusion
│   ├── rag.py           # verdict that cites a paragraph, checked against the rules
│   ├── vision.py        # text read from an image
│   ├── baseline.py      # unitary/toxic-bert
│   ├── batch.py         # file in, table out
│   ├── report.py        # report.txt and chart.svg
│   ├── chat.py          # chat session about a file
│   ├── evaluate.py      # metrics for the comparison
│   ├── service.py       # Moderator class: one entry point for CLI and web
│   ├── cli/             # Typer commands and Rich views
│   └── web/             # Gradio app, one file per tab in web/tabs/
├── data/                # comments.csv / .txt, rules/forum_rules.md, images/
├── examples/            # output of real runs: batch, chat, evaluation, parameters
├── docs/                # setup.md, parameters.md, screenshots, course report and its LaTeX sources
├── scripts/             # sample images, parameter experiment, chat example, screenshots, package.sh
├── tests/               # pytest with a fake model
├── .tools/docker/       # Dockerfile, docker-compose.yml
└── config.yaml          # models, generation options, retrieval, paths
```

## Pipeline

1. **Read** (images only): `gemma3:4b` writes out the text of the image; repeated lines are dropped.
2. **Retrieve** (RAG only): the top paragraphs of the rules (`retrieval.top_k: 3` in `config.yaml`) plus `§2.3`, which is always included so the model has a reason to keep fair criticism.
3. **Classify**: `qwen2.5:7b` answers with JSON matching the `Verdict` schema.
4. **Check**: invalid JSON is retried once, then sent to review; a paragraph that does not exist, or a removal without a paragraph, also becomes review.

```mermaid
flowchart LR
  I[Image] -->|gemma3:4b| T[Comment text]
  C[Comment] --> T
  T --> R[Retrieve rules: BM25 / dense / RRF]
  R --> L[qwen2.5:7b + Verdict schema]
  T --> L
  L --> K{Valid JSON and cited paragraph exists?}
  K -->|yes| V[allow / review / remove + reason + rule]
  K -->|no, after one retry| W[review]
```

The CLI and the web app both call the `Moderator` class in `service.py`, so they share one core.

![Rules tab: the paragraphs found for an advertising comment and the full forum rules](https://raw.githubusercontent.com/dawidolko/CommentModerator-LLM-Python/main/docs/screenshots/05_rules.png)

## Configuration

[`config.yaml`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/config.yaml) sets the models, generation options (for example `temperature: 0.1`, `seed: 42`, `num_ctx: 4096` for verdicts), chat options, retrieval (`method: dense`, `rrf_k: 60`), the baseline threshold and the data paths. Environment variables override the model names and the Ollama address. Each Ollama parameter is explained in [`docs/parameters.md`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/docs/parameters.md).
