# Architecture technique — RELAYFORGE

## Décision structurante

Monolithe modulaire Go avec trois processus exécutables au besoin : API, worker et scheduler. Ils partagent le même code métier et la même base PostgreSQL. Cette séparation de processus permet de dimensionner les charges sans introduire immédiatement des microservices.

## Vue d'ensemble

```mermaid
flowchart LR
  Producer[Applications productrices] -->|HTTPS + API Key| API[Go API]
  Dashboard[Dashboard futur] -->|HTTPS + session/OIDC| API
  API -->|transaction| PG[(PostgreSQL)]
  PG --> OUTBOX[Outbox durable]
  OUTBOX --> WORKER[Go workers]
  WORKER -->|HTTPS + HMAC| Dest[Endpoints clients]
  WORKER --> PG
  SCHED[Scheduler] --> PG
  API --> OTEL[OpenTelemetry]
  WORKER --> OTEL
  OTEL --> OBS[Prometheus / Grafana / Collector]
```

## Modules métier

- `identity` : utilisateurs et identité dashboard.
- `organizations` : tenants, memberships et invitations.
- `authorization` : RBAC et vérification des permissions.
- `projects` : projets et environnements.
- `apikeys` : émission, hash, scopes, révocation et rotation.
- `endpoints` : URL, état, secret, configuration de livraison.
- `subscriptions` : correspondance endpoint ↔ event types.
- `schemas` : JSON Schema et versions (après ingestion de base).
- `events` : validation, idempotence et stockage immuable.
- `outbox` : publication fiable des travaux.
- `deliveries` : planification et état des livraisons.
- `workers` : claims, leases, appels HTTP et finalisation.
- `retry` : politique, backoff, jitter et circuit breaker.
- `replay` : rejeu explicite et liens d'origine.
- `deadletter` : inspection et réactivation manuelle.
- `audit` : actions administratives et sensibles.
- `observability` : logs, métriques et traces.
- `metering` : compteurs d'usage, sans facturation automatisée au MVP.

## Flux d'ingestion

1. Authentifier la clé API et charger son tenant/projet/environnement.
2. Appliquer limites de débit, taille et validation JSON.
3. Calculer une empreinte canonique de la requête.
4. Ouvrir une transaction PostgreSQL.
5. Insérer ou retrouver la clé d'idempotence.
6. Insérer l'événement et l'entrée outbox dans la même transaction.
7. Commit.
8. Répondre `202 Accepted` avec `event_id` et statut `accepted`.

Si l'étape 7 échoue, aucune réponse d'acceptation ne doit être envoyée.

## Flux de distribution

1. Le worker réclame un lot d'entrées outbox avec `FOR UPDATE SKIP LOCKED`.
2. Il crée les livraisons éligibles, puis marque l'outbox traitée dans une transaction.
3. Les workers réclament les livraisons dues via lease et `SKIP LOCKED`.
4. L'appel HTTP est exécuté hors transaction SQL.
5. Le résultat et la tentative sont enregistrés dans une transaction courte.
6. Le système planifie le prochain essai ou marque la livraison réussie / dead-letter.

Ne jamais conserver une transaction SQL ouverte pendant un appel réseau.

## Transactional outbox

L'événement et l'intention de le distribuer sont écrits dans une transaction unique. Le traitement outbox est répétable : une contrainte unique et des opérations idempotentes empêchent la création de livraisons en double.

## Concurrence et leases

- Claim atomique avec `SELECT ... FOR UPDATE SKIP LOCKED`.
- Enregistrer `lease_owner`, `lease_expires_at` et `attempt_started_at`.
- Lease supérieur au timeout HTTP avec marge, renouvelable pour les traitements longs.
- Un worker ne finalise une tâche que s'il possède encore le lease.
- Les tâches expirées redeviennent réclamables.
- Limiter concurrence globale et par endpoint.

## Stockage et rétention

PostgreSQL est la source de vérité pour événements, livraisons, tentatives, outbox et audit. Les payloads doivent avoir une limite de taille et une politique de rétention. Le partitionnement n'est introduit qu'après mesure du volume et des coûts de requêtes.

Redis est optionnel pour cache, rate limiting distribué ou coordination éphémère. Il ne doit pas porter seul l'état d'une livraison.

NATS JetStream pourra remplacer/compléter le mécanisme de distribution lorsque le volume ou l'indépendance des workers le justifiera. L'outbox reste la frontière transactionnelle avec PostgreSQL.

## Stack de référence

| Couche | Choix |
|---|---|
| Langage | Go |
| HTTP | net/http ou chi (choisir un seul routeur) |
| SQL | pgx + sqlc |
| Base | PostgreSQL |
| Migrations | golang-migrate |
| Validation | JSON Schema via bibliothèque Go maintenue |
| Contrat | OpenAPI 3.1 |
| Observabilité | OpenTelemetry + Prometheus |
| Logs | slog JSON |
| Tests | testing, httptest, Testcontainers |
| Packaging | Docker / Compose |
| CI | GitHub Actions |

## Arborescence cible progressive

```text
cmd/
  api/
  worker/
  scheduler/
internal/
  identity/ organizations/ authorization/
  projects/ apikeys/ endpoints/ subscriptions/
  events/ schemas/ outbox/
  deliveries/ retry/ replay/ deadletter/
  audit/ observability/
  platform/ config/ database/ httpserver/
migrations/
api/openapi.yaml
tests/
  integration/ e2e/ security/ load/
deployments/
  docker-compose.yml
docs/
  adr/ architecture/ runbooks/
```

Créer les packages au moment où les cas d'usage les nécessitent ; cette arborescence est une cible, pas une invitation à générer des dossiers vides.
