# TP Big Data - Accidents routiers 2022 (BAAC)

Projet Big Data académique d'analyse des accidents routiers en France (BAAC 2022) avec une stack Hadoop + Spark + Hive conteneurisée. Le dépôt inclut les services Docker Compose, les étapes de chargement HDFS/Hive et un notebook Jupyter complété pour l'exploration.

## Stack

- Hadoop (HDFS) - images bde2020
- Spark 3.5 (standalone)
- Hive 4.0 + metastore Postgres
- Jupyter (PySpark)

## Organisation du dépôt

- `docker-compose/docker-compose.yml`: stack locale (HDFS, Spark, Hive, Jupyter)
- `docker-compose/data/`: fichiers CSV BAAC 2022
- `docker-compose/notebooks/`: notebooks Jupyter
- `scripts/hdfs_commands.md`: commandes HDFS (création et import)
- `scripts/hive_commands.md`: commandes Hive + requêtes d'exemple
- `Load_DATA_HIVE.txt`: DDL Hive et notes de chargement
- `Réponses_questions_TP.md`: réponses écrites au TP

## Prérequis

- Docker + Docker Compose

## Démarrage rapide

Démarrer la stack :

```bash
docker compose -f docker-compose/docker-compose.yml up -d
```

Vérifier les services :

```bash
docker ps
```

## Charger les données dans HDFS

Ouvrir un shell dans le conteneur NameNode et exécuter les commandes dans :

- `scripts/hdfs_commands.md`

Les CSV sont déjà montés dans le conteneur sous `/data`.

## Créer les tables Hive

Se connecter à Hive et exécuter le DDL dans :

- `Load_DATA_HIVE.txt`
- `scripts/hive_commands.md` (contient des requêtes d'exemple)

Note : dans certains environnements, le conteneur Hive ne résout pas le hostname `namenode` ; utiliser l'IP du conteneur dans l'URI HDFS comme indiqué dans `scripts/hive_commands.md`.

## Explorer avec Spark / Jupyter

Ouvrir Jupyter Lab sur :

- `http://localhost:8888`

Le notebook complété se trouve dans `docker-compose/notebooks/`.

## Livrables

- Requêtes analytiques dans `scripts/hive_commands.md`
- Réponses écrites dans `Réponses_questions_TP.md`

## Licence

Ce dépôt est à usage académique. Ajoutez une licence si vous prévoyez de le distribuer.
