# Déploiement, exploitation et observabilité

## Environnements

Prévoir développement, test, staging et production isolés. Comptes, données et secrets ne doivent pas être réutilisés entre environnements.

## Conteneurisation

Si Docker est retenu :
- image reproductible et minimale ;
- exécution non-root ;
- système de fichiers en lecture seule lorsque possible ;
- healthcheck adapté ;
- secrets injectés au runtime ;
- seuls les ports nécessaires exposés.

Aucun Dockerfile ou fichier Compose n'est actuellement présent.

## Observabilité

- **Logs structurés** : horodatage, service, environnement, niveau, trace/request ID.
- **Métriques** : trafic, erreurs, latence par quantiles, saturation et dépendances.
- **Traces** : propagation du contexte entre composants.

Ne pas inclure tokens, mots de passe, données de paiement ou données personnelles inutiles.

## Santé

Distinguer :
- liveness : processus actif ;
- readiness : service apte à recevoir du trafic ;
- dépendances : état observé séparément, sans provoquer de redémarrages en boucle.

## Sauvegardes

- Définir RPO et RTO avec le propriétaire du produit.
- Automatiser les sauvegardes chiffrées.
- Restreindre les accès.
- Tester régulièrement la restauration réelle.
- Documenter rétention et suppression.

Une sauvegarde jamais restaurée en test ne garantit pas la reprise.

## Livraison

1. PR : lint, types, tests et scans.
2. Merge : construire et publier un artefact immuable.
3. Staging : migration contrôlée et smoke tests.
4. Production : déploiement progressif ou fenêtre contrôlée, vérifications et rollback documenté.

Les migrations doivent rester compatibles avec les versions applicatives pendant le déploiement.

## Incidents

Définir canal d'alerte, responsable, escalade, collecte des preuves, communication et retour d'expérience. Préserver les traces nécessaires à l'analyse.
