# Détails techniques:
* Le nom de domaine est acheté par Communications Charlevoix chez GoDaddy.
* Le serveur DNS (faisant le lien entre l'IP et "hydrometeocharlevoix.com") est chez Hurricane Electric Internet Services.
* Les serveurs Apache et Postgres sont chez HostUS.
* Construire Timakan.java avec "clean compile assembly:single"

## L'architecture du projet:
![Schéma de l'architecture](https://raw.githubusercontent.com/Minganie/Timakan/master/wiki_resources/Architecture.png)

## Installation:
1. Installer un serveur web.
2. Déballer les fichiers du [dossier timakan](https://github.com/Minganie/Timakan/tree/master/timakan) dans "htdocs" ou l'équivalent du serveur web.
3. Installer Postgres et Postgis.
4. Restaurer la base de données.
5. Donner la permission à l'utilisateur "postgres" d'écrire dans le dossier "csv" du serveur web.
6. Déballer [timakan.jar](https://github.com/Minganie/Timakan/blob/master/target/timakan-1.0-SNAPSHOT-jar-with-dependencies.jar) dans un dossier de votre choix.
7. Inscrire les mots de passe aux endroits appropriés pour timakan.java et camera_updater.sh.
8. Créer une tâche planifiée qui exécutera "java -jar timakan-...-.jar" toutes les cinq minutes.
9. Créer une tâche planifiée qui exécutera "camera_updater.sh" toutes les demi-heures.

# Bibliographie 
Consulter sur [Zotero](https://www.zotero.org/groups/2205924/tikaman)