# Accès aux données brutes
1. Télécharger pgAdmin https://www.pgadmin.org/download/ (Windows, dernière version, cliquer sur le lien ...x86.exe, pas ...x86.exe.asc)
2. Demander à votre administratrice système de vous fournir un utilisateur Linux.
3. Demander à votre administratrice système de vous fournir un utilisateur Postgres.
4. Dans pgAdmin, créer un nouveau serveur avec les options suivantes:
![Configuration 1](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_1.PNG)
![Configuration 2](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_2.PNG)
![Configuration 3](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_3.PNG)
5. Les données brutes peuvent être consultées dans Servers > hydrometeocharlevoix > Databases > timakan > schemas > public > views, où chaque vue porte le numéro de série de la station.