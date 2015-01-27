Fichier _/includes/config.php_

Veuillez remplacer les valeurs nécessaires (username, password, dbname etc)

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
