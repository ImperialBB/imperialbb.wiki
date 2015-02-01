# CSRF
./models/csrf.php  
Usage rapide: Utiliser CSRF::getHTML() pour générer le HTML pour le jeton et le placer dans le formulaire et utiliser CSRF::validate(), qui ne retourne pas si le jeton est incorrect, au début du traitement du POST pour valider.

## TOKEN_SESSION_KEY
Constante indiquant dans quel index dans la superglobale $_SESSION le jeton anti-CSRF est stocké.

## HIDDEN_FIELD_NAME
Constante indiquant quel nom est utilisée pour le champ hidden généré par getHTML() et quel index est utilisé dans la superglobale $_POST dans les fonctions de validation si un jeton n'est pas fourni.

## public static string CSRF::generateRandomBytes(_$count_)  
 * _**$count**_ Le nombre d'octets à générer.
 * _**return**_ Un buffer d’octets pseudo-aléatoire.

## private static string CSRF::generateToken()  
Génère le jeton anti-CSRF qui est le sha256 de 32 octets aléatoires sous forme de chaîne hexadécimale.   
 * _**return**_ Le jeton anti-CSRF généré.

## public static string CSRF::getToken()
Obtient ou génère le jeton anti-CSRF.  
Il est stocké dans une variable de session.
 * _**return**_ Le jeton anti-CSRF.

## public static bool CSRF::validateToken(_$tokenToValidate = null_)
 * _**$tokenToValidate**_ Le jeton à valider (optionel).  
S'il n'est pas fourni, il sera récupéré de la superglobale $_POST.  
 * _**return**_ Un booléen indiquant si le jeton est valide.

## public static void CSRF::validateTokenWithMessage(_$tokenToValidate = null_)
Valide le jeton et affiche un message d'erreur s'il n'est pas valide.  
Cette fonction ne retourne jamais si le jeton est invalide.  
 * _**$tokenToValidate**_ Le jeton à valider (optionel).  
S'il n'est pas fourni, il sera récupéré de la superglobale $_POST.  

## public static void CSRF::validate()
Un raccourci pour validateTokenWithMessage() sans paramètres.

## public static string CSRF::getHTML()
Génère le HTML sous forme de input de formulaire de type hidden contenant le jeton.
 * _**return**_ Une chaîne contenant le HTML pour le hidden du jeton.


