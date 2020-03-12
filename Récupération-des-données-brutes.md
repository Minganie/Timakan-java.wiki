# À faire une seule fois

## Créer une clé SSH
1. Sur Windows, télécharger et installer [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Choisir la version "Package Files", MSI, 64 bits (en supposant que votre OS est Windows 64 bits = votre ordi a moins de 10 ans). Les options par défaut de l'installateur suffisent.
2. Ouvrir PuTTYgen et presser le bouton "Generate". Bouger le curseur de la souris dans le gros rectangle en haut de la fenêtre.
3. Entrer un mot de passe dans "Key passphrase" et confirmer dans "Confirm passphrase". Mémoriser le mot de passe est important.
4. Copier la chaîne de caractères dans le rectangle en haut de la fenêtre intitulé "Public key for pasting into OpenSSH authorized_keys file". La chaîne doit commencer par ssh-rsa.
5. Envoyer cette clé PUBLIQUE à votre administratrice système.
6. (Optionnel) Presser le bouton "Save public key". Sauvegarder la clé avec un nom et à un endroit de votre choix. La convention est de donner une extension .pub aux clés publiques.
7. Presser le bouton "Save private key". Sauvegarder la clé avec un nom et à un endroit de votre choix où vous serez en mesure de la retrouver plus tard.
8. Dans le menu Conversions, choisir "Export OpenSSH key". Sauvegarder la clé avec un nom et à un endroit de votre choix où vous serez en mesure de la retrouver plus tard. **Ajouter manuellement une extension de fichier .pem à la fin du nom de fichier.**

**===IMPORTANT===**

**NE JAMAIS PARTAGER OU TRANSPORTER VOTRE CLÉ PRIVÉE (formats ppk et pem)**. Ne l'envoyez pas par courriel, ne la mettez pas sur une clé USB, ne la passez pas sur le réseau interne. Si vous avez besoin d'accéder aux données brutes à partir de deux ordinateurs, générez une clé sur chacun et envoyez les deux clés PUBLIQUES (qui commencent par ssh-rsa) à votre administratrice système. Ça la dérange pas, promis.

## Installer pgAdmin
1. Télécharger pgAdmin https://www.pgadmin.org/download/ (Windows, dernière version, cliquer sur le lien ...x86.exe, pas ...x86.exe.asc)
4. Dans pgAdmin, créer un nouveau serveur avec les options suivantes:
![Configuration 1](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_1.PNG)
![Configuration 2](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_2.PNG)
![Configuration 3](https://raw.githubusercontent.com/Minganie/Timakan/master/StationEdition/pgadmin_config_3.PNG)
2. Demander à votre administratrice système de vous fournir un utilisateur Linux.
3. Demander à votre administratrice système de vous fournir un utilisateur Postgres.
5. Les données brutes peuvent être consultées dans Servers > hydrometeocharlevoix > Databases > timakan > schemas > public > views, où chaque vue porte le numéro de série de la station.