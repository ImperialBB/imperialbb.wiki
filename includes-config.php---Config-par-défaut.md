Fichier _/includes/config.php_

### Voici les niveaux pour les utilisateurs (user_level): 
```
5 : administrateur
4 : modérateur
3 : utilisateur normal
2 : utilisateur non-activé
1 : invité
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
$database["prefix"] = "*";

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
