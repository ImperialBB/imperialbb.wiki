# Session
./includes/sessions.php

La classe sert à gérer les sessions utilisateur et invité.  
Elle gère aussi la date de dernière visite et les logins persistents pour les membres. 

## PERSISTENT_LOGIN_COOKIE_KEY
Constante indiquant le nom du cookie stockant le jeton de login persistent.

## private static void Session::createNew(_$user_id_)  
Crée une nouvelle session pour l'id de l'utilisateur dans la base de données.  

Le user id -1 est le id des invités.
 * _**$user_id**_ L'id de l'utilisateur dont qu'il faut créer une session.

## private static void Session::delete(_$session_id_)  
Efface la session spécifiée de la base de données.
 * _**$session_id**_ L'id de session à effacer.

## public static void Session::refresh(_$session_id_, _$new_user_id_)  
Rafraîchit la session spécifiée avec un nouvel id d'utilisateur.

Prévient les attaques par fixation de session.
La fonction refresh ou refreshCurrent doit être appelée quand le niveau de l’utilisateur
change pour prévenir ce type d'attaque.

 * _**$session_id**_ L'id de session à effacer.  
 * _**$new_user_id**_ Le id du nouvel utilisateur.

## public static void Session::refreshCurrent(_$new_user_id_)  
Rafraîchit la session courante avec un nouvel id d'utilisateur.

Prévient les attaques par fixation de session.
La fonction refresh ou refreshCurrent doit être appelée quand le niveau de l’utilisateur
change pour prévenir ce type d'attaque.  
 * _**$new_user_id**_ Le id du nouvel utilisateur.

## public static void Session::updateSessionTime(_$new_user_id_)  
Rafraîchit le temps de la dernière action de la session spécifiée.

Sert pour les statistiques des visiteurs en ligne.  
 * _**$new_user_id**_ Le id de la session.

## public static void Session::updateCurrentSessionTime()  
Rafraîchit le temps de la dernière action de la session courante.

Sert pour les statistiques des visiteurs en ligne.  


## public static void Session::start()  
Démarre le système de session de PHP, continuant un login persistent si disponible.

Cette fonction s'assure que le id de session est crée par le système de sessions de PHP et qu'il n'est pas contrôlé par un utilisateur malicieux. 
Si une session, spécifiée par les cookies, n'existe pas, une tentative de continuer un login persistent est fait, sinon une session en tant qu'invité est ouverte.

## public static void Session::persistLogin(_$user_id_, _$persistance_duration_)  
Persiste un login d'un utilisateur à travers les sessions de PHP et du navigateur.

La persistance est implémenté avec un jeton dans un cookie.

 * _**$user_id**_ L'id de l'utilisateur.  
 * _**$persistance_duration**_ La durée de la persistance, en secondes.

## private static void Session::refreshPersistentLogin(_$absolute_expiration_time_)  
Rafraîchit le jeton pour un login persistent. 

Le jeton du login persistent devrait être rafraîchi à chaque fois qu'il est utilisé (quand la méthode start() continue un login persistent) pour éviter la réutilisation des jetons.

 * _**$absolute_expiration_time**_ Le moment de l'expiration, en secondes.

## public static boolean Session::continuePersistentLogin()  
Continue un login persistent.
 * _**return**_ Si un login persistent a été continué.

## private static void Session::deletePersistentLogin(_$token_)  
Efface le jeton de persistance de login spécifié.

Efface aussi le cookie contenant le jeton.  
Appelé lors de la déconnexion pour effacer la persistance.

 * _**$token**_ Le jeton du login persistent à effacer.

## public static void Session::logout()  
Déconnecte le compte de la session courante.

Cette fonction change le id de l'utilisateur à celui des invités (-1) et efface le login persistent s'il est présent.

## public static void Session::updateLastVisitTime()  
Met à jour la date de dernière visite du membre courant.

N'a pas d'effet sur les invités.  
Utilisé pour l'indicateur "en ligne" sur le profil de l'utilisateur et pour la liste des utilisateurs en ligne dans les dernières 24 heures.






