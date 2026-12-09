# Référentiel de sécurité backend

Ce référentiel est une base à adapter au modèle de menace, aux données et aux obligations du produit. Il ne constitue ni une certification ni une preuve de conformité.

## Identité et sessions

- Utiliser un mécanisme d'authentification éprouvé.
- Hacher les mots de passe avec un algorithme adaptatif moderne, par exemple Argon2id ou bcrypt correctement paramétré.
- Prévoir récupération de compte et révocation des sessions.
- Protéger les cookies avec `HttpOnly`, `Secure` et `SameSite` adaptés.
- Activer MFA pour les comptes privilégiés lorsque possible.
- Éviter de révéler si un email est enregistré.

## Autorisation

- Refuser par défaut.
- Vérifier les permissions côté serveur à chaque opération et sur chaque objet.
- Contrôler l'appartenance à l'organisation/tenant si multi-tenant.
- Ne pas confondre rôle affiché par l'interface et permission effective.
- Tester les accès horizontaux (IDOR/BOLA) et verticaux.

## API et entrées

- Valider type, format, longueur, plage et taille des payloads.
- Utiliser des requêtes paramétrées.
- Limiter débit, tentatives et taille des requêtes.
- Définir CORS avec origines explicites.
- Protéger les opérations basées sur cookies contre CSRF.
- Contrôler redirections, uploads et URLs distantes contre SSRF et abus.
- Ne pas exposer stack traces ni détails internes en production.

## Données et cryptographie

- TLS en transit.
- Chiffrement des sauvegardes et des données sensibles au repos selon le risque.
- Clés hors du code, avec rotation et séparation des environnements.
- Ne pas journaliser mots de passe, tokens, secrets ou données personnelles inutiles.
- Définir conservation, suppression et habilitations.

## Chaîne logicielle

- Verrouiller les dépendances.
- Scanner vulnérabilités et secrets en CI.
- Produire des artefacts reproductibles.
- Exécuter les conteneurs sans privilèges.
- Réduire les permissions des tokens CI et comptes de service.

## Audit

Pour les actions critiques, journaliser acteur, action, ressource, résultat, horodatage et identifiant de corrélation. Protéger les logs contre la modification non autorisée et définir leur conservation.

## Checklist préproduction

- [ ] Authentification et récupération de compte testées.
- [ ] Permissions serveur testées pour chaque endpoint.
- [ ] IDOR/BOLA et isolation tenant vérifiés si applicable.
- [ ] Rate limiting et limites de payload définis.
- [ ] CORS, CSRF et cookies vérifiés selon le mode d'authentification.
- [ ] Secrets absents du dépôt et des logs.
- [ ] Entrées validées et requêtes paramétrées.
- [ ] Sauvegarde et restauration testées.
- [ ] Dépendances et images analysées.
- [ ] Procédure de réponse à incident définie.
