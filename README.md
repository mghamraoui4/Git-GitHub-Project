# Learn Git — Checkpoint Git Workflow

Pratique du cycle Git complet : création de fichiers, staging, commits, suppression versionnée et configuration globale.

Les captures d'écran de chaque étape se trouvent dans le dossier [`screenshots/`](screenshots/).

## Contexte

| | |
|---|---|
| Dépôt | `learn_git` |
| Branche | `master` |
| Commits | 3 |

## Étapes réalisées

### 1 & 2 — Créer le dossier et s'y déplacer
```bash
mkdir learn_git
cd learn_git
```

### 3 — Créer `third.txt`
```bash
touch third.txt
```

### 4 — Initialiser le dépôt
```bash
git init
```

### 5 — Ajouter `third.txt` au staging
```bash
git add third.txt
```

### 6 — Committer
```bash
git commit -m "adding third.txt"
```

### 7 — Afficher l'historique
```bash
git log
```
> Attention au vocabulaire : « check out your commit » signifie ici **consulter** le commit avec `git log`, pas `git checkout`.

### 8 — Créer `fourth.txt`
```bash
touch fourth.txt
```

### 9 — Ajouter `fourth.txt` au staging
```bash
git add fourth.txt
```

### 10 — Committer
```bash
git commit -m "adding fourth.txt"
```

### 11 — Supprimer `third.txt`
```bash
rm third.txt
```
> Suppression avec la commande système (pas `git rm`), car l'étape 12 impose d'enregistrer le changement avec `git add .`.

### 12 — Ajouter la suppression au staging
```bash
git add .
```

### 13 — Committer
```bash
git commit -m "removing third.txt"
```

### 14 — Afficher l'historique
```bash
git log
```

### 15 — Configurer le pager global
```bash
git config --global core.pager cat
```
> `cat` affiche la sortie d'un seul bloc au lieu d'ouvrir le pager `less` (qui bloque le terminal) — pratique pour les captures d'écran.

### 16 — Lister la configuration globale
```bash
git config --global --list
```
> L'étape 17 (`git config --global`) n'est qu'un indice : lancée sans argument, elle affiche l'aide qui mène à l'option `--list`.

## Historique final

```
removing third.txt
adding fourth.txt
adding third.txt
```
