# Template
_./classes/template.php_  
Cette classe est utilisée pour analyser et faire un rendu d'un template.  

## public __construct(_$str_file_)
Constructeur de la classe.  
* **$str_file** Fichier à chemin relatif du template (ex. ```index.tpl```) 

## public setVar(_$str_name_, _$value_)
Assigne une valeur à une variable dans le template. 
* **$str_name** Nom de la variable dans le template (ex. "nom" correspond à ```{nom}```)
* **$value** Valeur à assigner à la variable.

## public setVars(array _$vars_)
Assigne une plusieurs valeurs à plusieurs variable via un tableau associatif. Cette fonction itère et appelle ```setVar``` pour chaque paire. 
* **$vars** Tableau associatif sous la forme ```$name => $value``` 

## public addToTag(_$str_tagName_, _$str_content_)
Assigne un contenu à un tag. Fonctionne un peu comme un include. 
* **$str_tagName** Nom du tag (ex. "nom" correspond à ```<!-- TAG nom -->``` 
* **$str_content** Contenu du tag (template). Si un objet template est passé à cette fonction, elle appellera ```$str_content->render()``` .

## public addToTags(array _$tags_)
Itère parmi le tableau associatif ```$tags``` sous forme ```$tagName => $content``` et appel ```addToTag```.
* **$tags** Tableau associatif de tags sous la forme ```$tagName => $content``` où ```$content``` peut être soit le contenu en ```string``` ou un objet ```Template```. 

## public addToBlock(_$str_name_, array _$values_) 
Ajoute un bloc au template. Si le bloc est déjà assigné, cela **ajoutera** l'équivalent du bloc au même bloc.
* **$str_name** Nom du bloc. Favorisé en minuscule. 
* **$values** Variables à assigner dans le bloc sous forme de tableau associatif ```$varName => $value```

### Note
Le bloc est analysé et les valeurs sont remplacées au moment de l'appel de cette fonction. 

## public string renderBlock(_$str_name_, array _$values_)
Effectue le rendu du bloc spécifié dans une string. 
* **$str_name** Nom du bloc
* **$values** Variables à assigner dans le bloc sous forme de tableau associatif ```$varName => $value```
* **returns** ```string``` représentant le rendu du bloc.

## public string render()
Effectue le rendu du template courant. 
* **returns** ```string``` représentant le rendu du template.

### Note
Lorsque ```render()``` est appelé, le résultat est conservé en mémoire interne pour la prochaine fois que cette fonction est appelée. La mémoire interne est vidée, il n'est donc plus possible de rajouter des variables une fois que ```render()``` a été procédé.

## public static addNamespace(_$str_name_, array _&$values_)
Ajoute ou remplace un namespace identifié ```$str_name``` avec les valeurs ```$values``` représentant un tableau associatif ```$key => $value``` pris en référence.
* **$str_name** Identifiant du namespace (Ex. "namespace" correspond a ```{namespace.variable}```). 
* **&$values** Tableau associatif sous forme ```$key => $value```. Le tableau n'est pas copié, mais pris en référence. Aucune valeur ne changera. 

## public static setBasePath(_$str_basePath)
Défini le chemin de base du template et l'assigne à une variable statique partagée par les instances de ```Template``` en cours. 
* **$str_basePath** Chemin du template.