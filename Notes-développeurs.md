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
    // :idProfil est un "marqueur de paramètre nommé" de PDO. Il est utilisé dans la requête SQL à la place de $idProfil par bindParam.
    // voir https://www.php.net/manual/fr/pdostatement.bindparam.php
    $query = "SELECT * FROM " . $this->table_name . " WHERE id = :idProfil";

    // Prépare la requête SQL en utilisant la connexion "conn" à la base de données.
    $stmt = $this->conn->prepare($query);

    // $stmt: C'est l'objet de la requête préparée (statement) sur lequel vous travaillez. Il est créé à partir de la méthode prepare() sur un objet de connexion PDO.
    // bindParam(): C'est une méthode de l'objet de requête préparée qui lie des valeurs de paramètres à des marqueurs de paramètres dans la requête SQL. Cela signifie qu'elle associe une valeur à un paramètre de la requête SQL.
    // ':idProfil': C'est le nom du marqueur de paramètre dans votre requête SQL. Il correspond à la chaîne :idProfil dans votre requête SQL.
    // $idProfil: C'est la valeur que vous associez au marqueur de paramètre. Dans ce cas, il s'agit de la valeur de l'identifiant du profil que vous avez extrait de la session de l'utilisateur et stockée dans la variable $idProfil.
    // PDO::PARAM_INT: C'est un paramètre optionnel qui indique le type de données du paramètre
    $stmt->bindParam(':idProfil', $idProfil, PDO::PARAM_INT);
    $stmt->execute();
    // Retournez directement le résultat au lieu de le stocker dans une variable intermédiaire
    return $stmt->fetch(PDO::FETCH_OBJ);
  }


```

