# Modèle de données — RELAYFORGE

## Conventions

- PostgreSQL, UUID pour les identifiants publics.
- Toutes les ressources métier portent `organization_id` et, si pertinent, `project_id`.
- Dates stockées en `timestamptz`, en UTC.
- JSONB pour les payloads et configurations structurées bornées.
- Les contraintes composites doivent empêcher les références inter-tenant.
- Les secrets en clair ne sont jamais stockés ni renvoyés après création.

## Entités principales

| Table | Rôle |
|---|---|
| organizations | Tenant client |
| users | Comptes dashboard |
| memberships | Appartenance et rôle dans une organisation |
| projects | Projet et environnement logique |
| api_keys | Hash des clés machine, scopes, révocation |
| endpoints | Destinations HTTP et configuration |
| endpoint_secrets | Matériel de signature chiffré / versionné |
| subscriptions | Types d'événements écoutés par endpoint |
| events | Événements acceptés, payload immuable |
| idempotency_records | Clé et empreinte d'ingestion |
| outbox_messages | Intention durable de distribution |
| deliveries | Livraison d'un événement à un endpoint |
| delivery_attempts | Historique immuable des tentatives |
| replay_requests | Actions de rejeu et acteur |
| event_schemas | Schémas et versions |
| audit_logs | Actions sensibles |
| usage_counters | Compteurs d'usage par période |

## Relations

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ MEMBERSHIPS : has
  USERS ||--o{ MEMBERSHIPS : joins
  ORGANIZATIONS ||--o{ PROJECTS : owns
  PROJECTS ||--o{ API_KEYS : issues
  PROJECTS ||--o{ ENDPOINTS : configures
  ENDPOINTS ||--o{ SUBSCRIPTIONS : subscribes
  PROJECTS ||--o{ EVENTS : accepts
  EVENTS ||--o{ DELIVERIES : creates
  ENDPOINTS ||--o{ DELIVERIES : receives
  DELIVERIES ||--o{ DELIVERY_ATTEMPTS : records
  EVENTS ||--o{ REPLAY_REQUESTS : replays
  ORGANIZATIONS ||--o{ AUDIT_LOGS : records
```

## Contraintes indispensables

- `UNIQUE(project_id, environment, idempotency_key)` sur la fenêtre d'idempotence.
- `UNIQUE(event_id, endpoint_id, subscription_id, generation)` pour éviter les doublons de livraison dans une génération donnée.
- `UNIQUE(event_id, endpoint_id, replay_request_id)` lorsque la livraison est issue d'un rejeu.
- Clés étrangères composites incluant `organization_id` / `project_id` pour empêcher les liens inter-tenant.
- Index sur `deliveries(status, next_attempt_at)`, `outbox_messages(processed_at, created_at)`, `events(project_id, accepted_at DESC)`.
- Index partiels pour les tâches dues et les leases expirés.

## Exemple de DDL de référence

Le SQL ci-dessous est un modèle de conception à transformer en migrations versionnées et à valider par tests :

```sql
CREATE TABLE organizations (
  id uuid PRIMARY KEY,
  name text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE projects (
  id uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id),
  name text NOT NULL,
  environment text NOT NULL CHECK (environment IN ('test','live')),
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (organization_id, id)
);

CREATE TABLE endpoints (
  id uuid PRIMARY KEY,
  organization_id uuid NOT NULL,
  project_id uuid NOT NULL,
  url text NOT NULL,
  description text,
  status text NOT NULL CHECK (status IN ('active','suspended','disabled')),
  created_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (organization_id, project_id)
    REFERENCES projects(organization_id, id),
  UNIQUE (organization_id, project_id, id)
);

CREATE TABLE events (
  id uuid PRIMARY KEY,
  organization_id uuid NOT NULL,
  project_id uuid NOT NULL,
  event_type text NOT NULL,
  payload jsonb NOT NULL,
  payload_sha256 bytea NOT NULL,
  correlation_id text,
  accepted_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (organization_id, project_id)
    REFERENCES projects(organization_id, id),
  UNIQUE (organization_id, project_id, id)
);

CREATE TABLE deliveries (
  id uuid PRIMARY KEY,
  organization_id uuid NOT NULL,
  project_id uuid NOT NULL,
  event_id uuid NOT NULL,
  endpoint_id uuid NOT NULL,
  status text NOT NULL CHECK (status IN
    ('pending','processing','succeeded','retrying','dead_letter')),
  attempt_count integer NOT NULL DEFAULT 0 CHECK (attempt_count >= 0),
  next_attempt_at timestamptz,
  lease_owner text,
  lease_expires_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (organization_id, project_id, event_id)
    REFERENCES events(organization_id, project_id, id),
  FOREIGN KEY (organization_id, project_id, endpoint_id)
    REFERENCES endpoints(organization_id, project_id, id)
);

CREATE INDEX deliveries_due_idx
  ON deliveries(next_attempt_at, created_at)
  WHERE status IN ('pending','retrying');
```

## Points à finaliser avant migrations

- Politique de suppression et rétention des payloads.
- Chiffrement et rotation des secrets endpoint.
- Modèle exact d'idempotency_records et gestion d'expiration.
- Tables de subscriptions et outbox avec contraintes d'unicité.
- Stratégie de partitionnement si les volumes le justifient.
- Évaluation PostgreSQL Row-Level Security en défense supplémentaire, sans remplacer les contrôles applicatifs.
