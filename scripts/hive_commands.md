# Hive - Commandes du TP

## Preparation reseau

- `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' namenode` : recupere l IP du conteneur namenode pour l URL HDFS puisque les commandes pointées vers une mauvaise location j'ai du utiliser l'addresse IP du conteneur.
- `docker exec -it hive-hs2 beeline -u "jdbc:hive2://hiveserver2:10000/"` : ouvre une session Hive via Beeline.

## Base de donnees

- `CREATE DATABASE IF NOT EXISTS accidents2022;` : cree la base de donnees si elle n existe pas.
- `USE accidents2022;` : selectionne la base de travail.
- `SHOW DATABASES;` : liste les bases disponibles pour verification.
- `SHOW TABLES;` : liste les tables de la base courante.

## Tables externes (HDFS)

- `DROP TABLE IF EXISTS caracteristiques_2022;` : supprime l ancienne table si elle existe.
- `CREATE EXTERNAL TABLE caracteristiques_2022 (Num_Acc STRING, an STRING, mois STRING, jour STRING, hrmn STRING, lum STRING, dep STRING, com STRING, agg STRING, int_cat STRING, atm STRING, col STRING, adr STRING, lat STRING, long STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ';'
STORED AS TEXTFILE
LOCATION 'hdfs://172.26.0.2:8020/data/accidents/2022/caracteristiques'
TBLPROPERTIES ("skip.header.line.count"="1");` : declare la table sur les fichiers HDFS des caracteristiques.

- `DROP TABLE IF EXISTS lieux_2022;` : supprime l ancienne table si elle existe.
- `CREATE EXTERNAL TABLE lieux_2022 (Num_Acc STRING, catr STRING, voie STRING, v1 STRING, v2 STRING, circ STRING, nbv STRING, vosp STRING, prof STRING, pr STRING, pr1 STRING, plan STRING, lartpc STRING, larrout STRING, surf STRING, infra STRING, situ STRING, vma STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ';'
STORED AS TEXTFILE
LOCATION 'hdfs://172.26.0.2:8020/data/accidents/2022/lieux'
TBLPROPERTIES ("skip.header.line.count"="1");` : declare la table sur les fichiers HDFS des lieux.

- `DROP TABLE IF EXISTS vehicules_2022;` : supprime l ancienne table si elle existe.
- `CREATE EXTERNAL TABLE vehicules_2022 (Num_Acc STRING, id_vehicule STRING, num_veh STRING, senc STRING, catv STRING, obs STRING, obsm STRING, choc STRING, manv STRING, motor STRING, occutc STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ';'
STORED AS TEXTFILE
LOCATION 'hdfs://172.26.0.2:8020/data/accidents/2022/vehicules'
TBLPROPERTIES ("skip.header.line.count"="1");` : declare la table sur les fichiers HDFS des vehicules.

- `DROP TABLE IF EXISTS usagers_2022;` : supprime l ancienne table si elle existe.
- `CREATE EXTERNAL TABLE usagers_2022 (Num_Acc STRING, id_vehicule STRING, num_veh STRING, place STRING, catu STRING, grav STRING, sexe STRING, an_nais STRING, trajet STRING, secu1 STRING, secu2 STRING, secu3 STRING, locp STRING, actp STRING, etatp STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ';'
STORED AS TEXTFILE
LOCATION 'hdfs://172.26.0.2:8020/data/accidents/2022/usagers'
TBLPROPERTIES ("skip.header.line.count"="1");` : declare la table sur les fichiers HDFS des usagers.

## Verifications et requetes

- `DESCRIBE FORMATTED caracteristiques_2022;` : verifie schema et emplacement HDFS de la table.
- `SELECT COUNT(*) FROM caracteristiques_2022;` : controle rapide du nombre de lignes chargees.
- `SELECT 1 FROM caracteristiques_2022 LIMIT 1;` : verifie que la table est lisible.
- `SELECT 1 FROM usagers_2022 LIMIT 1;` : verifie que la table usagers est bien creee.
- `SELECT mois, COUNT(DISTINCT Num_Acc) AS nb_accidents FROM caracteristiques_2022 GROUP BY mois ORDER BY mois;` : calcule la repartition des accidents par mois.

## Note sur le chemin HDFS

- Le chemin correct est `hdfs://172.26.0.2:8020/data/accidents/2022/...` car sans prefixe `hdfs://` Hive interprete la location en `file:/...` (systeme local du conteneur Hive).
- L IP du conteneur `namenode` est utilisee pour garantir la resolution reseau depuis le conteneur Hive; le nom de service peut ne pas etre resolu ou n est pas configure dans `fs.defaultFS`.

## Étape 3 - Requêtes Spark SQL en HiveQL

### Requête 1 — Accidents par mois

```sql
SELECT mois, COUNT(DISTINCT Num_Acc) AS nb_accidents
FROM caracteristiques_2022
GROUP BY mois
ORDER BY mois;
```

### Requête 2 — Mois le plus accidentogène

```sql
SELECT mois, COUNT(DISTINCT Num_Acc) AS nb_accidents
FROM caracteristiques_2022
GROUP BY mois
ORDER BY nb_accidents DESC
LIMIT 1;
```

### Requête 3 — Accidents par heure

```sql
SELECT SUBSTR(hrmn,1,2) AS heure, COUNT(DISTINCT Num_Acc) AS nb_accidents
FROM caracteristiques_2022
GROUP BY SUBSTR(hrmn,1,2)
ORDER BY heure;
```

### Requête 4 — Gravité par département

```sql
SELECT c.dep, u.grav, COUNT(*) AS nb_usagers
FROM caracteristiques_2022 c
JOIN usagers_2022 u
ON c.Num_Acc = u.Num_Acc
WHERE u.grav IN ('1','2','3','4')
GROUP BY c.dep, u.grav
ORDER BY nb_usagers DESC;
```

### Requête 5 — Accidents mortels par mois (gravité=2)

```sql
SELECT c.mois, COUNT(DISTINCT u.Num_Acc) AS nb_morts
FROM caracteristiques_2022 c
JOIN usagers_2022 u
ON c.Num_Acc = u.Num_Acc
WHERE u.grav = '2'
GROUP BY c.mois
ORDER BY c.mois;
```
