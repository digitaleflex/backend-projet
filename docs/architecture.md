# Architecture cible

> Proposition initiale à réviser après validation du domaine métier et de la stack.

## Style recommandé

Commencer par un **monolithe modulaire** organisé autour du domaine métier. Chaque module possède une responsabilité et des interfaces explicites. Cela limite le coût opérationnel tout en préservant des frontières qui pourront être extraites si un besoin réel apparaît.

Ne pas introduire microservices, Kafka, Kubernetes ou service mesh par défaut : ces composants augmentent le coût de déploiement, de cohérence, de supervision et de diagnostic.

## Vue logique

```mermaid
flowchart TB
  C[Clients web / mobile / partenaires] --> EDGE[HTTPS / Reverse proxy]
  EDGE --> API[API backend]
  API --> AUTH[Authentification et autorisation]
  API --> APP[Cas d'usage applicatifs]
  APP --> DOMAIN[Domaine : entités et règles]
  APP --> REPO[Ports de persistance]
  REPO --> DB[(Base relationnelle)]
  APP --> OUT[Adaptateurs sortants]
  OUT --> EXT[Services tiers]
  API --> OBS[Logs / métriques / traces]
  APP --> QUEUE[Tâches différées si besoin]
```

## Couches

- **Transport** : routes, contrôleurs, sérialisation, validation d'entrée et codes HTTP. Pas de logique métier.
- **Application** : cas d'usage, orchestration, transactions et appels aux interfaces.
- **Domaine** : règles métier, invariants, objets de valeur et événements de domaine. Indépendant du framework.
- **Infrastructure** : adaptateurs SQL, cache, stockage, email, files et fournisseurs externes.
- **Composition** : configuration et assemblage des dépendances.

## Découpage indicatif

Les modules définitifs doivent refléter le métier. Candidats éventuels, à ne retenir que s'ils sont nécessaires :

- `identity` : comptes, sessions et profils.
- `access` : rôles, permissions et politiques.
- `[domain]` : cœur fonctionnel à définir.
- `notifications` : notifications sortantes.
- `audit` : journalisation des actions sensibles.
- `integrations` : adaptateurs externes.

## Flux d'une requête

1. Le client appelle l'API en HTTPS.
2. Le middleware applique corrélation, limites globales et authentification.
3. La couche transport valide la requête.
4. Le cas d'usage vérifie permissions et règles métier.
5. Le dépôt persiste les changements, transactionnellement si nécessaire.
6. La réponse normalisée retourne un identifiant de requête.
7. Les événements externes sont publiés après validation transactionnelle ; utiliser un outbox si la fiabilité l'exige.

## Choix technologiques à arbitrer

| Besoin | Candidat | Critère |
|---|---|---|
| Langage | TypeScript ou Go | Écosystème, compétences et charge |
| Framework | NestJS/Fastify ou standard Go | Complexité et conventions |
| Base | PostgreSQL | Données relationnelles et transactions |
| Cache | Redis, si besoin mesuré | Latence ou état éphémère |
| Contrat API | OpenAPI | Interopérabilité |
| Conteneurs | Docker | Reproductibilité |
| CI | GitHub Actions | Contrôles à chaque PR |
| Observabilité | OpenTelemetry | Exploitation |

Ne pas installer plusieurs frameworks ou bases « au cas où ». Choisir et consigner la raison dans un ADR.

## Résilience

- Délais d'attente explicites sur les appels réseau.
- Retry uniquement sur erreurs transitoires et opérations sûres, avec backoff et jitter.
- Idempotency key pour les commandes dont la répétition peut créer des doublons.
- Transactions SQL pour les invariants locaux.
- Outbox/inbox pour échanges asynchrones fiables si requis.
- Limites de payload et de concurrence.
- Dégradation contrôlée des dépendances non essentielles.

## Évolution

Extraire un module uniquement si un besoin mesuré le justifie : mise à l'échelle indépendante, frontière de sécurité, cadence de livraison ou disponibilité spécifique. Définir alors propriétaire des données et contrat réseau.
