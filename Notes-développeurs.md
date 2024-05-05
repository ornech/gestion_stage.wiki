# Pré-requis Logiciel
## En local
1. Un Serveur HTTP (Apache2)
2. Un serveur SQL (Mariadb)
3. Un client GIT

Configuration serveur HTTP -> Virtualhost (gestage.localhost)  
Configuration Mariadb -> sans objet  
Configuration git -> (voir la doc)


# Explication de l'architecture MCV du projet

```php

class Profil {
  private $variable1;
  public $variable2;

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
    $idProfil = $_SESSION['userID'];
    $query = "SELECT * FROM " . $this->table_name . " WHERE id = :idProfil";
    $stmt = $this->conn->prepare($query);
    $stmt->bindParam(':idProfil', $idProfil, PDO::PARAM_INT);
    $stmt->execute();
    // Retournez directement le résultat au lieu de le stocker dans une variable intermédiaire
    return $stmt->fetch(PDO::FETCH_OBJ);
  }


```

