# RELAYFORGE — Vue d'ensemble

## Problème

Les applications SaaS, e-commerce, fintech et outils métiers doivent notifier des systèmes tiers lorsqu'un événement se produit : paiement confirmé, commande créée, facture émise, compte modifié, livraison mise à jour. Une intégration directe par webhook devient fragile lorsque s'accumulent les endpoints, erreurs réseau, expirations, doublons, secrets, reprises et besoins d'audit.

## Produit

RelayForge est une infrastructure de livraison d'événements. Le producteur envoie un événement à RelayForge. La plateforme l'enregistre durablement, identifie les abonnements correspondants, crée les livraisons, tente les appels HTTP, conserve chaque tentative et applique les politiques de reprise.

## Utilisateurs et acteurs

- **Organisation / tenant :** entité cliente isolée.
- **Développeur intégrateur :** crée projets, clés API, endpoints et schémas.
- **Administrateur d'organisation :** gère membres, rôles et paramètres.
- **Opérateur RelayForge :** surveille la plateforme et intervient selon les procédures d'exploitation.
- **Producteur :** système appelant l'API d'ingestion.
- **Endpoint consommateur :** URL HTTPS externe qui reçoit les événements.

## Valeur apportée

- Réduire le code d'intégration spécifique dans les applications clientes.
- Rendre les échecs de livraison visibles et récupérables.
- Garantir une trace consultable de l'événement et de ses tentatives.
- Signer les requêtes et contrôler la rotation des secrets.
- Permettre le rejeu explicite sans falsifier l'historique original.

## Objectifs de conception

| Dimension | Objectif |
|---|---|
| Durabilité | Ne retourner `202` qu'après commit de l'événement et de son outbox |
| Fiabilité | Retry borné, backoff, jitter, DLQ et rejeu explicite |
| Sécurité | Isolation tenant/projet, HMAC, SSRF protection, audit |
| Observabilité | Event ID, delivery ID, correlation ID, métriques et traces |
| DX | API documentée, exemples, SDK ultérieurs et erreurs cohérentes |
| Exploitabilité | Déploiement reproductible, sauvegardes, runbooks |

## Périmètre MVP

- Organisations, utilisateurs, memberships et rôles simples.
- Projets et environnements logiques (test/live).
- API keys d'ingestion avec stockage sous forme de hash.
- Endpoints HTTPS et secrets de signature.
- Ingestion JSON avec idempotency key.
- Persistance PostgreSQL et transactional outbox.
- Routage simple par type d'événement et abonnement d'endpoint.
- Worker de livraison HTTP avec HMAC.
- Historique des tentatives, retry et dead-letter.
- Rejeu manuel auditable.
- OpenAPI, logs structurés, métriques et tests d'intégration.

## Hors périmètre initial

- Kafka, Kubernetes, multi-région et microservices.
- Livraison exactly-once vers des systèmes externes.
- Routage visuel complexe, règles CEL/JS arbitraires.
- Prédiction IA des pannes.
- Facturation automatisée, plans complexes et marketplace d'intégrations.
- SDK multiples avant stabilisation du contrat.

## Indicateurs à mesurer

- Taux de livraison réussie au premier essai.
- Taux de succès final après retries.
- Latence d'ingestion p50/p95/p99.
- Délai entre acceptation et première tentative.
- Âge du plus ancien événement en attente.
- Taux d'erreurs par endpoint et par classe.
- Volume de rejeux et d'événements en dead-letter.

Aucun SLO de production ne doit être annoncé avant mesures sur une infrastructure définie.
