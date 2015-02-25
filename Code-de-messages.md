Voir _./includes/constants.php_  
[Admin:Users](#adminusers)  
[Admin:Usergroups](#adminusergroups)  
[Admin:Templates](#admintemplates)  
[Admin:Smilies](#adminsmilies)  
[Admin:Ranks](#adminranks)  
[Admin:Language](#adminlanguage)  
[Admin:Forums](#adminforums)  
[Public:Topic](#publictopic)  
[Public:Profile](#publicprofile)  
[Public:Login](#publiclogin)  
[Public:Register](#publicregister)  
[Public:Posting](#publicposting)  
[Public:PM](#publicpm)  
[Public:Misc](#misc)  
[Portal](#portal)  

## Admin:users

* **ERR_CODE_USERNAME_NOT_SET**  
Erreur lorsque le nom d'utilisateur envoyé ```$_POST``` est ```null``` ou ```trim($_POST['username']) == ""```. 
  
* **ERR_CODE_USER_NOT_FOUND**  
Erreur lorsque l'utilisateur n'est pas trouvé ```User::findUser($id_or_username) == null```. 
  
* **ERR_CODE_USER_CANT_UPDATE**  
Erreur lorsque l'utilisateur ne peut être mis-à-jour dans la base de données.
  
* **ERR_CODE_USER_CANT_DELETE**  
Erreur lorsqu'un utilisateur ne peut être supprimé.
  
* **ERR_CODE_USER_UPDATE_SUCCESS**  
Code lorsque la mise-à-jour d'un utilisateur a été réussie. 
  
* **ERR_CODE_USER_DELETE_SUCCESS**  
Code lorsque la suppression d'un utilisateur a été réussie.
  
* **ERR_CODE_USER_PASS_MISMATCH**  
Code lorsque les deux champs du nouveau mot de passe ne concordent pas. 
  
## Admin:usergroups
* **ERR_CODE_USERGROUP_NOT_FOUND**  
Code lorsque le usergroup envoyé n'est pas trouvé.
  
* **ERR_CODE_USERGROUP_UPDATE_SUCCESS**  
Code lorsque le usergroup a été mise à jour avec succès. 
  
* **ERR_CODE_USERGROUP_CANT_UPDATE**  
Code lorsque le usergroup n'a pas réussi à être mis à jour.
  
* **ERR_CODE_USERGROUP_CREATE_SUCCESS**  
Code lorsque le usergroup a été créé avec succès.
  
* **ERR_CODE_USERGROUP_CANT_CREATE**  
Code lorsque le usergroup n'a pas pu être créé.
  
* **ERR_CODE_USERGROUP_DELETE_SUCCESS**  
Code lorsque le usergroup a été supprimé avec succès.
  
* **ERR_CODE_USERGROUP_CANT_DELETE**  
Code lorsque le usergroup n'a pas réussi à être supprimé.
  
* **ERR_CODE_USERGROUP_NAME_MUSTNT_BE_EMPTY**  
Code lorsque le usergroup en création n'a pas un nom valide.
  
* **ERR_CODE_UG_PERMISSIONS_UPDATE_SUCCESS**  
Code lorsque la mise à jour des permissions d'un groupe ont réussies.
  
* **ERR_CODE_UG_PERMISSIONS_CANT_UPDATE**  
Code lorsque la mise à jour des permissions d'un groupe ont échouées.
  
## Admin:templates
* **ERR_CODE_TEMPLATE_INVALID_ID**  
Code lorsque l'ID du template est invalide.
  
* **ERR_CODE_TEMPLATE_CANT_DELETE_LAST**  
Code lorsque le template en suppression est le dernier. Signifie que cela a échoué. 
  
* **ERR_CODE_TEMPLATE_DELETE_SUCCESS**  
Code lorsque la suppression du template a réussi avec succès.
  
* **ERR_CODE_TEMPLATE_CANT_DELETE**  
Code lorsque la suppression a échoué.
  
* **ERR_CODE_TEMPLATE_NAME_CANT_EMPTY**  
Code lorsque le nom du template soumis est vide.
  
* **ERR_CODE_TEMPLATE_ADDED_SUCCESS**  
Code lorsque le template est ajouté avec succès. 
  
* **ERR_CODE_TEMPLATE_CANT_ADD**  
Code lorsque template n'a pas pu être ajouté.
  
* **ERR_CODE_TEMPLATE_FOLDER_DOESNT_EXIST**  
Code lorsque le dossier du template n'existe pas.
  
* **ERR_CODE_TEMPLATE_FOLDER_CANT_EMPTY**  
Code lorsque le dossier du template est vide.
  
* **ERR_CODE_TEMPLATE_EDIT_SUCCESS**  
Code lorsque le template a été édité avec succès. 
  
* **ERR_CODE_TEMPLATE_EDIT_FAILED**  
Code lorsque l'édition du template a échoué.
  
## Admin:smilies
* **ERR_CODE_SMILIES_CANT_ADD**  
Code lorsque le smilies n'a pas pu être ajouté.
  
* **ERR_CODE_SMILIES_INVALID_ID**  
Code lorsque le smiley a un mauvais id. 
  
* **ERR_CODE_SMILIES_DELETE_FAILED**  
Code lorsque le smiley n'a pas pu être supprimé.
  
* **ERR_CODE_SMILIES_DELETE_SUCCESS**  
Code lorsque le smiley a été supprimé avec succès. 
  
* **ERR_CODE_SMILIES_ADD_SUCCESS**  
Code lorsque le smiley a été ajouté avec succès.
  
* **ERR_CODE_SMILIES_ADD_FAILED**  
Code lorsque l'ajoute du smiley a échoué.
  
* **ERR_CODE_SMILIES_UPDATE_FAILED**  
Code lorsque la mise à jour du smiley a échouée.
  
* **ERR_CODE_SMILIES_UPDATE_SUCCESS**  
Code lorsque la mise à jour du smiley a réussie.
  
## Admin:ranks
* **ERR_CODE_RANKS_INVALIDID**  
Code lorsque l'id du rang est invalide. 
  
* **ERR_CODE_RANKS_DELETED**  
Code lorsque le rang a été supprimé. 
  
* **ERR_CODE_RANKS_DELETE_FAILED**  
Code lorsque le rang n'a pas pu être supprimé.
  
* **ERR_CODE_RANK_CREATED**  
Code lorsque le rang a été créé avec succès. 
  
* **ERR_CODE_RANKS_UPDATED**  
Code lorsque le rang a été mis à jour.
  
* **ERR_CODE_RANK_CREATE_FAIL**  
Code lorsque la création du rang a échouée.
  
* **ERR_CODE_RANKS_UPDATE_FAILED**  
Code lorsque la mise à jour du rang a échouée.
  
## Admin:language
* **ERR_CODE_ADMIN_LANGUAGE_ADDED**  
Code lorsque le langage a été ajouté.
  
* **ERR_CODE_ADMIN_INVALID_LANGUAGE_ID**  
Code lorsqu'un langage avec un identifiant invalide a été spécifié.
  
* **ERR_CODE_ADMIN_LANGUAGE_EDITED**  
Code lorsque le langage a été mis à jour avec succès.
  
* **ERR_CODE_ADMIN_LANGUAGE_CANNOT_DELETE_LAST**  
Code lorsque le langage en suppression est le dernier (échec). 
  
* **ERR_CODE_ADMIN_LANGUAGE_DELETED**  
Code lorsque le langage a été supprimé avec succès. 
  
## Admin:forums
* **ERR_CODE_FORUM_CREATED**  
Code lorsque le forum a été créé.
  
* **ERR_CODE_CATEGORY_NO_NAME_SET**  
Code lorsque le nom de la catégorie est vide. 
  
* **ERR_CODE_CATEGORY_CREATED**  
Code lorsque la catégorie a été créée avec succès. 
  
* **ERR_CODE_CATEGORY_UPDATED**  
Code lorsque la catégorie a été mis à jour avec succès.
  
* **ERR_CODE_CATEGORY_INVALID_ID**  
Code lorsque l'identifiant de catégorie est invalide.
  
* **ERR_CODE_FORUM_NO_NAME_SET**  
Code lorsque le nom du forum est vide. 
  
* **ERR_CODE_FORUM_UPDATED**  
Code lorsque le forum a été mis à jour avec succès. 
  
* **ERR_CODE_FORUM_DELETED**  
Code lorsque le forum a été supprimé avec succès. 
  
* **ERR_CODE_CATEGORY_DELETED**  
Code lorsque la catégorie a été supprimée avec succès.
  
## Public:topic
* **ERR_CODE_NO_TOPIC_ID_SPECIFIED**  
Code lorsque l'identifiant du sujet n'a pas été spécifié.
  
* **ERR_CODE_VOTE_ALREADY_CASTED**  
Code lorsque l'utilisateur a déjà voté. 
  
* **ERR_CODE_INVALID_VOTE_ID**  
Code lorsque l'identifiant du vote est invalide.
  
* **ERR_CODE_VOTE_CASTED_SUCCESS**  
Code lorsque le vote a été effectué avec succès. 
  
* **ERR_CODE_NEED_READ_PERMISSIONS**  
Code lorsque l'utilisateur n'a pas la permission de lire le sujet. 
  
* **ERR_CODE_INVALID_TOPIC_ID**  
Code lorsque l'identifiant du sujet est invalide.
  
* **ERR_CODE_INVALID_PERMISSION_MOD**  
Code lorsque l'utilisateur n'a pas les permissions de modérateur.
  
* **ERR_CODE_TOPIC_DELETE_SUCCESS**  
Code lorsque le sujet a été supprimé avec succès.
  
* **ERR_CODE_INVALID_POST_ID**  
Code lorsque l'identifiant du message est invalide.
  
* **ERR_CODE_TOPIC_CANT_DELETE_LAST_MSG**  
Code lorsque le message est le dernier du sujet (échec de suppression). 
  
* **ERR_CODE_LAST_POST_IN_FORUM**  
Code lorsque le message est le dernier dans le forum (échec de suppression).
  
* **ERR_CODE_POST_DELETE_SUCCESS**  
Code lorsque le message a été supprimé avec succès. 
  
* **ERR_CODE_INVALID_FORUM_ID**  
Code lorsque l'identifiant du forum est invalide.
  
* **ERR_CODE_TOPIC_MOVE_SUCCESS**  
Code lorsque le sujet a été déplacé avec succès.
  
* **ERR_CODE_TOPIC_LOCK_SUCCESS**  
Code lorsque le sujet a été verrouillé avec succès. 
  
* **ERR_CODE_TOPIC_UNLOCK_SUCCESS**  
Code lorsque le sujet a été déverrouiller avec succès. 
  
* **ERR_CODE_TOPIC_INVALID_TYPE**  
Code lorsque le type de sujet est invalide. 
  
* **ERR_CODE_TOPIC_TYPE_CHANGE_SUCCESS**  
Code lorsque le type de sujet a été changé avec succès.
  
## Public:profile
* **ERR_CODE_PROFILE_CANT_CHANGE_AVATAR**  
Code lorsque l'utilisateur ne peut changer l'avatar. 
 
* **ERR_CODE_PROFILE_UPDATE_SUCCESS**  
Code lorsque le profil la été mis à jour avec succès. 
  
* **ERR_CODE_INVALID_USER_ID**  
Code lorsque l'identifiant utilisateur est invalide. 
  
* **ERR_CODE_ACCOUNT_DELETED_SUCCESS**  
Code lorsque le compte a été supprimé avec succès. 
  
* **ERR_CODE_INVALID_TOKEN_ID**  
Code lorsque la token spécifiée est invalide. 
  
* **ERR_CODE_DELETION_CHECK_MAIL**  
Code lorsque l'utilisateur doit regarder ses mails. 
  
* **ERR_CODE_INVALID_PERMISSION_READ**  
Code lorsque l'utilisateur n'a pas les permissions de lecture.
  
## Public:login
* **ERR_CODE_LOGIN_ACTIVATION_ERROR**  
Code lorsque l'activation de l'utilisateur a échoué. 
  
* **ERR_CODE_LOGIN_ACTIVATION_SUCCESS**  
Code lorsque l'activation est réussie.
  
* **ERR_CODE_LOGIN_ALREADY_ACTIVATED**  
Code lorsque le compte a déjà été activé. 
  
* **ERR_CODE_LOGIN_RESET_PASSWORD_ERROR**  
Code lorsque la réinitialisation du mot de passe a rencontré un problème.
  
* **ERR_CODE_LOGIN_RESET_PASSWORD_SUCCESS**  
Code lorsque la réinitialisation du mot de passe a été effectuée aavec succès.
  
* **ERR_CODE_LOGIN_RESET_PASSWORD_INVALID_ID**  
Code lorsque l'identifiant de la réinialisation du mot de passe est invalide.
  
* **ERR_CODE_LOGIN_SUCCESS**  
Code lorsque la connexion est effectuée.
  
* **ERR_CODE_LOGIN_INVALID_ID**  
Code lorsque la connexion a échouée.
  
* **ERR_CODE_LOGIN_ALREADY_LOGGED_IN**  
Code lorsque l'utilisateur est déjà connecté. 
  
* **ERR_CODE_LOGGED_OUT**  
Code lorsque l'utilisateurs'est déconnecté avec succès. 
  
## Public:register
* **ERR_CODE_ACCOUNT_ALREADY_ACTIVATED**  
Code lorsque le compte est déjà activé.
  
* **ERR_CODE_INVALID_ACTIVATION_KEY**  
Code lorsque la clef d'activation est invalide.
  
* **ERR_CODE_ACTIVATION_SUCCESS**  
Code lorsque l'activation a été réussie.
  
* **ERR_CODE_ACTIVATE_ACCOUNT**  
Code lorsque le compte nécessite l'activation.
  
* **ERR_CODE_ACCOUNT_CREATED**  
Code lorsque le compte est créé.
  
## Public:posting
* **ERR_CODE_MESSAGE_POSTED_SUCCESS**  
Code lorsque le message a été posté avec succès. 
  
* **ERR_CODE_TOPIC_IS_CLOSED**  
Code lorsque le sujet est verrouillé et ne peut recevoir de nouveaux messages.
  
* **ERR_CODE_USER_CANT_EDIT_POST**  
Code lorsque l'utilisateur ne peut éditer le message.
  
* **ERR_CODE_POST_EDITED_SUCCESS**  
Code lorsque le message a été édité avec succès. 
  
* **ERR_CODE_TOPIC_CANT_SELECT_LAST_MSG**  
Code lorsque le message sélectionné est le dernier (échec).
  
## Public:pm
* **ERR_CODE_PM_SENT**  
Code lorsque le message privé est envoyé avec succès.
  
* **ERR_CODE_EMAIL_SENT**  
Code lorsque le email a été envoyé avec succès.
  
* **ERR_CODE_INVALID_ACTION**  
Code lorsque l'action est invalide. 
  
* **ERR_CODE_INVALID_PM_ID**  
Code lorsque l'identifiant du message privé est invalide.  
  
* **ERR_CODE_PM_DELETED**  
Code lorsque le message privé est supprimé avec succès. 
  
* **ERR_CODE_PM_EDITED**  
Code lorsque le message privé a été édité avec succès.

## Misc  
* **ERR_CODE_UNABLE_FIND_USER_INFORMATIONS**  
Code lorsque les informations utilisateur n'ont pas pu être trouvées.
  
* **ERR_CODE_THE_BIG_BASTARD_SAYS_YOURE_BANNED_GET_OUT_PLEASE**  
Code lorsque l'utilisateur est banni.
  
* **ERR_CODE_BOARD_OFFLINE**  
Code lorsque le forum est hors-ligne.
  
* **ERR_CODE_UNABLE_SEND_MAIL**  
Code lorsque l'envoi d'un email a échoué.
  
* **ERR_CODE_ACCOUNT_CLOSED**  
Code lorsque le compte est fermé.
  
* **ERR_CODE_INVALID_REQUEST**  
Code lorsque la requête est invalide. Appelé par la classe [CSRF](https://github.com/CegepSTH/imperialbb/wiki/Classe-CSRF).
  
* **ERR_CODE_ACC_DELETE_NO_REASON_PROVIDED**  
Code lorsqu'aucune raison de suppression n'a pas été fournie.
  
* **ERR_CODE_DELETION_PM_SENT**  
Code lorsque la suppression du message privé a réussie.
  
* **ERR_CODE_COULDNT_DELETE_ACCOUNT**  
Code lorsque le compte n'a pas pu être supprimé.

## Portal
* **ERR_CODE_NEWS_NOT_FOUND**  
Code lorsque la nouvelle na pas été trouvée.
  
* **ERR_CODE_NEWS_ALL_FIELDS_REQUIRED**  
Code lorsque les champs d'une nouvelle ne sont pas remplie (admin). 
  
* **ERR_CODE_NEWS_INSERT_SUCCESS**  
Code lorsque la création de la nouvelle a réussie.
  
* **ERR_CODE_NEWS_INSERT_FAILED**  
Code lorsque la création de la nouvelle a échouée.
  
* **ERR_CODE_NEWS_UPDATE_FAILED**  
Code lorsque la mise à jour de la nouvelle a échouée.
  
* **ERR_CODE_NEWS_UPDATE_SUCCESS**  
Code lorsque la nouvelle a été mise à jour avec succès.
  
* **ERR_CODE_INVALID_NEWS_ID**  
Code lorsque l'identifiant de la nouvelle est invalide.
  
* **ERR_CODE_NEWS_DELETE_FAILED**  
Code lorsque la suppression de la nouvelle a échouée.
  
* **ERR_CODE_NEWS_DELETE_SUCCESS**  
Code lorsque la suppression de la nouvelle a réussie.
  