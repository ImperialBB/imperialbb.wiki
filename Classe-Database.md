# Database
## Fonctions 
[**public** __construct($database, $prefix)](#database__constructdatabase)  
[**public** __destruct()](#database__destruct)  
[**public** _PDOStatement_ query($query, $values = null)](#pdostatement-databasequeryquery-values--null)  
[**public** _array?_ fetch()](#array-databasefetch)  
[**public** _Object_ fetchObject()](#object-databasefetchobject)  
[**public** _array?_ fetchAll()](#arrayarray-databasefetchall)  
[**public** _void_ freeData()](#void-databasefreedata)  
[**public** _int_ rowCount()](#int-databaserowcount)  
[**public** _int_ lastInsertId()](#int-databaselastinsertid)  
[**public** _string_ getError()](#string-databasegeterror)  

### Database::__construct(_$database_)
**_$database_** : Array de string avec les informations de connexions.  
Le constructeur initialise une connexion PDO avec les informations nécessaires:  
* _dbtype_ Type de la base de données (ex. mysql)  
* _dbhost_ Adresse du serveur SQL (typiquement: localhost)  
* _dbname_ Nom de la table de la base de données  
* _dbuser_ Utilisateur SQL  
* _dbpass_ Mot de passe de l'utilisateur SQL  

### Database::__destruct()
Vide les données (destructeur).

### **PDOStatement** Database::query(_$query_, _$values = null_)
Prépare et exécute une query en attachant les paramètres _$values_. 
* **_$query_** String représentant la query SQL.  
* **_$values_** Array de string contenant les valeurs à attacher de type _array(":marqueur" => "valeur")_. Laisser **null** si aucune valeur n'est à attacher.    
* **_return_** Retourne **PDOStatement** si l'opération réussi, **null** si ça échoue (voir _getError()_).  

### **array** Database::fetch()
* **_return_** Retourne **null** si une erreur est survenue (voir _getError()_), sinon retourne le prochain résultat (row) sous forme de array associatif.   
  
Exemple: [NOM_COLONNE_SQL] => "valeur"  

### **Object** Database::fetchObject()
* **_return_** Retourne **null** si une erreur est survenue (voir _getError()_), sinon retourne le prochain résultat (row) sous forme d'objet (PDO::OBJECT)  

### **array(array)** Database::fetchAll()
* **_return_** Retourne **null** si une erreur est survenue (voir _getError()_), sinon retourne tous les résultats sous forme d'un array d'arrays. 

### **void** Database::freeData()
Vide les résultats.

### **int** Database::rowCount()
* **_return_** Retourne le nombre de rangées affectées par la requête _query()_, sinon -1 s'il y a un erreur (voir _getError()_)

### **int** Database::lastInsertId()
* **_return_** Retourne le id de la dernière ligne insérée.   
Elle peut retourner -1 s'il n'y a pas de connexion à la base de données.

### **string** Database::getError()
* **_return_** Retourne un message indiquant la dernière erreur survenue. 