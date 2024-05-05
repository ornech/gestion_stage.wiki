**Role**  
Le router.php joue un rôle centrale dans la gestion des requêtes entrantes et le routage vers les différentes vues et fonctionnalités de l'application.


**Principe**  
La fonction ```router``` est responsable du mécanisme de routage de l'application. C'est à dire qu'elle redirige l'utilisateur vers les fichiers PHP appropriés en fonction des paramètres reçus dans l'URL. Ce mécanisme permet de contrôler quelle vue ou quelle fonctionnalité doit être affichée.  

**Extrait simplifié**  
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

5) Après la fonction ```router```, la variable ```$page``` est définie à partir de l'opérateur ternaire ```?``` afin de vérifier si ```$_GET['page']``` à été reçu.
> Note: Un opérateur ternaire ```?``` permet de réaliser une opération d'assignation conditionnelle en une seule ligne:
> Si la condition avant le ```?``` est vraie, l'expression juste après le ```?``` est utilisée comme résultat ; sinon, l'expression après les ```:``` sera utilisée comme résultat.
> Cele evite de faire un if(...){..}else{...}


Si c'est le cas, $page est défini à $_GET['page']; sinon, il est défini à 'accueil'. Cela signifie que la page à afficher est déterminée par le paramètre 'page' dans la chaîne de requête URL. Si aucun paramètre 'page' n'est fourni, la page par défaut sera 'accueil'.

6) Enfin, la fonction ```router``` est appelée avec ```$page``` et $conn comme arguments. Cela affichera la page appropriée en fonction de la valeur du paramètre 'page' de l'URL.

> **Exemple1** : monserveur.local/router.php?page=recherche  
> **Exemple2** : monserveur.local/router.php?page=profil  
> **Exemple3** : monserveur.local/router.php?page=fiche_entreprise

**Les différents ```case```**  
Notez qu'un case peut receptionner d'autre paramètre. 

```php
    case 'fiche_entreprise':
      include_once 'model/Entreprise.php';
      // Instancier le modèle Entreprise
      $entrepriseModel = new Entreprise($conn);
      // Récupérer l'ID de l'entreprise depuis l'URL
      $idEntreprise = isset($_GET['idEntreprise']) ? $_GET['idEntreprise'] : null;
      // Charger les détails de l'entreprise en fonction de l'ID
      $ficheEntreprise = $entrepriseModel->read_fiche($idEntreprise);
      // Inclure la vue pour afficher les détails de l'entreprise
      include 'vues/vue_fiche_entreprises.php';
      break;
```
Ce cas permet de récupérer un second paramètre ```idEntreprise```  via l'URL  
> Voici l'url qui permet de récupérer les détails de l'entreprise qui possède l'id 1  
> monserveur.local/router.php?page=fiche_entreprise&**idEntreprise=1**  


**Autres parties du code dommenté**  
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

