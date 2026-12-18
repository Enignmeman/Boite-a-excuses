# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

> **À compléter par l'équipe** (voir l'énoncé du TP).

## Équipe

| Prenom Nom | Rôle |
| --- | --- |
| Mathieu Zoller | Proprio git |
| Girres Alice | Collab git |

## Production

URL : _à compléter_

## Lancer le projet en local

_À compléter : commandes Podman (volume, conteneur, scripts SQL), `.env.local`, `npm install`, `npm run dev`._

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité | Local | Production |
|---|---|---|
| F1 — Lister les excuses | OK | |
| F2 — Ajouter une excuse | OK | |
| F3 — Voter | OK | |
| F5 — Dégainer une excuse | OK | |
| F6 — Filtrer par catégorie | OK | |
| F7 — Point de santé | OK | |

## Réponses aux questions de la partie 1

1. Les excuses sont toujours là car elles sont enregistrées dans le volume podman excuses-data.
2. .env.local n'apparaît pas car il est ignoré dans .gitignore, .env.example est commité à la place.

## Capture : fusion bloquée par la CI

https://github.com/Enignmeman/Boite-a-excuses/pull/5
