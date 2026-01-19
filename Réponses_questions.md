# TP Big Data – Analyse des accidents routiers 2022

## Réponses aux questions

---

### ❓ Question (analyse) – Partie 1.2

**Pourquoi ces données ne peuvent-elles pas être correctement modélisées dans un simple fichier unique ?**

**Réponse :**  
Parce que les données sont relationnelles, volumineuses et hétérogènes (4 tables liées par clés), ce qui impose un modèle distribué et normalisé.

---

### ❓ Question technique – Partie 1.4

**Que se passe-t-il physiquement lorsqu'un fichier CSV est copié dans HDFS ?**

**Réponse :**  
Le fichier est découpé en blocs, répliqué sur plusieurs DataNodes et référencé dans les métadonnées du NameNode.

---

### ❓ Question (réflexion) – Partie 1.5

**En quoi cette architecture permet-elle une tolérance aux pannes sans RAID matériel ?**

**Réponse :**  
Grâce à la réplication automatique des blocs sur plusieurs nœuds, la perte d’un nœud n’entraîne pas la perte des données.

---

### ❓ Question – Partie 2

**Pourquoi l'inférence de schéma peut-elle être coûteuse sur de très grands volumes ?**

**Réponse :**  
Car Spark doit scanner une grande partie des données pour déduire les types, ce qui déclenche des lectures distribuées lourdes.

---

### ❓ Question – Partie 3

**Pourquoi Spark SQL est-il bien adapté à cette phase exploratoire ?**

**Réponse :**  
Parce qu’il permet des requêtes interactives rapides en mémoire avec optimisation automatique des plans d’exécution.

---

### ❓ Question – Partie 4

**Quelle est la différence fondamentale entre une table Hive et une vue Spark SQL ?**

**Réponse :**  
Une table Hive est persistante dans le metastore et HDFS, une vue Spark SQL est temporaire et liée à une session.

---

### ❓ Comparaison Spark SQL vs Hive (Partie 4)

**Différences principales :**

| Critère          | Spark SQL               | Hive                      |
| ---------------- | ----------------------- | ------------------------- |
| Temps de réponse | Rapide (in-memory)      | Plus lent (MapReduce/Tez) |
| Usage            | Exploration interactive | Entrepôt analytique       |
| Persistance      | Temporaire              | Persistante               |
| Moteur           | Spark                   | YARN + Tez                |
| Métastore        | Optionnel               | Central                   |

---

### ❓ Justification d’architecture Big Data

**Pourquoi cette architecture est pertinente pour les données BAAC ?**

**Réponse :**  
Elle sépare stockage (HDFS), calcul (Spark), structuration (Hive) et permet la montée en charge, la tolérance aux pannes et l’analyse distribuée.

---

### ❓ Organisation du Data Lake

**Pourquoi un dossier par table et par année ?**

**Réponse :**  
Pour garantir la cohérence des schémas, la traçabilité temporelle et l’extensibilité industrielle.

---

### ❓ Rôle des composants

| Composant | Rôle                                   |
| --------- | -------------------------------------- |
| HDFS      | Stockage distribué tolérant aux pannes |
| Spark     | Moteur de calcul distribué             |
| Hive      | Entrepôt SQL analytique                |

---

### ❓ Comparaison Hive / Spark SQL

**Pourquoi Hive est plus lent que Spark SQL dans ce TP ?**

**Réponse :**  
Hive lance des jobs distribués persistants sur disque, Spark travaille majoritairement en mémoire.

---

### ❓ Pourquoi faut-il utiliser l’IP du NameNode dans Hive ?

**Réponse :**  
Parce que le conteneur Hive ne résout pas le hostname `namenode` en DNS, l’URI HDFS doit pointer vers l’IP Docker réelle.

Exemple correct :

```sql
CREATE EXTERNAL TABLE caracteristiques_2022
USING parquet
LOCATION 'hdfs://172.26.0.2:8020/data/accidents/2022/caracteristiques'
TBLPROPERTIES ("skip.header.line.count"="1");
```

### ❓ Pourquoi Hive est adapté à un contexte industriel ?

**Réponse :**  
Car il fournit un schéma persistant, partageable, versionné et interrogeable par des outils BI.

---

### ❓ Conclusion

**Synthèse :**

- HDFS : data lake distribué
- Spark : exploration rapide
- Hive : structuration long terme
- Spark SQL : analyse interactive
- HiveQL : SQL industriel massivement parallèle
