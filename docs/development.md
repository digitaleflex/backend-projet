# Conventions de développement

## Structure conceptuelle

La structure exacte dépendra du langage retenu :

```text
.
├── src/
│   ├── modules/
│   │   └── <module>/
│   │       ├── domain/
│   │       ├── application/
│   │       ├── infrastructure/
│   │       └── presentation/
│   ├── shared/
│   └── bootstrap/
├── tests/
├── migrations/
├── docs/
├── scripts/
├── .github/workflows/
├── .env.example
├── Dockerfile
└── README.md
```

Ne pas créer tous les dossiers vides à l'avance : ajouter les modules avec les cas d'usage.

## Conventions

- Noms explicites et cohérents.
- Fonctions focalisées et responsabilités limitées.
- Pas de logique métier dans les contrôleurs ou middlewares.
- Validation des entrées à la frontière du système.
- Aucune confiance accordée aux données envoyées par le client.
- Pas d'abstraction générique sans cas d'usage concret.
- Dépendances injectées et testables.
- Documenter les décisions non évidentes, pas chaque ligne.

## Configuration

- Variables d'environnement ou gestionnaire de secrets.
- Fournir un `.env.example` sans secret.
- Valider la configuration au démarrage.
- Isoler développement, test, staging et production.
- Ne jamais committer tokens, certificats privés, secrets ou dumps.

## Git

Branches suggérées :
- `main` : stable.
- `feat/<sujet>` : fonctionnalité.
- `fix/<sujet>` : correction.
- `docs/<sujet>` : documentation.
- `chore/<sujet>` : maintenance.

Commits : `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `security:`.

Une PR décrit contexte, changement, risques, tests et migrations.

## Revue

Vérifier règles métier, cas limites, permissions par ressource, validation, erreurs, requêtes coûteuses, transactions, répétitions, logs sans données sensibles, tests et documentation.

## Dépendances

Épingler les versions, vérifier maintenance/licences/vulnérabilités, limiter les dépendances superflues et mettre à jour par PR contrôlées.
