# ADR 0002 — Utiliser PostgreSQL comme source de vérité

- Date : 2026-12-09
- Statut : Accepted

## Contexte
Les événements acceptés, les clés d'idempotence, les livraisons, les tentatives, les tâches outbox et les audits nécessitent cohérence transactionnelle, contraintes et historique durable.

## Décision
Utiliser PostgreSQL comme stockage primaire. Les événements et leurs entrées outbox sont écrits dans une transaction unique. pgx + sqlc et des migrations versionnées constituent l'accès SQL initial.

## Options
- PostgreSQL (retenu) : transactions, contraintes, JSONB et requêtes de réservation concurrente.
- MongoDB : non retenu pour le cœur du MVP, car les invariants relationnels et transactions multi-entités sont centraux.
- Redis : ne constitue pas un stockage durable de référence.

## Conséquences
Le schéma, les index et les politiques de rétention doivent être testés. Le partitionnement n'est ajouté qu'après observation des volumes.
