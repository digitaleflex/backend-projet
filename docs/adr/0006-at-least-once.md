# ADR 0006 — Assumer une livraison at-least-once

- Date : 2026-12-09
- Statut : Accepted

## Contexte

Un système distant peut traiter une requête puis perdre la connexion avant que RelayForge reçoive la réponse. RelayForge ne peut pas savoir avec certitude si l'effet distant a eu lieu.

## Décision

Adopter une sémantique at-least-once avec identifiants stables, historique des tentatives et déduplication recommandée côté consommateur. Ne pas promettre exactly-once à travers HTTP.

## Conséquences

- Un destinataire peut recevoir plusieurs fois le même événement.
- Les exemples et SDK doivent montrer comment dédupliquer.
- Les retries doivent être bornés et observables.
- Le rejeu doit être explicite, autorisé et audité.
