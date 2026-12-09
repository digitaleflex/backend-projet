# Stratégie de tests et qualité

## Niveaux

- **Unitaires** : règles métier et fonctions pures.
- **Intégration** : base, transactions, cache et adaptateurs.
- **Contrat** : conformité OpenAPI et compatibilité des consommateurs.
- **End-to-end** : parcours métier critiques sur environnement proche de la production.
- **Sécurité** : authentification, autorisations, limites, injection, IDOR/BOLA et isolation tenant si applicable.

## Principes

- Tester les comportements publics.
- Couvrir parcours nominaux, limites, erreurs et concurrence.
- Utiliser une base de test isolée et réinitialisable.
- Doubler les services externes pour des tests reproductibles.
- Éviter les tests dépendants de l'ordre d'exécution.
- Ne pas utiliser des données personnelles réelles de production.

## Contrôles CI envisagés

1. Formatage et lint.
2. Vérification des types ou compilation.
3. Tests unitaires.
4. Tests d'intégration.
5. Validation OpenAPI.
6. Scan secrets et dépendances.
7. Construction de l'image.
8. E2E sur environnement éphémère si configurés.

Le pipeline concret sera ajouté après sélection de la stack.

## Couverture

Ne pas optimiser un pourcentage isolé. Prioriser règles sensibles, parcours critiques et permissions. Une couverture élevée ne garantit pas la pertinence des assertions.

## Critères d'acceptation d'une fonctionnalité

- Critères métier validés.
- Tests adaptés ajoutés.
- Permissions et cas limites vérifiés.
- Contrat API à jour.
- Migration testée si nécessaire.
- Logs et métriques sans données sensibles.
- Documentation mise à jour.
