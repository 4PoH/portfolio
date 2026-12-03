# Portfolio - Nino Rigal

Mon portfolio : parcours, compétences et articles sur mes projets data / IA.
C'est un site statique en HTML + CSS, sans framework ni étape de build, auto-hébergé sur mon homelab.

## Structure

```
index.html          Page d'accueil (CV en ligne + grille des projets)
projets/            Un article HTML par projet
assets/css/         Feuille de style unique
assets/img/         Photo et illustrations des articles
```

## Ajouter un projet

1. Dupliquer une page de `projets/` et remplacer son contenu.
2. Ajouter une carte `.project-card` dans la section `#projets` de `index.html`.
3. Mettre à jour les liens précédent / suivant (`.article-nav`) des articles voisins.

## Workflow

- `main` correspond exactement à ce qui est en ligne : le serveur fait un `git pull` de `main`.
- Chaque évolution se fait sur une branche dédiée, puis est fusionnée dans `main` via une pull request une fois validée.

## Lancer en local

N'importe quel serveur statique fait l'affaire, par exemple :

```bash
python -m http.server 8000
```

Puis ouvrir http://localhost:8000.

## Déploiement

Le serveur récupère la branche `main` avec un `git pull` et sert le dossier tel quel.
