# Feuille de route

Cette roadmap sera détaillée quand le besoin métier sera formalisé.

## Phase 0 — Cadrage

- [ ] Décrire problème métier et proposition de valeur.
- [ ] Décrire acteurs, parcours et cas d'usage.
- [ ] Formaliser règles métier et cas limites.
- [ ] Définir données, sensibilité et conservation.
- [ ] Définir volumes, pics, disponibilité, RPO et RTO.
- [ ] Lister intégrations et contraintes réglementaires.
- [ ] Décider mono-tenant ou multi-tenant avec justification.

**Livrable :** cahier des charges fonctionnel et critères d'acceptation.

## Phase 1 — Décisions techniques

- [ ] Choisir langage, framework et gestionnaire de paquets.
- [ ] Choisir base et stratégie de migration.
- [ ] Valider les ADR.
- [ ] Définir contrat API et erreurs.
- [ ] Définir authentification et autorisation.
- [ ] Définir modules et stratégie de tests.

**Livrable :** dossier d'architecture validé.

## Phase 2 — Fondation exécutable

- [ ] Initialiser l'application et verrouiller les dépendances.
- [ ] Ajouter configuration typée et validation au démarrage.
- [ ] Ajouter endpoint de santé.
- [ ] Ajouter logs structurés et request ID.
- [ ] Configurer la base et la première migration.
- [ ] Configurer lint, types et tests.
- [ ] Ajouter Docker et CI.

**Livrable :** service minimal exécutable et testé.

## Phase 3 — Premier cas d'usage

- [ ] Implémenter un flux métier prioritaire.
- [ ] Ajouter validation, autorisation et persistance.
- [ ] Documenter l'API.
- [ ] Ajouter tests unitaires, intégration et E2E.
- [ ] Instrumenter latence et erreurs.

**Livrable :** fonctionnalité utilisable de bout en bout.

## Phase 4 — Préproduction

- [ ] Revue sécurité.
- [ ] Test de charge représentatif.
- [ ] Test de restauration.
- [ ] Déploiement staging.
- [ ] Smoke tests et rollback documenté.
- [ ] Revue alertes et runbooks.

**Livrable :** release candidate.

## Phase 5 — Production et évolution

- [ ] Définir SLO/SLI avec le propriétaire du produit.
- [ ] Déployer avec procédure de retour arrière.
- [ ] Suivre erreurs, latence, coût et adoption.
- [ ] Prioriser selon les données d'usage.
- [ ] Réévaluer les frontières des modules avant extraction de service.

## Règle de priorité

Le premier objectif est un cas d'usage vertical complet, pas une grande collection de composants techniques non utilisés.
