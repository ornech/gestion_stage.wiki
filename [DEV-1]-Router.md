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

  // Récupération de la variable la page 
  $page = isset($_GET['page']) ? $_GET['page'] : 'accueil';

  // Appel de la fonction de routage pour afficher la fonctionnalité en question
  router($page, $conn); 
```
1) La fonction ```router``` prend deux paramètres : ```$page``` et ```$conn```. ```$page``` est censé être le nom de la page à afficher, et $conn est l'objet de connexion à la base de données.

2) À l'intérieur de la fonction ```router```, une instruction ```switch``` est utilisée pour déterminer quelle page afficher en fonction de la valeur de ```$page```.

3) Si ```$page``` est égale à 'accueil', le fichier 'vues/accueil.php' est inclus.

4) Si ```$page``` contient une valeur non définit par un ```case```, le fichier 'vues/vue_erreur.php' sera inclus.  

5) Après la fonction ```router```, la variable ```$page``` est définie à partir de l'opérateur ternaire ```?``` . Il permet de vérifier si ```$_GET['page']``` à été reçu et d'assigner une valeur différente à $page si ce n'est pas le cas.
> Note: Un opérateur ternaire ```?``` permet de réaliser une opération d'assignation conditionnelle en une seule ligne:  
> Si la condition avant le ```?``` est vraie, la donnée juste après le ``` ? ``` sera assignée à la variable sinon, la donnée après les ``` : ``` sera utilisée comme valeur à assigner à la variable.  
> Cela evite de sucharger le code avec des if(...){..}else{...} à répétition.

Donc pour cet exemple si une valeur est définit dans la super-globale ```$_GET['page']```, elle sera assignée à ```$page``` ; sinon, ```$page``` prendra la valeur ```accueil```. Cela signifie que le code afficher est déterminé par la valeur contenu dans le paramètre 'page' reçu depuis l'URL. 

6) Enfin, la fonction ```router``` est appelée avec ```$page``` et ```$conn``` en arguments. 
 - ```$page```, pour afficher la fonctionnalité appropriée 
 - ```$conn```, l'objet qui établit une connexion avec la base de données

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
Ce cas permet de récupérer un second paramètre ```idEntreprise```  via l'URL  et de le transmettre à la méthode ```read_fiche($idEntreprise)``` (**garder bien en tête ce mécanisme quand vous aborderez les modèles**).  
En somme l'url qui permet de prendre en charge la fonctionnalité qui affiche les détails d'une 'entreprise et de lui transmettant un paramètre suplémentaire ```idEntreprise``` aurait cette forme:  
monserveur.local/router.php?page=fiche_entreprise&**idEntreprise=1**  

> Retenez ici que la valeur du paramètre ```idEntreprise``` reçu par l'url est réutilisé dans l'instanciation ```$ficheEntreprise = $entrepriseModel->read_fiche($idEntreprise);```. Bien évidement, il y aura (dans le modèle) une fonction qui génèrera une requête SQL avec ce paramètre pour que cela fonctionne.



**Autres parties du code commenté**  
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

