# ADR 0005 — PostgreSQL et transactional outbox comme socle de distribution

- Date : 2026-12-09
- Statut : Accepted for MVP

## Contexte

L'acceptation d'un événement et la planification de sa distribution doivent être atomiques. Une écriture SQL suivie d'une publication broker indépendante peut perdre ou dupliquer le signal en cas de panne.

## Décision

PostgreSQL est la source de vérité. L'événement et l'entrée outbox sont insérés dans une transaction. Un worker réclame les entrées avec `FOR UPDATE SKIP LOCKED`, crée les livraisons de façon idempotente puis marque l'outbox traitée.

## Options

1. PostgreSQL + outbox et workers (retenu).
2. Broker seul sans transaction avec la base (risque de dual-write).
3. NATS JetStream immédiatement (complexité supplémentaire avant mesure).

## Conséquences

- Durabilité et audit centralisés.
- Déploiement initial simple.
- Le polling doit être optimisé et observé.
- NATS JetStream pourra être introduit plus tard derrière une frontière de publication, sans changer la sémantique transactionnelle avec PostgreSQL.
