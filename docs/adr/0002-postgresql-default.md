# ADR 0002 — Évaluer PostgreSQL comme base principale

- Date : 2026-12-08
- Statut : Proposed

## Contexte

Le modèle métier n'est pas défini. Les structures, volumes et exigences de cohérence sont inconnus.

## Décision proposée

Prendre PostgreSQL comme candidat par défaut pour un domaine relationnel et transactionnel, sous réserve de validation par les cas d'usage.

## Options

- PostgreSQL : contraintes relationnelles, transactions et fonctions avancées.
- MongoDB : pertinent si le domaine est naturellement orienté documents et si les besoins de cohérence sont compris.
- Autre stockage : à considérer sur exigence précise.

## Conséquences

Le choix définitif exige un modèle de données, une stratégie de migration et des tests de charge représentatifs. Ne pas ajouter plusieurs bases sans besoin démontré.
