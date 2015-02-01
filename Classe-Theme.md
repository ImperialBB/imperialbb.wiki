# Theme
./classes/class_template.php  
  
Cette classe correspond au moteur de template. Il permet de générer des pages HTML à partir des modèles TPL ( _.tpl_ ). 

## **void** Theme()  
Constructeur style PHP4. Ce constructeur ne fait rien. Littéralement.  

## **void** new_file(_$template_name_, _$template_)
* **$template_name** Nom du fichier template. Utilisée comme clef. 
* **$template** Chemin du fichier relatif, incluant l'extension.

### Exemple

```$theme->new_file("home", "home.tpl");```

### Notes
Si vous êtes dans l'administration, vous n'avez **pas** besoin de spécifier ```admin/nom_fichier.tpl```. 


## **string** parse(_$file_)
Analyse et substitue les données du fichier template choisi.  
* **$file** Fichier à analyser et à substituer les données, incluant l'extension. 
* **returns** Contenu du fichier analysé et substitué si succès. Dans le cas d'un échec, retourne la valeur de **$file**.

### Notes 
Éviter à tout prix d'utiliser cette fonction malicieuse. Elle inclu directement le fichier **$file** ```include($file)``` et permet l'accès aux variables contenant l'informations sensible de configuration.

## **void** replace_tags(_$template_name_, _$tags_, _$no_parse = false_)
Substitue les variables du type template par les données du tableau associatif (```array```) **$tags**.
* **$template_name** Nom du template à substituer les variables données (ex. ```home```)
* **$tags** Tableau associatif ```clef => valeur``` sensible à la casse. 
* **$no_parse** Variable désuette. 

## **void** insert_file(_$template_name_, _$tag_, _$filename_)
Remplace les variables templates correspondant à **$tag** contenu dans le modèle **$template_name** par le résultat de ```$this->parse($filename);```
* **$template_name** Clef du modèle template.
* **$tag** Variable template à "insérer" dans le template. 
* **$filename** Nom du fichier correspondant à insérer. 

## **void** insert_nest(_$template_name_, _$name_, _$tags = ''_)
Insère dans les valeurs associée du tableau **$tags** contenu dans le bloc de variable **$name** dans le modèle ayant pour clef **$template_name**. 
* **$template_name** Nom du modèle.
* **$name** Nom du bloc à insérer. 
* **$tags** Tableau associatif ```clef => valeur``` des variables à remplacer. 

## **array** __implode_nested_array(_$array_)
Converti un tableau associatif de 3 dimensions à un tableau associatif à 2 dimensions. 
* **$array** Tableau associatif à 3 dimensions.

## **void** add_nest(_$template_name_, _$name_)
Ajoute un bloc de template nommé **$name** dans le modèle **$template_name**. 
* **$template_name** Nom du modèle. 
* **$name** Nom du bloc.

## **void** switch_nest(_$template_name_, _$name_, _$val_, _$tags = ''_)
Change le bloc courant pour le bloc **$name** dans le modèle **$template_name**, avec les variables données. 
* **$template_name** Nom du modèle.
* **$name** Nom du bloc. 
* **$val** Valeur booléenne. Lorsque à true, débute un switch. Lorsque à false, termine un switch. 
* **$tags** Variables à remplacer dans le switch. 

## **bool_string** output(_$template_name_, _$return = false_)
Affiche le résultat sous format HTML du/des modèles analysés et substitués. 
* **$template_name** Nom du modèle à effectuer le rendu. 
* **$return** Si à true, retourne la valeur sous forme de chaîne de caractère du rendu HTML. Si à false, retourne true et affiche le HTML directement. 
* **returns** Code HTML si **$return** est à true, sinon retourne true. 
