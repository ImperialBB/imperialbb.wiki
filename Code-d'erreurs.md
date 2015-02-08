## Administration
* **ERR_CODE_USERNAME_NOT_SET**  
Erreur lorsque le nom d'utilisateur envoyé ```$_POST``` est ```null``` ou ```trim($_POST['username']) == ""```. 
  
* **ERR_CODE_USER_NOT_FOUND**  
Erreur lorsque l'utilisateur n'est pas trouvé ```User::findUser($id_or_username) == null```. 
  
* **ERR_CODE_USER_CANT_UPDATE**  
Erreur lorsque l'utilisateur ne peut être mis-à-jour dans la base de données.