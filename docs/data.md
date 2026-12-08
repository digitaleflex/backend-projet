# Données, persistance et migrations

## Base

PostgreSQL est un candidat pertinent si le domaine est relationnel et exige transactions, contraintes ou requêtes analytiques. Le choix reste à confirmer selon les cas d'usage.

## Modélisation

- Identifier entités et invariants avec les responsables métier.
- Définir clés primaires et contraintes d'unicité.
- Ajouter contraintes NOT NULL, CHECK et FOREIGN KEY utiles.
- Définir suppression et rétention.
- Indexer à partir des requêtes réelles et plans d'exécution.
- Éviter les données dérivables sans raison.
- Définir fuseaux horaires et unités sans ambiguïté.

## Transactions et concurrence

Les opérations qui doivent réussir ou échouer ensemble partagent une transaction. Définir le niveau d'isolation selon les invariants et tester les courses concurrentes. Une vérification applicative seule ne remplace pas toujours une contrainte SQL.

## Migrations

- Versionner toute modification de schéma.
- Ne pas modifier une migration déjà appliquée en environnement partagé.
- Préférer des migrations compatibles en plusieurs étapes pour les changements risqués.
- Tester migration et stratégie de retour si elle est possible.
- Sauvegarder avant les migrations destructives.
- Documenter les backfills importants.

## Multi-tenant, seulement si nécessaire

Modèles courants :
- Base dédiée par tenant : isolation forte, coût opérationnel supérieur.
- Schéma par tenant : isolation logique, maintenance plus complexe.
- Tables partagées avec `tenant_id` : plus simple à opérer, discipline stricte nécessaire.

Pour des tables partagées, inclure tenant dans contraintes uniques et index pertinents, dériver tenant du contexte authentifié et contrôler chaque accès côté serveur. PostgreSQL Row-Level Security peut ajouter une défense en profondeur, sans remplacer les tests d'isolation.

Aucun modèle multi-tenant n'est présumé dans ce dépôt.
