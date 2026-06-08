# Workflow de développement — antisèche

Bonnes habitudes git/GitHub, valables pour **tous** tes projets.

## 1. Le cycle de base

```
brancher  →  modifier  →  commiter  →  pousser  →  Pull Request  →  fusionner
```

On ne travaille **jamais directement sur `main`** : une branche par sujet.

```bash
git checkout main && git pull
git checkout -b feat/mon-sujet
# ... modifications ...
git add -A
git commit -m "Ajoute mon sujet"
git push -u origin feat/mon-sujet
# puis sur GitHub : ouvrir une Pull Request
```

## 2. Nommer ses branches

| Préfixe | Pour quoi | Exemple |
|---------|-----------|---------|
| `feat/` | nouvelle fonctionnalité | `feat/export-pdf` |
| `fix/`  | correction de bug | `fix/login` |
| `docs/` | documentation | `docs/readme` |
| `refac/`| réorganisation interne | `refac/api` |

## 3. Bon message de commit

- À l'**impératif présent** : « Ajoute… », « Corrige… ».
- Court et précis ; un commit = une idée.

## 4. Filets de sécurité

- **pre-commit** : Ruff + vérifs avant chaque commit local
  (`python -m pre_commit install` une fois).
- **CI GitHub Actions** : revérifie à chaque push. Coche verte = OK.

## 5. Réflexes

```bash
git status
git diff
git log --oneline -10
```
