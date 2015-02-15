Fichier _/includes/config.php_

### Voici les niveaux pour les utilisateurs (user_level): 
```
5 : administrateur
4 : modérateur
3 : utilisateur normal
2 : utilisateur non-activé
1 : invité
0 : banni
-1 : compte fermé
```

###Veuillez remplacer les valeurs nécessaires (username, password, dbname etc)
```
27 janvier 2015
Voici les informations pour la BD sur le serveur : 
$database["dbname"] = "1legality_ibb";
$database["dbhost"] = "69.70.107.138";
$database["dbpcon"] = "n";
$database["dbuser"] = "imperialbb";
$database["dbpass"] = "me6yzyba5";
$database["dbtype"] = "mysql";
$database["prefix"] = "ibb_";

14 février 2015
La BD est maintenant testé à partir de chez moi, elle est donc en ligne 
et disponible pour qu'on se connecte tous dessus.

De plus j'ai effectué la mise à jour vers PHP 5.4 sur mon serveur apache, 
il est donc prêt à accueillir le site.

```


```
<?php

$database["dbname"] = "imperialbb";
$database["dbhost"] = "localhost";
$database["dbpcon"] = "n";
$database["dbuser"] = "username";
$database["dbpass"] = "password";
$database["dbtype"] = "mysql";
$database["prefix"] = "ibb_";

$db_prefix = $database["prefix"];
$debug = 2;
define("INSTALLED", 1);

?>
```
