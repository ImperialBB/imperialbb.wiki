# User
./models/user.php

## User::__construct(_$id_, _$username_, _$mail_)
Constructeur d'un modèle d'un utilisateur.  
Il faut ensuite utiliser les méthodes get/set pour assigner les autres champs. 

## private User::init() 
Initie l'objet. Appelé par constructeur.

## **static** _User_ User::findUser(_$id_username)
* **_$id_username_** Identificateur ou nom d'utilisateur à trouver (chaîne de caractère ou nombre acceptés).
* **_return_** Retourne un objet User si succès, sinon retourne null.

### Note
* _Cette fonction est **statique**_
* Depuis le commit _c4aacd3_ , le dernier user est sauvegardé en mémoire. Si le même user est requis immédiatement après, il sera immédiatement sans requête SQL.

## **static** _array[id=>username]_ User::findUsersIds(_$n_count_, _$n_start = 0_)
Cette fonction récupère les utilisateurs sous forme d'un tableau associatif ```$id => $username```. 
* **$n_count** Nombre d'utilisateurs à retourner. Doit être entier numérique.
* **$n_start** Début de la liste. Doit être entier numérique.
* **returns** Retourne un tableau associatif sous forme ```$id => $username``` si succès. Sinon un tableau vide.

## _int_ User::getId()
* **_return_** Entier représentant l'id utlisateur.

## _string_ User::getUsername() 
* **_return_** Chaîne de charactère représentant le username de l'utilisateur.

## _string_ User::setUsername(_$username_)
* **_$username_** Nouveau nom d'utilisateur (chaîne de caractère)
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur. 

## _string_ User::getEmail()
* **_return_** Retourne une chaîne de caractère représentant l'adresse e-mail de l'utilisateur.

## _string_ User::setEmail(_$mail_)
* **_$mail_** Adresse e-mail de l'utilisateur sous forme d'une chaîne de caractère.
* **_return_** Void si aucune erreur. Sinon, retourne un message d'erreur.

## _int_ User::getDateJoined() 
* **_return_** Retourne la date où l'utilisateur s'est inscrit.

## _string_ User::setDateJoined(_$date_)
* **_$date_** Date où l'utilisateur a joint. 
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getLastVisit()
* **_return_** Retourne la date de la dernière visite de l'utilisateur

## _string_ User::setLastVisit(_$date_)
* **_$date_** Dernière date de visite de l'utilisateur.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getLevel()
* **_return_** Retourne le niveau d'autorisation de l'utilisateur.

## _string_ User::setLevel(_$level_)
* **_$level_** Niveau d'autorisation, tinyint(5). 
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getUsergroupId() 
* **_return_** Retourne l'id du usergroup dans lequel l'utilisateur est inscrit.

## _string_ User::setUsergroupId(_$id_)
* **_$id_** Identificateur du group utilisateur, sous forme d'un nombre entier (int(8))
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::getSignature() 
* **_return_** Retourne la signature de l'utilisateur.

## _string_ User::setSignature(_$signature_)
* **_$signature_** Nouvelle signature sous forme de chaîne de caractères. 
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getRankId()
* **_return_** Retourne l'identificateur du rang de l'utilisateur sous forme d'un nombre entier 8bits. 

## _string_ User::setRankId(_$id_)
* **_$id_** Identificateur du nouveau rang sous forme d'un entier 8bits. 
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _array(string)_ User::getMessengers() 
* **_return_** Retourne un array de string de type dictionnaire key=>value des logiciels de messageries.  
### Exemple
["aim"] = "102303",  
["msn"] = "alex@msn.ca"  

## _string_ User::setMessengers(_$ims_)
* **_$ims_** Array de string de type dictionnaire key=>value des messageries. (voir _getMessengers()_)
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

### Note
_Vous pouvez passer un array imcomplet (ex. seulement ["msn"] => "alex@msn.ca") puisque la fonction fait la vérification et s'adaptera._  

## _bool_ User::getEmailOnPm()
* **_return_** True si l'utilisateur souhaite un e-mail lorsqu'il reçoit un message privé, false autrement.

## _string_ User::setEmailOnPm(_$val_) 
* **_$val_** Valeur booléenne ou nombre entier représentant un booléen (MAGIE) qui définit si l'utilisateur doit recevoir (true) ou non (false) un e-mail lors de la réception d'un message privé.  
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getTemplateId()
* **_return_** Nombre entier représentant l'identifiant du thème choisi par l'utilisateur.

## _string_ User::setTemplateId(_$id_)
* **_$id_** Id du nouveau thème à l'utilisateur. Doit être un nombre entier valide.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getLanguageId() 
* **_return_** Retourne l'id du langage de l'utilisateur.

## _string_ User::setLanguageId(_$id_)
* **_$id_** Identificateur du nouveau langage de l'utilisateur sous forme de nombre entier.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _char(3)_ User::getTimezone()
* **_return_** Timezone de l'utilisateur, sous forme de 3 caractères (char(3))

## _string_ User::setTimezone(_$timezone_)
* **_$timezone_** Nouveau timezone de l'utilisateur.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _int_ User::getPostsCount() **NON_FIABLE v2.3.1**
* **_return_** Retourne le nombre de postes de l'utilisateur sous forme d'un nombre entier.

## _string_ User::setPostsCount(_$count_) 
* **_$count_** Nombre de postes à assigner, sous forme d'entier (int). 
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::getActivationKey()
* **_return_** Retourne la clef d'activation du compte, sous forme de chaîne de caractères.

## _void_ User::setActivationKey()
Crée une nouvelle clef d'activation pour l'utilisateur. 

### Note
_La clef n'est pas sauvegardée tant et aussi longtemps que la méthode update() n'est pas appelée._

## _string_ User::getLocation()
* **_return_** Retourne la location de l'utilisateur (ex. Canada) sous forme de chaîne de caractère.

## _string_ User::setLocation(_$location_)
* **_$location_** Nouvelle location de l'utilisateur, sous forme de chaîne d'une limite de 225 caractères.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::getWebsite()
* **_return_** Retourne le site web de l'utilisateur sous forme de chaîne de caractère.

## _string_ User::setWebsite(_$website_)
* **_$website_** Nouveau site web de l'utilisateur, sous forme de chaîne d'une limite de 225 caractères.

## _int_ User::getAvatarType()
* **_return_** Retourne l'identifiant du type d'avatar de l'utilisateur sous forme de nombre entier 8bits.

## _string_ User::setAvatarType(_$type_)
* **_$type_** Nouveau type d'avatar de l'utilisateur sous forme d'un nombre 8 bits entier.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::getAvatarLocation()
* **_return_** Retourne la location de l'avatar de l'utilisateur sous forme d'une chaîne de caractère.

## _string_ User::setAvatarLocation(_$location_)
* **_$location_** Location de l'avatar sous forme de chaîne de caractères d'une limite de 75 caractères.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::getAvatarDimensions()
* **_return_** Dimension de l'avatar sous la forme LxH, en chaîne de caractères.

## _string_ User::setAvatarDimensions(_$dimensions_)
* **_$dimensions_** Nouvelles dimensions de l'avatar, sous forme de chaîne de caractères d'une limite de 11 caractères.

## _string_ User::getBirthday()
* **_return_** Journée d'anniversaire du membre, sous format aaaa-mm-jj, en chaîne de caractères.

## _string_ User::setBirthday(_$bday_)
* **_$bday_** Nouvelle date d'anniversaire de l'utilisateur sous la forme aaaa-mm-jj, en chaîne de caractères. Limite de 50 caractères (nous savons).
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

## _string_ User::setPassword(_$password_)
* **_$password_** Chaîne de caractère représentant le mot de passe.
* **_return_** Void si aucune erreur. Sinon retourne un message d'erreur.

### Note
_Cette fonction hash immédiatement le mot de passe et la version non-hashée ne peut être récupérée.  
Le mot de passe ne sera pas changer dans la base de donnée tant et aussi longtemps que updatePassword() ne sera pas appelée._

## _bool_ User::update()
Met à jour les informations de l'utilisateur dans la base de donnée (sauvegarde). Si l'utilisateur est nouveau, ou avec un _user_id_ correspondant à -1 (nouvel utilisateur), la fonction _update()_ insérera l'utilisateur dans la base de donnée et mettera à jour l'id automatiquement. 
  
* **_return_** True si succès, false autrement.

### Note
_Le mot de passe n'est pas changé tant et aussi longtemps que _updatePassword()_ n'est pas appelé._

## _bool_ User::updatePassword()
Met à jour le mot de passe dans la base de données.  
* **_return_** Retourne true si succès, false autrement.

## _bool_ User::insert() [**private**]
Appelée par _update()_. Ne doit pas être accessible publiquement. Insère l'utilisateur dans la base de données.
  
* **_return_** Retourne true si succès, false autrement.

## static _bool_ User::check(_$username_, _$password_)
Vérifie si les identifiants sont valides.  
* **$username** Nom d'utilisateur
* **$password** Mot de passe non-crypté
* **_return__** True si succès, false autrement. Si une erreur survient, retourne un message d'erreur (string).

## static _int_ User::activate(_$user_id_, _$key_) 
Active l'utilisateur avec le id donné.
* **$user_id** Id de l'utilisateur. Doit être un int. 
* **$key** Clef d'activation (string)
* **returns** 
  * 0 ; L'utilisateur est activé
  * 1 ; L'utilisateur est déjà activé
  * 3 ; Mauvaise clef d'activation
  * 4 ; Paramètres erronés
  * Message d'erreur lorsqu'il y a une erreur

## static _string_ User::delete(_$id_username_)
Supprime l'utilisateur spécifié. Introduit avec le commit ```1ce7949```. 
* **$id_username** Id (int) ou username (string) de l'utilisateur à supprimer. 
* **returns** True (boolean) si succès. Sinon message d'erreur.