Bienvenue sur le wiki pour Timakan!

# Utilisation:
* Consulter la page web!
* Créer/modifier les stations à l'aide de QGIS, tel que spécifié dans la section ci-bas.

# Édition des stations:
Chaque station météorologique peut afficher des données de l'un de trois fournisseurs; de plus, ça doit être "Info-Climat", pas "info-climat" ou "Info-Cimat". Ceci implique qu'il y a des *restrictions* à respecter lors de l'édition des stations.

Le logiciel QGIS offre une interface raisonnable afin d'assurer le respect de ces contraintes. Malheureusement, ceci ne se fait pas automatiquement; il faut configurer le projet .qgs et cette configuration n'est pas triviale pour un non-informaticien. Le projet "Éditeur de stations.qgs" est déjà configuré de la manière appropriée, il est donc fortement conseillé de l'utiliser lorsque l'édition des stations est nécessaire.

Lors de l'ouverture du projet "Éditeur de stations.qgs", un nom d'utilisateur et un mot de passe seront demandés afin de se connecter à la base de données "Timakan" sous Postgres. Utiliser un utilisateur détenant les permissions "timakan_stations_editor", par exemple pbourdon.

## Stations de niveau d'eau
Il est possible d'ajouter ou modifier une station de niveau d'eau à l'aide des outils usuels de QGIS. Prenez toutefois note des éléments suivants:
* Pour ajouter une nouvelle station, vous *devez* inscrire le numéro de série et l'adresse courriel exacts, de même que les niveaux de surveillance et de débordement. Si vous laissez les champs vides, le logiciel ne vous laissera pas créer la station. Si vous mettez des données bidon, vous causerez des erreurs lors de la mise à jour des données qui inonderont la boîte de courriel de la sécurité publique toutes les *cinq minutes*.
* Si vous changez l'adresse courriel ou le mot de passe de la boîte de courriel Home Station, vous *devez* en aviser l'administrateur système.
* L'ajout d'une nouvelle station ne requiert pas d'autre ajustement que l'ajout par QGIS.

## Stations météorologiques
Il est possible d'ajouter ou modifier une station météorologique à l'aide des outils usuels de QGIS. Prenez toutefois note des éléments suivants:
* Le champ "*publisher*" est un champ spécial, puisqu'il ne peut prendre que trois valeurs prédéterminées. Le projet "Éditeur de station" est configuré pour forcer le respect de cette contrainte.
* Puisque l'ajout d'un nouveau fournisseur de données requiert un changement du code, la contribution de votre administrateur système est requise pour ajouter un nouveau fournisseur.
* Le *numéro de série* doit absolument être exact pour les stations d'Info-climat et de Weather Underground.
* L'*URL* doit absolument être exact pour les stations d'Environnement Canada.

## Caméras de surveillance
Il est possible d'ajouter ou modifier une caméra de surveillance à l'aide des outils usuels de QGIS. Prenez toutefois note des éléments suivants:
* L'adresse IP *doit* être exacte. Elle peut être du format ip seulement (par exemple, 203.12.52.132) ou être du format ip+port (par exemple, 203.21.52.124:2565).
* L'ajout d'une nouvelle caméra de surveillance, si elle possède le même utilisateur, le même code d'accès et la même adresse IP qu'une caméra existante (ip seulement), ne requiert pas d'autre modification que son ajout par QGIS. Si l'utilisateur, le code d'accès ou l'adresse IP sont différents, votre administrateur système doit effectuer cette modification pour vous.

# Accès aux données brutes
1. Télécharger pgAdmin https://www.pgadmin.org/download/ (Windows, dernière version, cliquer sur le lien ...x86.exe, pas ...x86.exe.asc)
2. Demander à votre administratrice système de vous fournir un utilisateur Linux.
3. Demander à votre administratrice système de vous fournir un utilisateur Postgres.
4. Dans pgAdmin, créer un nouveau serveur avec les options suivantes:
![Configuration 1](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_1.PNG)
![Configuration 2](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_2.PNG)
![Configuration 3](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_3.PNG)
5. Les données brutes peuvent être consultées dans Servers > hydrometeocharlevoix > Databases > timakan > schemas > public > views, où chaque vue porte le numéro de série de la station.

# Erreurs fréquentes:
* Un courriel de données envoyées par une station non présente dans la base de données provoquera l'envoi d'un courriel d'avertissement à la sécurité publique.
* Un courriel de données présentant des erreurs de cohérence des données, comme un numéro de senseur manquant, provoquera l'envoi d'un courriel d'avertissement à la sécurité publique.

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