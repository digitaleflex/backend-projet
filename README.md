# Backend Projet

> Socle documentaire et technique d'un projet backend en cours de cadrage.

## État réel du dépôt

Le dépôt a été initialisé le 8 décembre 2026. À l'inspection, il contient un seul fichier initial : ce README. Aucun code métier, endpoint, modèle de données, framework ou test applicatif n'est encore présent.

Les documents ci-dessous constituent une **proposition d'architecture et de méthode**. Ils ne décrivent pas des fonctionnalités déjà implémentées. Le domaine métier doit être défini avant de figer les entités, règles et API.

## Documentation

- [Vue d'ensemble](docs/overview.md)
- [Architecture cible](docs/architecture.md)
- [Conventions de développement](docs/development.md)
- [Sécurité](docs/security.md)
- [Conventions API](docs/api-guidelines.md)
- [Données et migrations](docs/data.md)
- [Stratégie de tests](docs/testing.md)
- [Déploiement et exploitation](docs/operations.md)
- [Décisions d'architecture (ADR)](docs/adr/README.md)
- [Feuille de route](docs/roadmap.md)
- [Glossaire](docs/glossary.md)

## Principes

1. Partir des besoins métier vérifiables.
2. Préférer un monolithe modulaire aux microservices prématurés.
3. Décrire les contrats API et les règles d'accès.
4. Sécuriser les données dès la première version.
5. Tester les comportements critiques et les migrations.
6. Mesurer avant d'optimiser.

## Démarrage

Les commandes d'installation seront ajoutées après sélection du langage, du framework et du gestionnaire de paquets. Voir [la feuille de route](docs/roadmap.md).

**Statut : documentation de fondation — implémentation applicative non commencée.**
