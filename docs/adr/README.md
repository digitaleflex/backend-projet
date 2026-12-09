# Architecture Decision Records — RELAYFORGE

Les ADR consignent le contexte, les options, la décision et ses conséquences. Une décision acceptée ne doit pas être réécrite silencieusement : créer un nouvel ADR qui la remplace.

## Statuts
- Proposed : en discussion.
- Accepted : retenue pour le MVP.
- Superseded : remplacée par une décision ultérieure.
- Rejected : évaluée puis écartée.

## Registre

| ADR | Sujet | Statut |
|---|---|---|
| [0001](0001-modular-monolith.md) | Monolithe modulaire et workers séparés | Accepted |
| [0002](0002-postgresql-default.md) | PostgreSQL comme source de vérité | Accepted |
| [0003](0003-api-contract-first.md) | Contrat API OpenAPI versionné | Accepted |
| [0004](0004-go-backend.md) | Go pour API et workers | Accepted |
| [0005](0005-postgres-outbox.md) | Transactional outbox PostgreSQL | Accepted |
| [0006](0006-at-least-once.md) | Sémantique de livraison at-least-once | Accepted |

Les ADR s'appliquent au périmètre MVP ; toute évolution majeure doit être justifiée par des mesures et documentée.
