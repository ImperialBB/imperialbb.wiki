# Block
_./classes/template.php_
Cette classe est utilisée par la classe [**Template**](https://github.com/CegepSTH/imperialbb/wiki/Classe-Template)

## public string $ouput 
Résultat de substitution et d'analyse du bloc. 

## public __construct(_$str_file_, _$str_blockName_, array _$values_)
Ouvre le fichier **$str_file** et cherche le contenu du bloc **$str_blockName** et substitue les valeurs du tableau associatif **$values** et insère immédiatement le résultat dans la propriété **Block->$output**. 
* **$str_file** Chemin relatif vers le fichier modèle. Doit inclure l'extension. Doit être ouvrable en lecture. 
* **$str_blockName** Nom du bloc à analyser et substituer. Si le bloc a déjà été analyser durant l'exécution du script appelant, une optimisation évite de réouvrir le fichier, accélérant le rendu. (Voir notes)
* **$values** Tableau associatif des variables et de leurs valeurs sous forme ```$variableName => $value```

### Notes
Les noms de blocs doivent être unique, sinon un risque de conflit pourrait survenir et produit un résultat non voulu.