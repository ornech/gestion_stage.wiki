**Role**  
Le router.php joue un rôle centrale dans la gestion des requêtes entrantes et le routage vers les différentes vues et fonctionnalités de l'application.


**Principe**  
Ce code PHP définit le mécanisme de routage pour l'application

```php
function router($page, $conn) {
  switch ($page) {
    case 'accueil':
      include 'vues/accueil.php';
      break;

    default:
      include 'vues/vue_erreur.php'; // Page d'accueil par défaut
      break;
    }
  }

  // Récupérer la page demandée depuis l'URL ou d'autres paramètres de requête
  $page = isset($_GET['page']) ? $_GET['page'] : 'accueil';

  // Appeler la fonction de routage pour afficher la vue appropriée

  router($page, $conn); // Passer $conn en paramètre
```
1) La fonction ```router``` prend deux paramètres : ```$page``` et ```$conn```. ```$page``` est censé être le nom de la page à afficher, et $conn est l'objet de connexion à la base de données.

2) À l'intérieur de la fonction ```router```, une instruction ```switch``` est utilisée pour déterminer quelle page afficher en fonction de la valeur de ```$page```.

3) Si ```$page``` est égale à 'accueil', le fichier 'vues/accueil.php' est inclus. C'est la page d'accueil de l'application.

4) Si ```$page``` contient une valeur non définit par un ```case```, le fichier 'vues/vue_erreur.php' sera inclus. C'est le cas par défaut, et et une page d'erreur.

5) Après la définition de la fonction ```router```, la variable ```$page``` est définie. Elle utilise l'opérateur ternaire pour vérifier si ```$_GET['page']``` est défini. 
> Note: Un opérateur ternaire simplifie la définition d'une variable si elle est en lien avec une condition:
>
>// Exemple d'utilisation pour l'opérateur ternaire  
>$action = (empty($_POST['action'])) ? 'default' : $_POST['action'];  
>// La ligne ci-dessus est identique à la condition suivante :  
>if (empty($_POST['action'])) {  
>   $action = 'default';  
>} else {  
>   $action = $_POST['action'];  
>}  


Si c'est le cas, $page est défini à $_GET['page']; sinon, il est défini à 'accueil'. Cela signifie que la page à afficher est déterminée par le paramètre 'page' dans la chaîne de requête URL. Si aucun paramètre 'page' n'est fourni, la page par défaut sera 'accueil'.

6) Enfin, la fonction ```router``` est appelée avec ```$page``` et $conn comme arguments. Cela affichera la page appropriée en fonction de la valeur du paramètre 'page' de l'URL.

**Code dommenté**  
Démarre une nouvelle session ou reprend une session existante. 
```php
<?php
// Démarrer la session
session_start();
```

Inclut les fichiers de configuration à la connexion à la base de données et à la vérification de la session
```php
require_once 'config/auth.php';
require_once 'config/db_connection.php';
// Limitez la durée de validité de la session
$session_duration = 86400; // Durée de validité de la session en secondes (ici, 1 jour)
if (isset($_SESSION['last_activity']) && (time() - $_SESSION['last_activity']) > $session_duration) {
  // Déconnectez l'utilisateur si la session a expiré
  session_unset();
  session_destroy();
  // Redirigez l'utilisateur vers la page de connexion
  header("Location: login.php");
  exit();
}

// Mettez à jour le timestamp de dernière activité
$_SESSION['last_activity'] = time();
```
Inclue l'entête HTML qui s'appliquera à l'ensemble des pages de l'application . C'est dire les balises HTML, HEAD, META, les CCS et JS dans des balises <HEAD>

```php
include 'vues/headers.php';
```

Vérifie si la valeur de la super globale $_SESSION['statut'] est "Professeur". Une bar de navigation différente sera incluse en fonction de la réponse.
```PHP
// Affichez le contenu de la page en fonction du statut de l'utilisateur connecté
if (isset($_SESSION['statut']) && $_SESSION['statut'] === 'Professeur') {
  // Affichez le menu pour les professeurs
  include 'vues/navbar_prof.php';
  //echo "Bienvenue sur la page enseignant";
} else {
  // Affichez le menu par défaut
  include 'vues/navbar_etu.php';
  //echo "Bienvenue sur la page étudiant";
}
```

```PHP

```


```
```
```

