# Utilisation des modèles HTML
L'engin template a grandement changé. 
* ```class Theme``` est déprécié
* ```class Template``` et ```class Block``` sont introduites.

Ce document vise à apprendre comment bien séparer le code PHP et le script HTML. 

## Nomenclature
Voici quelques termes que vous devrez maîtriser:
* **template** : Correspond à un modèle HTML. Ces modèles ne contiennent aucun code PHP et aucune valeur, seulement des variables et des blocs.
* **variable** : Une variable sera textuellement remplacée par sa valeur.
* **block** : Un bloc est une partie de code qui peut être répétée plusieurs fois. Généralement utilisée pour afficher plusieurs rangées de données.
* **namespace** : Un "espace de nom". Ce concept est plus complexe, mais permet de lier un type de variable appartenant à un espace de nom. Ces variables sont liées et identifiées dans le templates. 
* **tag** : Un tag est un endroit où une autre vue est inclue. Elle fonctionne un peu comme le ```include``` de PHP ou comme le ```@RenderPartial()```  de C# Razor. 
* **commentaire** : Commentaire qui ne sera pas rendu en HTML (équivalent du ```@* *@``` de C# Razor).

## Étape #1: Configuration
La première étape consiste à configurer l'engin template. Pour y arriver, il y a des fonctions statiques. 

### Configurer le chemin par défaut
Le chemin par défaut ```basePath``` correspond au chemin du dossier du template.  
Pour configurer le chemin par défaut pour chercher les fichiers template, suffit d'utiliser ```Template::setBasePath($basePath)```, qui est un méthode statique qui devrait être appelée avant toute instanciation d'objet, sinon l'engin ne cherchera pas dans le bon dossier. 

### Déclarer et utiliser les variables namespaces 
Les namespaces sont statiques. C'est-à-dire qu'ils peuvent être assignés à tout moment, même s'il est préférable de les assigner au début. Vous devez vous rappeler, c'est qu'un namespace doit être utilisé seulement pour un ensemble de variable partageant un domaine particulier, comme par exemple, les variables de langue utilisent le namespace ```L``` et les variables de configuration utilisent ```C```.

### Déclaration
```
Template::addNamespace("L", array("EMAIL_ADDRESS" => "Adresse email"));
```
Il est important de se souvenir que addNamespace écrira par dessus le namespace du même nom. 

### Utilisation 
Dans les fichiers modèles HTML, vous pouvez appeler les valeurs ainsi:  
```<span style="color: red;">{L.EMAIL_ADDRESS}</span>```  
À notez qu'une variable namespace débute avec le nom du namespace, ici "```L```". 

### Note importante
Peu importe où ces variables sont instanciées, elle seront substituées, qu'elles soient dans un bloc ou dans le fichier. 

## Déclarer et utiliser une variable
Il est possible de déclarer une ou plusieur variable. Concrètement, l'engin template utilise un tableau associatif sous la forme ```array ( $varName => $value )```. Le nom d'une variable devrait toujours en majuscule dans le fichier HTML modèle, et séparer les mots par des underscores (```_```). 

### Déclaration
```
$template = new Template("fichier.tpl");
$template->setVars(array("MY_VAR" => "myStringValue"));
```
### Utilisation
L'élément ```{MY_VAR}``` sera entièrement remplacé par ```myStringValue```  
```
<span style="color: red;">{MY_VAR}</span>
```

## Déclarer et utiliser des blocs
Les blocs sont très importants pour l'engin template, puisqu'ils permettent de répéter la partie du modèle HTML qui se retrouve dans un bloc. Leur utilisation typiques se trouve dans la liste des membres: chaque rangée (1 rangée par membre) est en réalité le même bloc / même modèle. Notez que les blocs peuvent être imbriqués, mais c'est à vous de les gérer dans le code PHP l'ordre de génération. 

### Déclaration
Pour déclarer un bloc dans le code PHP, vous n'avez qu'à utiliser la fonction ```addToBlock```. Cette fonction permet d'ajouter un bloc au template. À noter, que lorsque vous utiliser cette fonction, l'engin compilera **immédiatement** le contenu du bloc avec les valeurs données.   
```
$template = new Template("memberslist.tpl");
$template->addToBlock("member", array("ID" => 1, "NAME" => "Jean-Pierre")); 
```

### Utilisation
Pour utiliser un bloc dans le modèle HTML, il suffit de le déclarer avec ```<!-- BLOCK block_name -->``` et de le terminer avec ```<!-- END BLOCK block_name -->```. Regardez l'exemple ci-bas.  
```
<table>
 <tr>
  <th>id</th><th>name</th>
 </tr>
 <!-- BLOCK member -->
 <tr>
  <td>{ID}</td><td>{NAME}</td>
 </tr>
 <!-- END BLOCK member -->
</table>
``` 
Ainsi, chaque fois que ```addToBlock``` est appelé, ce bloc sera répété avec les bonnes valeurs substituées. **Les noms de blocs doivent être unique afin d'éviter des conflits.**
 
## Déclarer et utiliser des tags (inclure une vue/modèle)
Un tag est un inclusion. Les tags permettent d'inclure un autre fichier modèle dans un modèle. Très utile si vous voulez inclure un menu, un haut de page ou un bas de page, par exemple, ou pour mieux diviser un fichier trop large. 

### Déclaration
Dans votre code PHP, vous devriez appeler la méthode ```addToTag``` ou ```addToTags```. La première ajoute 1 tag. L'autre ajoute plusieurs tags. Voir la documentation de ```Template```.   
```
$template = new Template("index.php");
$template_footer = new Template("page_footer.tpl"); // Template du footer
$template->addToTag("page_footer", $template_footer);
``` 
Il faut en effet passer un objet ```Template``` valide ou une chaîne de caractère valide provenant de ```Template->render()```. 

### Utilisation
Dans un fichier modèle HTML, vous pouvez inclure un tag grâce à ```<!-- TAG tag_name -->```. Remplacez ```tag_name``` par le nom choisi dans PHP.  
```
<div class="content">...</div>
<!-- TAG page_footer --> 
```
### Note
Un tag peut être déclarer plusieurs fois dans le modèle HTML sans problème, et le même code exact sera afficher à cet autre endroit.

## Utilisation d'un commentaire
Vous pouvez utiliser des commentaires dans les templates. Les commentaires classiques HTML demeureront. Toutefois, les commentaires dénoté sous la forme ```<!-// mon commentaire -->``` seront retiré avant le rendu HTML. 