# Template
_./classes/template.php_  
Cette classe est utilisée pour analyser et faire un rendu d'un template.  

## public __construct(_$str_file_, _&$lang_)
Constructeur de la classe.  
* **$str_file** Fichier à chemin relatif du template (ex. ```index.tpl```) 
* **&$lang** Référence sur la variable langue.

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

## public string render()
Effectue le rendu du template courant. 
* **returns** ```string``` représentant le rendu du template.

## public static setBasePath(_$str_basePath)
Défini le chemin de base du template et l'assigne à une variable statique partagée par les instances de ```Template``` en cours. 
* **$str_basePath** Chemin du template.