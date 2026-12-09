# Contrats API et conventions HTTP

Aucun endpoint métier n'est défini pour l'instant. Ce document fixe les conventions à appliquer lorsque les ressources et cas d'usage seront connus.

## Principes

- API HTTP/JSON documentée par OpenAPI.
- Préfixe versionné, par exemple `/api/v1`.
- Ressources nommées au pluriel.
- Méthodes HTTP conformes à leur sémantique.
- Pagination, filtrage et tri documentés.
- Dates au format ISO 8601/RFC 3339 avec fuseau explicite.
- Identifiants stables et non sensibles.

## Méthodes

| Méthode | Usage |
|---|---|
| GET | Lire sans effet de bord |
| POST | Créer ou déclencher une commande |
| PUT | Remplacer une ressource |
| PATCH | Modifier partiellement |
| DELETE | Supprimer ou désactiver selon contrat |

## Format d'erreur

Format recommandé inspiré de Problem Details (RFC 9457) :

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "detail": "One or more fields are invalid.",
  "instance": "/api/v1/example",
  "code": "VALIDATION_ERROR",
  "requestId": "req_..."
}
```

Ne jamais retourner exceptions internes, SQL, chemins locaux, stack traces ou secrets.

## Codes HTTP

| Code | Signification |
|---|---|
| 200 | Succès avec représentation |
| 201 | Ressource créée |
| 202 | Traitement accepté, non terminé |
| 204 | Succès sans contenu |
| 400 | Requête mal formée |
| 401 | Authentification absente ou invalide |
| 403 | Accès refusé |
| 404 | Ressource absente ou volontairement masquée |
| 409 | Conflit avec l'état courant |
| 422 | Données non acceptables |
| 429 | Limite de débit atteinte |
| 500 | Erreur interne générique |
| 503 | Service temporairement indisponible |

## Pagination

Définir une limite maximale côté serveur. Exemple :

```json
{
  "data": [],
  "pagination": {
    "limit": 20,
    "nextCursor": null
  }
}
```

La pagination par curseur est préférable pour les grandes collections évolutives.

## Idempotence

Pour les commandes dont la répétition peut créer un doublon, accepter une clé d'idempotence si le besoin le justifie. Définir portée, durée de conservation, traitement d'un payload différent et réponse rejouée.

## OpenAPI

Maintenir la spécification dans le dépôt, la valider en CI et vérifier les changements incompatibles. Les exemples doivent être fictifs.
