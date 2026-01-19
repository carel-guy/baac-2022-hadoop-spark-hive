# HDFS - Commandes du TP


- `docker compose exec namenode bash` : ouvre un shell dans le conteneur HDFS pour lancer les commandes.
- `hdfs dfs -mkdir -p /data/accidents/2022/{caracteristiques,lieux,vehicules,usagers}` : cree l arborescence HDFS pour les donnees 2022 en une seule commande.
- `hdfs dfs -ls -R /data/accidents/2022` : verifie la creation des dossiers dans HDFS.
- `ls /data` : verifie la presence des fichiers CSV sources dans le conteneur.
- `hdfs dfs -put /data/caracteristiques-2022.csv /data/accidents/2022/caracteristiques/` : copie les caracteristiques dans HDFS.
- `hdfs dfs -put /data/lieux-2022.csv /data/accidents/2022/lieux/` : copie les lieux dans HDFS.
- `hdfs dfs -put /data/vehicules-2022.csv /data/accidents/2022/vehicules/` : copie les vehicules dans HDFS.
- `hdfs dfs -put /data/usagers-2022.csv /data/accidents/2022/usagers/` : copie les usagers dans HDFS.
- `hdfs dfs -ls -R /data/accidents/2022` : controle les fichiers charges dans chaque dossier.
- `hdfs dfs -du -h /data/accidents/2022` : affiche la taille HDFS de chaque sous-dossier.
- `hdfs dfs -ls /data/accidents/2022` : verifie rapidement les 4 dossiers de la zone 2022.

