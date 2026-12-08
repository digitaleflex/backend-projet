# ADR 0001 — Commencer par un monolithe modulaire

- Date : 2026-12-08
- Statut : Proposed

## Contexte

Le dépôt ne contient ni application, ni contrainte de charge, ni frontière d'équipe ou besoin de déploiement indépendant documenté.

## Décision proposée

Commencer avec un seul artefact backend, organisé en modules métier avec interfaces explicites.

## Options

1. Monolithe modulaire.
2. Microservices dès le départ.
3. Fonctions/serverless.

## Conséquences

**Positives :** exploitation simple, transactions locales, débogage direct et livraison moins coûteuse.

**Négatives :** discipline de modularité nécessaire ; un module fortement couplé sera difficile à extraire.

## Réévaluation

Réexaminer si l'échelle indépendante, une frontière de sécurité, une équipe autonome ou des objectifs de disponibilité différents le justifient.
