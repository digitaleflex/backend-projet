# RELAYFORGE

> **The Intelligent Event Delivery Infrastructure** — plateforme backend de réception, routage, livraison et supervision fiable d'événements et de webhooks.

RelayForge permet à une application productrice d'envoyer un événement une seule fois à une API, puis de le distribuer de manière contrôlée à plusieurs endpoints externes. La plateforme conserve l'historique, applique des politiques de livraison, gère les reprises et permet le rejeu auditable.

**État du dépôt :** fondation documentaire et contrats de conception. L'application, les migrations exécutables et les workers ne sont pas encore implémentés. Les spécifications décrivent la cible à construire, pas des fonctionnalités déjà disponibles.

## Démarrage documentaire

- [Vision produit et périmètre](docs/overview.md)
- [Spécification fonctionnelle](docs/product-spec.md)
- [Architecture technique](docs/architecture.md)
- [Modèle de données](docs/data-model.md)
- [Contrat API initial](api/openapi.yaml)
- [Sécurité et menaces](docs/security-relayforge.md)
- [Backlog d'implémentation](docs/implementation-backlog.md)
- [Roadmap](docs/roadmap.md)
- [Décisions d'architecture](docs/adr/README.md)

## Stack de référence

- **Backend :** Go (version stable à figer au démarrage)
- **API :** HTTP REST, JSON, OpenAPI 3.1
- **Persistance :** PostgreSQL
- **Accès SQL :** pgx + sqlc
- **Migrations :** golang-migrate
- **Asynchronisme MVP :** transactional outbox PostgreSQL + workers Go
- **Cache/coordination :** Redis uniquement si un besoin mesuré le justifie
- **Broker ultérieur :** NATS JetStream, après validation des besoins
- **Observabilité :** OpenTelemetry, Prometheus, Grafana
- **Packaging :** Docker Compose ; CI GitHub Actions

## Principes non négociables

1. Une réponse `202 Accepted` signifie que l'événement est durablement enregistré, pas que les endpoints l'ont déjà reçu.
2. La livraison est **at-least-once** : un endpoint peut recevoir plusieurs tentatives. L'idempotence du consommateur est nécessaire.
3. Aucun « exactly-once delivery » ne sera promis à travers un réseau externe non contrôlé.
4. PostgreSQL reste la source de vérité ; Redis ou un broker ne remplacent pas l'historique durable.
5. Chaque accès aux données est limité au tenant et au projet autorisés.
6. Les URL webhook sont une frontière SSRF : validation réseau et contrôle de sortie obligatoires.
7. On commence par un monolithe modulaire et des processus worker séparés, pas par des microservices.

## Plan de livraison

Construire un parcours vertical complet : authentification machine → ingestion → persistance transactionnelle → livraison signée → retry → historique → rejeu. Ajouter ensuite le dashboard, les schémas avancés et les optimisations mesurées.

Voir [le backlog](docs/implementation-backlog.md) pour les tâches et critères d'acceptation.
