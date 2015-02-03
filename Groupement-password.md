# password 
_./classes/password.php_  
Fichier utilitaire contenant les fonctions utilitaires pour encrypter et vérifier les mots de passes. Utilisé actuellement pour encoder en ```BCRYPT```.  
  
La documentation originale anglaise est dans le fichier fourni. La licence est la licence MIT.
  
## PASSWORD_BCRYPT
Constante définie lorsque l'algorithme BCRYPT est implémenté.

## PASSWORD_DEFAULT
Constante définie déterminant quel algorithme est utilisé par défaut. 
* **défaut:** PASSWORD_BCRYPT

## PASSWORD_BCRYPT_DEFAULT_COST
Constante définie déterminant le coût de l'algorithme de hash. 
* **défaut:** 10 

## string password_hash(_$password_, _$algo_, array _$options = array()_) 
Hash un le mot de passe donné **$password** en fonction de l'algorithme de hash **$algo** avec les options **$options**. 
* **$password** Mot de passe à hasher. 
* **$algo** Algorithme à utiliser 
* **$options** Options à utiliser dans l'algorithme.
* **returns** Retourne le password hashé si succès, sinon retourne ```false```.

## array password_get_info(_$hash_) 
Obtient les informations du hash de mot de passe.  
* **$hash** Mot de passe hashé. 
* **returns** Tableau associatif des informations du mot de passe. 

### Format du tableau de retour
```["algo"]``` Renvoi la constante de l'algorithme utilisé.  
```["algoName"]``` Renvoi le nom de l'algorithme utilisé.  
```["options"]["cost"]``` Renvoi le coût de l'algorithme utilisé. 

## password_needs_rehash($hash, $algo, array $options = array())
## password_verify($password, $hash)
## PasswordCompat\binary::_strlen($binary_string)
## PasswordCompat\binary::_substr($binary_string, $start, $length)
## PasswordCompat\binary::check()