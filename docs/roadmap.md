# Roadmap — RELAYFORGE

Roadmap indicative pour un développeur principal. Les semaines sont des repères, pas des engagements de livraison.

| Période | Résultat | Livrables |
|---|---|---|
| Semaines 1–2 | Fondation | Go, configuration, PostgreSQL, migrations, CI, Docker |
| Semaines 3–4 | Tenant et accès | Organisations, memberships, RBAC, projets, API keys |
| Semaines 5–6 | Ingestion durable | Events, idempotence, outbox, OpenAPI |
| Semaines 7–8 | Première livraison | Endpoints, subscriptions, worker, HMAC, attempts |
| Semaines 9–10 | Résilience | Retry, leases, DLQ, replay, circuit breaker |
| Semaines 11–12 | Exploitabilité | OTel, Prometheus, Grafana, alertes, runbooks |
| Semaines 13–14 | Durcissement | tests sécurité, concurrence, charge, restauration |
| Semaines 15–16 | Pré-lancement | documentation, SDK TypeScript initial, staging, release |

## Jalons de validation

### M1 — Événement durable
Un producteur peut envoyer un événement ; le système le persiste avec idempotence et outbox.

### M2 — Livraison vérifiable
Un endpoint abonné reçoit le payload signé ; chaque tentative est historisée.

### M3 — Résilience démontrée
Les erreurs temporaires déclenchent retry, les erreurs permanentes vont en dead-letter, les tâches expirées sont récupérées.

### M4 — Exploitation contrôlée
Les métriques, alertes, sauvegardes et procédures de restauration sont testées.

### M5 — Produit intégrable
OpenAPI et exemples permettent une intégration sans intervention manuelle de l'équipe.

## Critères de sortie MVP

- Aucun défaut critique connu sur l'isolation tenant et SSRF.
- Tests automatisés d'idempotence, outbox, retry, replay et récupération worker.
- Contrat API versionné et validé.
- Test de restauration réussi.
- Mesures de charge reproductibles, avec environnement et payloads décrits.
- Limites et sémantique at-least-once clairement documentées.
