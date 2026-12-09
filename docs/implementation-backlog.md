# Backlog d'implémentation — RELAYFORGE

Le backlog est ordonné par dépendances. Une tâche n'est terminée que lorsque ses critères d'acceptation et tests sont satisfaits.

## EPIC 0 — Gouvernance technique
- [ ] Créer la structure Go minimale et verrouiller la version toolchain.
- [ ] Ajouter Makefile/Taskfile, lint, format, tests et vérification des migrations.
- [ ] Ajouter configuration typée, validation au démarrage et gestion des secrets.
- [ ] Ajouter Dockerfile non-root et Compose PostgreSQL.
- [ ] Ajouter CI GitHub Actions.

**Done :** build reproductible, tests exécutés en CI, démarrage local documenté.

## EPIC 1 — Identité et isolation
- [ ] Modéliser organizations, users et memberships.
- [ ] Implémenter sessions/OIDC ou intégration d'identité retenue pour dashboard.
- [ ] Implémenter RBAC Owner/Admin/Developer/Viewer.
- [ ] Implémenter projets et environnements test/live.
- [ ] Ajouter API keys : création unique, hash, scopes, révocation.
- [ ] Ajouter tests d'isolation cross-tenant.

**Done :** aucune route ne peut accéder à une ressource d'un autre tenant ; les clés révoquées échouent immédiatement.

## EPIC 2 — Endpoints et abonnements
- [ ] CRUD endpoint avec validation SSRF initiale.
- [ ] Génération et stockage chiffré du secret HMAC.
- [ ] CRUD subscriptions par event type.
- [ ] Ajouter rotation de secret avec période de chevauchement contrôlée.
- [ ] Ajouter tests DNS, IP privées, IPv6 et redirections.

**Done :** une URL interdite ne peut pas être enregistrée ni contactée par un worker.

## EPIC 3 — Ingestion et durabilité
- [ ] Endpoint POST /v1/events avec API key.
- [ ] Validation JSON, taille maximale et event type.
- [ ] Implémenter Idempotency-Key et empreinte de requête.
- [ ] Persister événement + outbox dans une seule transaction.
- [ ] Renvoyer 202 uniquement après commit.
- [ ] Ajouter tests de concurrence et panne autour du commit.

**Done :** 100 requêtes concurrentes avec la même clé ne créent qu'un événement.

## EPIC 4 — Routage et livraison
- [ ] Traiter l'outbox de manière idempotente.
- [ ] Créer les livraisons selon les subscriptions actives.
- [ ] Implémenter worker avec SKIP LOCKED et leases.
- [ ] Envoyer payload stable avec signature HMAC.
- [ ] Persister les tentatives et réponses expurgées.
- [ ] Implémenter limites de concurrence globales et par endpoint.

**Done :** un événement abonné génère une livraison traçable et un crash worker ne perd pas le travail.

## EPIC 5 — Résilience
- [ ] Classifier les erreurs réseau et HTTP.
- [ ] Implémenter backoff exponentiel avec jitter et max attempts.
- [ ] Implémenter dead-letter.
- [ ] Ajouter circuit breaker par endpoint.
- [ ] Ajouter replay explicite, lien de filiation et audit.
- [ ] Tester doublons, timeout après traitement distant et leases expirés.

**Done :** reprise contrôlée et historique complet ; aucune promesse exactly-once.

## EPIC 6 — Observabilité et exploitation
- [ ] Logs JSON avec request_id, event_id et delivery_id.
- [ ] Instrumentation OpenTelemetry.
- [ ] Métriques Prometheus : ingestion, backlog, delivery, retry, latence.
- [ ] Dashboards Grafana et alertes de base.
- [ ] Health/readiness et graceful shutdown.
- [ ] Sauvegarde PostgreSQL et test de restauration.
- [ ] Runbooks incidents, backlog bloqué et endpoint défaillant.

**Done :** un opérateur peut diagnostiquer un événement sans lire des secrets ou payloads sensibles.

## EPIC 7 — Qualité produit
- [ ] Valider OpenAPI en CI et publier la documentation.
- [ ] Fournir exemples curl et guide de vérification HMAC.
- [ ] Construire SDK TypeScript après stabilisation du contrat.
- [ ] Ajouter tests de charge avec scénario et matériel documentés.
- [ ] Préparer staging, procédure de release et rollback.

**Done :** un développeur externe peut intégrer RelayForge à partir de la documentation.

## Ordre de priorité

P0 : EPIC 0, 1, 2, 3, 4.  
P1 : EPIC 5, 6.  
P2 : EPIC 7 et fonctions avancées.

Ne pas démarrer NATS, Kubernetes, multi-région, IA prédictive ou facturation avant que le flux vertical MVP soit stable et mesuré.
