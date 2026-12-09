# ADR 0003 — Maintenir un contrat API OpenAPI versionné

- Date : 2026-12-09
- Statut : Accepted

## Contexte
RelayForge est une infrastructure d'intégration destinée à des développeurs et systèmes externes. Les changements de contrat peuvent casser des intégrations clientes.

## Décision
Maintenir OpenAPI 3.1 dans `api/openapi.yaml`, valider le document en CI et versionner les routes publiques sous `/v1`.

## Conséquences
Le contrat est la référence de communication et de génération de documentation ; les tests d'intégration restent nécessaires pour vérifier que l'implémentation respecte le contrat.
