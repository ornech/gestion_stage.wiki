**Les modèles**
1) Les modèles sont stockés dans le répertoire "modele" à la racine du projet contient.
2) Les modèles sont uniquement chargés de construire les réquêtes SQL et de les transmettre via PDO au serveur SQL.
3) Chaque fichier php de ce dossier contient une classe qui permet de réaliser un CRUD

**Déclaration de la classe ```Profil``` commenté**  
La classe contient des paramètres utile aux différentes méthode de la classe 
 - $conn qui correspond à un objet PDO qui ouvre une connection avec le serveur de base de données. $conn est défini dans le fichier config/db_connection.php
 - $table_name fait référence à la table sur laquelle on va exécuter nos requêtes SQL
 - D'autres paramatres utiles aux différentes méthode de la classe

```php

class Profil {
  private $conn;
  private $table_name = "User";
  ...

  public function __construct($db){
    $this->conn = $db;
  }

```
**Déclaration commenté de la Methode ```read_profil()```**  
```public``` indique que la méthode read_profil sera accessible depuis l'extérieur de la classe.
```php
  public function read_profil() {
```
Récupère et stocke 'userID' de la super globale $_SESSION  
voir https://www.php.net/manual/fr/reserved.variables.session.php
```php
    $idProfil = $_SESSION['userID'];
```
**Construction de la requête SQL**  
voir https://www.php.net/manual/fr/pdostatement.bindparam.php  
```php
    $query = "SELECT * FROM " . $this->table_name . " WHERE id = :idProfil";
```

 - ```$this->table_name``` fait référence à la propriété ```table_name``` de la classe actuelle  
 - ```:idProfil``` est un "marqueur de paramètre nommé" utilisé par bindParam() de PDO  

```php
    $stmt = $this->conn->prepare($query);
```
$stmt: Objet instancié à partir de la méthode prepare() de PDO de l'objet conn (connexion à la base de données).  
voir https://www.php.net/manual/fr/pdo.prepare.php

```php
    $stmt->bindParam(':idProfil', $idProfil, PDO::PARAM_INT);
```
 - bindParam(): C'est une méthode qui associe une variable à un "paramètre nommé" de la requête SQL.
 - ':idProfil': C'est le nom du "marqueur de paramètre" utiliser dans $query. 
 - $idProfil: Est la valeur que l'on associe à :idProfil.
 - PDO::PARAM_INT: Paramètre optionnel qui indique le type de données, INT pour ce cas

```php
    $stmt->execute();
```
Exécute une requête préparé  
voir https://www.php.net/manual/fr/pdostatement.execute.php

```php
    return $stmt->fetch(PDO::FETCH_OBJ);
  }
```
 - ```return``` renvoi directement le résultat
 - ```PDO::FETCH_OBJ``` : retourne un objet dont les noms des propriétés correspondent aux noms des colonnes de la table SQL ainsi que les valeurs correspondantes.  
voir https://www.php.net/manual/fr/pdostatement.fetch.php

**Methode read_profil() complète**
```PHP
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