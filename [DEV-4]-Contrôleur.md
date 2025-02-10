**Rôle**  
Le contrôleur agit comme un intermédiaire entre une vue et un modèle.  

Un contrôleur a une double fonction:
 - Il est utilisé pour récupérer et traiter des données en provenance d'un formulaire.
 - Il instancie une classe présente dans un modèle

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

// Inclu le fichier où la connection à la base de données est définie
require_once '../config/db_connection.php';

// Inclu le modele où la "class Profil" est définie
require_once '../model/Profil.php';

// Vérifie si le bouton de 'submit' du formulaire a été cliqué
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
  // Transmet les données récupérées à la méthode create_user de l'instance $profil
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

> **NOTE IMPORTANTE   
> Dans certains cas, l'instanciation se fait directement dans le fichier ```router.php```. C'est du cas par cas. Si cela est possible, il faudra favoriser les instanciations depuis un controleur**. 

## Create user controller :
Voici l'organigramme du contrôleur de la création d'un utilisateur
![image](https://github.com/user-attachments/assets/c4a8b70a-e59d-436d-8338-5e5cea850336)
