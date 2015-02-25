L'installation du site web est relativement simple et rapide.
## Pré-requis
**Serveur Linux avec Appache:** Une installation sur Windows pourrait provoquer certains bugs (notamment une impossibilité de créer un nouveau compte.

**Serveur de base de données MySQL avec une BD vide:** Il faudra spécifier l'adresse de la BD, le nom de la BD, le nom d'utilisateur et le mot de passe à utiliser lors de l'initialisation du site web. Il est recommandé de créer un utilisateur ayant des droits ```CREATE TABLE, SELECT, INSERT, UPDATE et DELETE``` sur la base de données d'ImperialBB. Il n'est pas nécessaire de remplir la BD, ImperialBB s'en chargera lors de l'initialisation du site web.

## Initialisation:
Lors de la première utilisation, vous serez redirigés vers la page d'installation. Vous devrez spécifier les informations concernant la base de données (adresse, nom d'utilisateur, mot de passe et nom de la BD), le nom du forum, la description, le forum path (l'adresse racine du site web apparaissant dans la barre URL du browser), et les informations du compte administrateur (nom d'utilisateur, mot de passe et email).
  
**Attention:** Dans le champ ```Forum Path```, le système ne détecte pas tout le temps la bonne adresse, il faut s'assurer que l'adresse complète soit présente (e.g. ```http://monserveur.com/monforum``` ou ```http://monforum.monserveur.com/```).  
  
**Important:** L'application doit avoir les droits d'écriture et lecture dans les dossiers ```images/avatars``` et 
```images/avatars/uploads``` .  
  
Il est important de noter que le système Email de PHP ne fonctionne pas avec les serveur SMTP qui utilisent SSL (i.e. Hotmail ou Gmail). Vous pouvez désactiver l'envoie d'email et l'utilisation du SMTP dans le panneau d'administration, dans «Configuration». 

## Création du fichier config.php
En ce moment, il faut remplir manuellement le fichier includes/config.php. Le contenu du fichier devrait être généré par le module d'initialisation et apparaître dans la page de confirmation. Il suffit de copier le contenu et de le coller dans le fichier includes/config.php.

## Prochaines étapes
À ce point, le site web devrait être fonctionnel. Il ne vous reste qu'à configurer les forums et configurer votre installation.

## Recommandations:
**Utiliser HTTPS:** Lorsque l'encryption n'est pas activée, les mots de passe voyagent sur le réseau en clair. Il est donc fortement conseillé d'utiliser une encryption appropriée HTTPS (SSL / TLS), minimalemnet pour les page de connexion et d'inscription.