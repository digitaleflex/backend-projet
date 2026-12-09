# Spécification fonctionnelle — RELAYFORGE

## 1. Parcours principal

1. Un administrateur crée une organisation et un projet.
2. Il génère une clé API liée au projet et à un environnement.
3. Il configure un ou plusieurs endpoints HTTPS.
4. Il associe chaque endpoint à des types d'événements (subscriptions).
5. Le système producteur envoie un événement avec une clé API et une clé d'idempotence.
6. RelayForge valide la requête, écrit l'événement et un message outbox dans une transaction.
7. Le worker transforme l'outbox en livraisons planifiées.
8. Le worker appelle chaque endpoint avec un payload stable, un identifiant de livraison et une signature HMAC.
9. La réponse HTTP est classée, historisée et suivie d'un succès, d'une nouvelle tentative ou d'une mise en dead-letter.
10. Un utilisateur autorisé consulte l'événement et peut déclencher un rejeu auditable.

## 2. Règles fonctionnelles

### Événements
- Chaque événement reçoit un identifiant unique généré par RelayForge.
- Le producteur fournit un type d'événement et un objet JSON.
- Le payload original est immuable après acceptation.
- Les métadonnées comprennent tenant, projet, environnement, date d'acceptation, correlation ID et version de schéma éventuelle.
- Taille maximale initiale proposée : 256 KiB, configurable côté serveur.

### Idempotence d'ingestion
- `Idempotency-Key` est obligatoire pour le MVP.
- La clé est unique dans le scope projet + environnement.
- Même clé et même empreinte de requête : retourner le résultat initial.
- Même clé et empreinte différente : répondre `409 Conflict`.
- Les clés expirées ne doivent pas provoquer une nouvelle ingestion silencieuse pendant la fenêtre de rétention documentée.

### Endpoints et abonnements
- URL HTTPS obligatoire en production.
- Un endpoint possède un statut actif/suspendu et un secret de signature.
- Un abonnement associe un endpoint à un ou plusieurs event types.
- Une livraison est créée pour chaque couple événement/abonnement éligible.
- Modifier un abonnement n'altère pas rétroactivement les livraisons déjà créées.

### Livraison
- Timeout réseau configurable, valeur initiale proposée : 10 secondes.
- Réponse HTTP 2xx : succès.
- 3xx : échec par défaut ; ne pas suivre les redirections dans le MVP.
- 408, 425, 429 et 5xx : erreurs potentiellement transitoires.
- Autres 4xx : erreurs permanentes par défaut, avec classification configurable ultérieurement.
- Les erreurs DNS, connexion et timeout sont transitoires.
- Chaque tentative conserve code HTTP éventuel, durée, catégorie d'erreur et horodatage. Ne jamais enregistrer les secrets ou headers sensibles.

### Retry et dead-letter
- Backoff exponentiel avec jitter et nombre maximal de tentatives.
- Politique initiale indicative : 1 min, 5 min, 15 min, 1 h, 6 h, puis dead-letter ; valeurs configurables.
- Le worker doit réclamer les tâches avec un lease afin qu'un crash permette la reprise.
- Une livraison en dead-letter n'est plus retentée automatiquement.
- La reprise manuelle crée une nouvelle exécution liée à la livraison d'origine ; l'historique précédent est conservé.

### Rejeu
- Le rejeu est une action explicite, autorisée et auditée.
- Il ne modifie jamais le payload original ni les tentatives précédentes.
- Un replay crée une nouvelle livraison/exécution liée à l'événement et à la livraison source.
- L'interface doit avertir que le système consommateur peut appliquer l'effet métier une seconde fois.

## 3. Rôles initiaux

| Rôle | Capacités |
|---|---|
| Owner | Gestion complète de l'organisation et des membres |
| Admin | Gestion projets, endpoints, clés et consultation |
| Developer | Gestion endpoints, schémas et événements du projet |
| Viewer | Lecture des événements, livraisons et métriques |

Les clés API sont des identifiants machine liés à un projet ; elles ne remplacent pas les sessions utilisateurs du dashboard.

## 4. Critères d'acceptation MVP

- Un événement accepté survit à un redémarrage du processus API.
- Une même clé d'idempotence ne crée pas deux événements.
- Un endpoint abonné reçoit le corps stable et la signature vérifiable.
- Une réponse 500 déclenche une reprise selon la politique.
- Une réponse 400 est classée permanente par défaut.
- Un worker redémarré récupère les tâches dont le lease a expiré.
- Le rejeu crée une nouvelle trace sans écraser l'ancienne.
- Un utilisateur d'un tenant ne peut lire ni modifier les ressources d'un autre tenant.
- Les URLs internes et adresses de métadonnées sont bloquées avant livraison.
- Les tests couvrent les courses concurrentes et les pannes entre commit et traitement outbox.

## 5. Sémantique de livraison

RelayForge vise une livraison **at-least-once**. Un timeout peut survenir après que le destinataire a traité la requête mais avant que RelayForge ait reçu sa réponse. La plateforme peut donc envoyer à nouveau le même événement. Les destinataires doivent dédupliquer à partir de l'identifiant stable de l'événement ou de la livraison.
