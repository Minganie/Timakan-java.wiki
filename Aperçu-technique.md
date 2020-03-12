# Détails techniques:
* Le nom de domaine est acheté par Communications Charlevoix chez GoDaddy.
* Le serveur DNS (faisant le lien entre l'IP et "hydrometeocharlevoix.com") est chez Hurricane Electric Internet Services.
* Les serveurs Apache et Postgres sont chez HostUS.
* Construire Timakan.java avec "clean compile assembly:single"

## L'architecture du projet:
![Schéma de l'architecture](https://raw.githubusercontent.com/Minganie/Timakan/master/Architecture.png)

## Installation:
1. Installer un serveur web.
2. Déballer les fichiers du [dossier timakan](https://github.com/Minganie/Timakan/tree/master/timakan) dans "htdocs" ou l'équivalent du serveur web.
3. Ajouter la consigne "directory" du fichier [part of http.conf](https://github.com/Minganie/Timakan/blob/master/dev_info/part%20of%20httpd.conf) à la configuration du serveur web.
4. Installer Postgres.
5. En tant que "postgres", créer les utilisateurs à l'aide du script [users.sql](https://github.com/Minganie/Timakan/blob/master/dev_info/users.sql), en remplaçant tous les "SECURE_PASSWORD_HERE" par des mots de passe appropriés, puis en enlevant le symbole de commentaire "--" des lignes contenant du SQL.
6. Ajuster l'authentication de Postgres pour les connexions à distance et l'exécution des tâches planifiées.
7. Restaurer la base de données "timakan" à partir d'un pg_dump...
8. Donner la permission à l'utilisateur "postgres" d'écrire dans le dossier "csv" du serveur web.
9. Déballer [timakan.jar](https://github.com/Minganie/Timakan/blob/master/target/timakan-1.0-SNAPSHOT-jar-with-dependencies.jar) dans un dossier de votre choix.
10. Inscrire les mots de passe aux endroits appropriés pour timakan.java et camera_updater.sh.
11. Créer une tâche planifiée qui exécutera "java -jar timakan-...-.jar" toutes les cinq minutes.
12. Créer une tâche planifiée qui exécutera "camera_updater.sh" toutes les demi-heures.

# Bibliographie 
Consulter sur [Zotero](https://www.zotero.org/groups/2205924/tikaman)