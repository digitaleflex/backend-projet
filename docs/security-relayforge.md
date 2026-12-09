# Sécurité — RELAYFORGE

## Actifs à protéger

- Payloads d'événements et données personnelles éventuelles.
- Clés API d'ingestion.
- Secrets HMAC des endpoints.
- Identités, memberships et permissions.
- Historique des événements, livraisons et audits.
- Disponibilité et réputation réseau des endpoints clients.

## Principales menaces

| Menace | Contrôles requis |
|---|---|
| Accès inter-tenant | Scoping tenant systématique, contraintes composites, tests négatifs, RLS en défense supplémentaire |
| Vol de clé API | Affichage unique, hash avec algorithme adapté, scopes, révocation, rotation, rate limiting |
| Falsification webhook | HMAC-SHA256 sur corps brut, timestamp, identifiant de livraison, comparaison constante |
| SSRF via endpoint | HTTPS, résolution DNS contrôlée, blocage IP privées/loopback/link-local/multicast/metadata, revalidation à chaque tentative |
| DNS rebinding | Résoudre et vérifier les IP au moment de la connexion, contrôler l'IP réellement contactée |
| Redirection malveillante | Désactiver les redirects dans le MVP ; revalider chaque saut si cela devient nécessaire |
| Fuite de secrets | Redaction des headers, logs et erreurs ; chiffrement des secrets au repos |
| Abus de ressources | Limites de payload, débit, concurrence et nombre d'endpoints |
| Rejeu abusif | Autorisation explicite, audit, quotas et confirmation du risque de double effet |
| Injection / données malformées | Parsing strict, validation de schéma, requêtes SQL paramétrées |

## Politique SSRF obligatoire

La configuration d'une URL webhook est une entrée non fiable. Bloquer au minimum :
- IPv4 privées, loopback, link-local, multicast et réservées.
- IPv6 loopback, unique-local, link-local et multicast.
- Adresses de services metadata des fournisseurs cloud.
- Hostnames internes et suffixes locaux non autorisés.

La protection ne se limite pas à valider la chaîne URL lors de la création. Le DNS peut changer. Le worker doit contrôler la résolution et la destination réseau effective à chaque tentative. En production, privilégier une politique egress au niveau réseau (proxy de sortie ou règles firewall) en complément du contrôle applicatif. Les redirects sont désactivés par défaut.

## Signature webhook

En-têtes proposés :
- `RelayForge-Event-Id`
- `RelayForge-Delivery-Id`
- `RelayForge-Timestamp`
- `RelayForge-Signature: v1=<hex>`

Signature : HMAC-SHA256 du timestamp, d'un séparateur documenté et des octets exacts du corps HTTP. Le consommateur doit vérifier la signature en temps constant, contrôler la fenêtre temporelle et dédupliquer le delivery/event ID.

## Multi-tenant

- Déduire le tenant du contexte authentifié, jamais d'un tenant_id libre fourni par le client.
- Chaque requête SQL doit être scoppée par organization_id et project_id.
- Les opérations d'administration exigent une permission explicite.
- Les erreurs de ressource inexistante et non autorisée peuvent être uniformisées en 404 pour limiter l'énumération.
- Ajouter des tests où tenant A tente de lire, modifier, rejouer ou supprimer une ressource de tenant B.
- Les clés API machine ne doivent avoir que les scopes nécessaires.

## Données et secrets

- Hash des API keys ; ne conserver que préfixe public et hash.
- Secrets HMAC chiffrés avec une clé de chiffrement gérée hors base, avec versionnement pour rotation.
- Ne jamais journaliser Authorization, cookies, secrets, payloads complets par défaut ou headers sensibles.
- Politique de rétention configurable et suppression/expurgation contrôlée.
- Sauvegardes chiffrées et tests de restauration.

## Sécurité opérationnelle

- TLS obligatoire en production.
- Timeouts sur tous les appels sortants.
- Dépendances scannées et mises à jour.
- Images conteneurs minimales, processus non-root.
- Secrets fournis à l'exécution, jamais commités.
- Alertes sur erreurs anormales, hausse des 429, échecs de livraison et backlog.
- Revue de sécurité avant exposition publique.

## Limite de garantie

La signature prouve l'intégrité et l'authenticité du message pour un détenteur du secret ; elle ne garantit pas que le système consommateur traite l'événement une seule fois. La déduplication côté consommateur reste nécessaire.
