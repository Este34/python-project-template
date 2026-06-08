# Nom du projet

> Décris ton projet en une phrase ici.

## Installation

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
pip install -r requirements-dev.txt   # outils de dev (ruff, pre-commit)
python -m pre_commit install          # active les verifs avant chaque commit
```

## Utilisation

```bash
python main.py
```

## Qualité de code

```bash
ruff check .          # analyse
ruff check . --fix    # corrige
ruff format .         # formate
```

## Workflow

Voir [WORKFLOW.md](WORKFLOW.md) pour le cycle branche → commit → PR.
