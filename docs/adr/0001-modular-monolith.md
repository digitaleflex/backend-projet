# ADR 0001 — Commencer par un monolithe modulaire

- Date : 2026-12-09
- Statut : Accepted

## Contexte
RelayForge doit livrer événements et webhooks de manière fiable. Le projet démarre avec une équipe et une capacité d'exploitation limitées ; aucun besoin ne justifie plusieurs services indépendants au MVP.

## Décision
Construire un monolithe modulaire Go avec des processus API, worker et scheduler séparés si nécessaire. Ils partagent les modules métier et PostgreSQL.

## Options
1. Monolithe modulaire + workers (retenu).
2. Microservices dès le départ.
3. Serverless distribué.

## Conséquences
**Positives :** transactions simples, déploiement maîtrisé, débogage direct, frontières de modules explicites.

**Négatives :** discipline de dépendances nécessaire ; les workers doivent gérer leases, concurrence et arrêt gracieux.

## Réévaluation
Extraire un service seulement si des mesures démontrent un besoin d'échelle indépendante, de frontière de sécurité ou de disponibilité distincte.
