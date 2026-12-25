# Comment Moderator LLM

![Comment Moderator LLM: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/CommentModerator-LLM-Python/images/banner.jpg)

A Python application that helps a forum moderator, built on a local LLM served by Ollama. Every comment gets categories (insult, obscene, threat, identity hate, spam), a severity from 0 to 3, a decision (allow, review or remove) and a one-sentence reason. In the RAG mode the verdict also cites the paragraph of the forum rules it is based on.

It is the final project of the *Introduction to Large Language Models* course at the University of Rzeszów. The README maps each feature to the course grading thresholds, and the course report (in Polish) is in [`docs/`](https://github.com/dawidolko/CommentModerator-LLM-Python/tree/main/docs). Everything runs locally with no paid API.

There is no hosted demo; the app runs on your machine (web UI on port 7860). Screenshots are in [`docs/screenshots/`](https://github.com/dawidolko/CommentModerator-LLM-Python/tree/main/docs/screenshots).

## Features

- Structured verdicts: a Pydantic `Verdict` schema is also sent as Ollama's `format`; invalid JSON is retried once, then the comment goes to review
- Zero-shot, few-shot and RAG modes
- Memes and screenshots: a vision model writes out the text, which is then moderated
- Batch moderation of a CSV or TXT file into a CSV, `report.txt` and `chart.svg`
- Chat about a file with history and `/report`, `/chart`, `/save`, `/exit`
- RAG over fictional forum rules with BM25, dense embeddings or both (Reciprocal Rank Fusion); a cited paragraph that does not exist sends the comment to review
- Baseline comparison against `unitary/toxic-bert`
- Evaluation on a labelled synthetic set, with results in [`examples/evaluation/`](https://github.com/dawidolko/CommentModerator-LLM-Python/tree/main/examples/evaluation)
- A `moderator` CLI (Typer and Rich) and a Gradio web app with six tabs, a Polish and English interface and a light and dark theme

![Single comment tab: a threat in Polish removed in the RAG mode, with the severity meter, the threat category and the cited paragraph §3.1 of the forum rules](https://raw.githubusercontent.com/dawidolko/CommentModerator-LLM-Python/main/docs/screenshots/01_single_comment.png)

![Batch tab: statistics tiles, the chart of categories and decisions, and the table of 40 moderated comments](https://raw.githubusercontent.com/dawidolko/CommentModerator-LLM-Python/main/docs/screenshots/03_batch.png)

![Chat tab: the model lists the threats in comments.txt with their ids and reasons](https://raw.githubusercontent.com/dawidolko/CommentModerator-LLM-Python/main/docs/screenshots/04_chat.png)

## Tech stack

From [`requirements.txt`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/requirements.txt), [`config.yaml`](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/config.yaml) and [`.tools/docker/`](https://github.com/dawidolko/CommentModerator-LLM-Python/tree/main/.tools/docker):

- Python 3.11+ (`requires-python`), Docker image `python:3.12-slim`
- Ollama (Python client 0.6.3, server image `ollama/ollama:0.32.6`) with `qwen2.5:7b` (text), `gemma3:4b` (vision) and `nomic-embed-text` (embeddings)
- Pydantic 2, PyYAML, python-dotenv
- rank-bm25 and NumPy for retrieval
- Transformers 5.24 and PyTorch 2.15 (CPU) for the toxic-bert baseline
- Typer and Rich (CLI), Gradio 6.32 (web)
- pandas, matplotlib, scikit-learn for reports and metrics
- pytest and Ruff

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

Licence: [MIT](https://github.com/dawidolko/CommentModerator-LLM-Python/blob/main/LICENSE).
