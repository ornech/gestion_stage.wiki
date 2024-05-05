**Rôle**
Le contrôleur agit comme un intermédiaire entre une vue et un modèle

Un contrôleur à une double focntion:
 - Ils sont utilisés pour récupérer et traiter des données en provenance d'un formulaire.
 - Ils instancient les classes présentes dans les modèles

On utilisera les controleurs comme destination d'un formulaire:
```HTML
<form action="../controller/create_user.php" method="post">
```

**Exemple commenté**
```php
<?php
// Démarre une session
session_start();

// Fichier qui vérifie si l'utilisateur est connecté
require_once '../config/auth.php';

// Inclus le fichier où la connection à la base de données est définie
require_once '../config/db_connection.php';

// Inclus le model ou la classe Profil est définie
require_once '../model/Profil.php';

// Vérifie si le formulaire a été soumis
if(isset($_POST['submit'])) {
  // Récupération des données du formulaire
  $nom = $_POST['nom'];
  $prenom = $_POST['prenom'];
  ...

  // Création de l'instance profil à partir de la classe Profil.
  // Notez que l'objet $conn a été transmis en paramètre. Ceci indique qu'une connection
  // sera ouverte par cette instance
  $profil = new Profil($conn);

  // Appel de la méthode  de l'objet Profil
  
  if ($profil->create_user($nom,$prenom,$email,$telephone,$promo,$login,$password,$statut)) {
    // Redirection vers la page de gestion des utilisateur après création de l'utilisateur
    header("Location: ../router.php?page=gestion_etu");
    exit();
  } else {
    // Afficher un message d'erreur en cas d'échec
    echo "Une erreur s'est produite.";
  }
} else {
  // Rediriger vers une page d'erreur si le formulaire n'a pas été soumis, c'est à dire si $_POST['submit'] n'a pas été reçu
  // header("Location: vue_erreur.php");
  echo "<BR>Erreur ... ";
  exit();
}
?>
```