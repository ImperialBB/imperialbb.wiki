Lorsque vous créez une requête SQL, faites-là normalement, exemple:  
  
```"SELECT * FROM _PREFIX_users"```  
  
```_PREFIX_``` sera remplacé par l'objet Database.  

## Utilisation objet Database
Par défaut, lorsque vous incluez _/includes/common.php_, vous avez déjà l'objet d'instancié et d'utilisable. Il se nomme **$db2**.   
  
### Executer une requête
```$db2->query("SELECT * FROM _PREFIX_users WHERE id=:uid", array(":uid" => $variable_avec_id));```  
Le second paramètre de _query()_ prend un tableau associatif en paramètre, où **$key** correspond au marqueur à remplacer et sécuriser (anti-injection SQL).   

### Récupérer des informations de la requête
```$tableau_assoc = $db2->fetch();```  
Dans cet exemple, la variable **$tableau_assoc** obtiendra un tableau associatif des valeurs obtenu de la requête. **$key** correspond au nom de la colonne dans la base de donnée (ou spécifié dans la requête).   
  
```echo $tableau_assoc['username'];```  
  
Afficherait la valeur du champ _username_ dans la base de donnée, de la table _users_.  

### Besoin d'une seconde requête, en conservant la première...
Si vous avez besoin de créer une seconde requête, tout en conservant la première, vous pouvez utiliser le PDOStatement qui retourne de ```$db2->query()```, même si ce n'est pas recommandé. Consultez l'équipe avant de procéder. 

  
  
  
Rédigé par MrTryHard le 27 janvier 2015 à 15h42