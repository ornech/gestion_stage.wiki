**Role**  
Le router.php joue un rôle centrale dans la gestion des requêtes entrantes et le routage vers les différentes vues et fonctionnalités de l'application.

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

