# Explication de l'architecture MCV du projet

```php

class Profil {
  private $conn;
  private $table_name = "User";
  ...

  public function __construct($db){
    $this->conn = $db;
  }

```

## Les modèles
1) Les modèles sont stockés dans le répertoire "modele" à la racine du projet contient.
2) Les modèles sont uniquement chargés de construire les réquêtes SQL et de les transmettre via PDO au serveur SQL.
3) Les modèles devraient contenir les méthodes pour réaliser un CRUD

```php
  public function read_profil() {
    // Récupère et stocke 'userID' de la super globale $_SESSION
    // voir https://www.php.net/manual/fr/reserved.variables.session.php
    $idProfil = $_SESSION['userID'];

    // Construction de la requête SQL
    // ($this->table_name) fait référence à une propriété de la classe actuelle
    // $this fait référence à l'instance de la classe.
    // :idProfil est un marqueur de paramètre nommé. Il est utilisé dans la requête SQL à la place de $idProfil pour éviter des problemes sécurité et de syntaxe.
    // voir https://www.php.net/manual/fr/pdostatement.bindparam.php
    $query = "SELECT * FROM " . $this->table_name . " WHERE id = :idProfil";


    $stmt = $this->conn->prepare($query);
    $stmt->bindParam(':idProfil', $idProfil, PDO::PARAM_INT);
    $stmt->execute();
    // Retournez directement le résultat au lieu de le stocker dans une variable intermédiaire
    return $stmt->fetch(PDO::FETCH_OBJ);
  }


```

