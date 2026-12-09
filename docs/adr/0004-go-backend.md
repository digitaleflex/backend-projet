# ADR 0004 — Utiliser Go pour le backend

- Date : 2026-12-09
- Statut : Accepted for MVP

## Contexte

RelayForge exécute des appels réseau concurrents, des workers, des timeouts, des retries et des traitements asynchrones. Le projet vise aussi à approfondir les compétences backend et systèmes.

## Décision

Utiliser Go pour l'API, les workers et le scheduler. Utiliser la bibliothèque standard autant que possible, avec un routeur HTTP léger si nécessaire. Accès SQL via pgx + sqlc.

## Conséquences

**Positives :** concurrence native, binaire déployable simplement, performances prévisibles, outillage de test et profiling intégré.

**Négatives :** courbe d'apprentissage sur les interfaces, context, gestion d'erreurs et concurrence ; développement dashboard séparé si interface web nécessaire.

## Garde-fous

- Pas de microservices par défaut.
- Une seule bibliothèque de routage HTTP.
- Concurrence bornée et context cancellation systématique.
- Profiling et benchmarks avant optimisation.
