**Role** 
Une vue est un fichier php qui contient une portion de code HTML visible par un utlisateur à un instant t. 

**Exemple 1**  
Notez que le paramètre action pointe vers un controlleur. De cette manière les données du formulaire seront traitées par celui-ci.
```HTML
<H2> Création profil </H2>

<form action="../controller/create_user.php" method="post">
  <label for="nom">Nom :</label>
  <input type="text" id="nom" name="nom" required><br><br>

  <label for="prenom">Prénom :</label>
  <input type="text" id="prenom" name="prenom" required><br><br>
...
```
**Exemple 2**  
Notez que cette vue utilise un tableau $Profil qui n'est pas déclaré dans ce fichier. Ce tableau à été défini dans le fichier router.php (voir la page router)
```HTML
<?php
require_once 'config/auth.php';
?>
<H2> Mon profil </H2>
<?php
    // Vérifier si les détails du profil sont disponibles
    if($Profil) {
        // Afficher les détails du profil
?>
        <p><strong>Nom:</strong> <?= $Profil->nom ?></p>
        <p><strong>Prénom:</strong> <?= $Profil->prenom ?></p>
        <p><strong>Mail:</strong> <?= $Profil->email ?></p>
        <p><strong>Statut:</strong> <?= $Profil->statut ?></p>
        <p><strong>Promotion:</strong> <?= $Profil->promo ?></p>
<?php
  } else {
  // Si aucune entreprise n'a été trouvée, afficher un message d'erreur
  echo "<p>Aucun profil trouvé avec cet identifiant.</p>";
  }
?>
```
Pour cet exemple la méthode qui à généré la requête devra renvoyer un objet ```$Profil``` qui contiendra les nom, prénom, email, etc ... C'est pour cette raison que l'on peut utiliser ```<?= $Profil->nom ?>``` dans cette vue pour accéder à la valeur ```nom``` de l'objet ```Profil```.


