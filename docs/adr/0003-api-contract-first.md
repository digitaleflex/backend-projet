# ADR 0003 — Décrire le contrat API avec OpenAPI

- Date : 2026-12-08
- Statut : Proposed

## Contexte

Le backend pourra servir des clients web, mobiles ou partenaires. Les endpoints métiers ne sont pas encore connus.

## Décision proposée

Maintenir une spécification OpenAPI versionnée dans le dépôt dès la première API publique. Valider le document automatiquement en CI.

## Conséquences

**Positives :** contrat partageable, documentation navigable, génération de clients et détection des ruptures.

**Négatives :** contrat à garder en cohérence avec le code ; il ne remplace pas les tests d'intégration.
