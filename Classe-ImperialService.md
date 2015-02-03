# ImperialService 
_./api/imperial_service.php_  
  
:red_circle: **Non implémenté**   
  
Cette classe correspond à des fonctions d'un service web. Elle effectue des opérations simples ```INSERT```, ```UPDATE``` ou ```SELECT```. Cette classe est volontairement limitée à certaines fonctionnalitées. 

## public static createCategory(array _$infos_) 
Crée une catégorie avec les informations donnés.  
* **$infos** Tableau associatif d'un niveau représentant une catégorie.  

### Format d'entré 
Format du tableau  
```
( 
  "cat_name" => valeur (string),  
  "cat_orderby" => valeur (int(8))
)
```

## public static createForum(array _$infos_) 
Crée une catégorie avec les informations donnés.  
* **$infos** Tableau associatif d'un niveau représentant un forum. 

### Format d'entré 
Format du tableau.  
Notez que que l'élément ```forum_redirect_url``` a trois possibilité de valeurs: 
* "NULL" : Remplacé par ```null```
* ```null``` : Aucune redirection (normal)
* string(100) : Chaîne de 100 caractères. Adresse de redirection du forum.
```
( 
  "forum_name" => valeur (string), 
  "forum_orderby" => valeur (int(8)), 
  "forum_desc" => valeur (string),
  "forum_type" => valeur (char(3)),
  "forum_cat_id" => valeur (int(11)),
  "forum_read" => valeur (int(1)), 
  "forum_reply" => valeur (int(1)),
  "forum_post" => valeur (int(1)), 
  "forum_poll" => valeur (int(1)), 
  "forum_create_poll" => valeur (int(1)), 
  "forum_mod" => valeur (int(1)), 
  "forum_redirect_url" => valeur {"NULL" | null | string(100)}
)
```

