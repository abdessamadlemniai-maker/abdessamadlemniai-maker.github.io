# Site académique — Abdessamad LEMNIAI

Site statique construit avec [Hugo](https://gohugo.io), publié automatiquement sur GitHub Pages.

## Mettre le site en ligne

1. Créer un dépôt public sur GitHub (par exemple `abdessamad-lemniai.github.io`).
2. Y déposer tout le contenu de ce dossier (y compris le dossier caché `.github`).
3. Dans le dépôt : **Settings → Pages → Source : GitHub Actions**.
4. Chaque modification poussée sur la branche `main` republie le site en 1 à 2 minutes.

## Ajouter un article au blog

Créer un dossier `content/blog/AAAA-MM-JJ-titre-court/` contenant un fichier `index.md` :

```markdown
---
title: "Titre de l'article"
date: 2026-12-06
rubriques: ["Transition écologique & RSE"]
summary: "Une phrase de présentation."
---

Texte de l'article…
```

Les images placées dans le même dossier s'affichent automatiquement sous l'article.

## Publications masquées

Certaines publications LinkedIn importées portent `draft: true` (hors sujet académique ou sans texte). Pour en publier une, passer la valeur à `false`.

Site en ligne : https://abdessamadlemniai-maker.github.io/
