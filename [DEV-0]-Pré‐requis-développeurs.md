| :warning: IMPORTANT          |
|:---------------------------|
| L'ensemble de ces technologies sont utilisées dans le projet. Vous devez donc être capable de les manupulier à minima |

1. Un Serveur HTTP (Apache2)
2. Un serveur SQL (Mariadb)
3. Git et GitHub
4. PHP -> Class, object et PDO
5. Bootstrap

## Configuration serveur HTTP

Exemple de configuration vhost sous Linux:  
 - /etc/apache2/sites-enabled/gestage.conf

``` BASH
<VirtualHost *:80>
    ServerName gestage.localhost
    DocumentRoot /var/www/html/gestion_stage
    <Directory /var/www/html/gestion_stage>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
**Pour Xamps sous Windows**  
* Ouvrez le panneau de configuration XAMPP et démarrez le serveur Apache.
* Ouvrez le fichier de configuration Apache C :\xampp\apache\conf\httpd.conf. 
* Faites défiler vers le bas jusqu'à la section intitulée ```# Virtual Hostss```. 
* Décommentez la ligne suivante en supprimant le # au début de la ligne : ```#Include conf/extra/httpd-vhosts.conf``` 
* Enregistrez les modifications dans le fichier ```httpd.conf```. 
* Ouvrez le fichier de configuration de l'hôte virtuel xampp\apache\conf\extra\httpd-vhosts.conf. 
* Ajoutez un nouveau hôte virtuel. 
```
<VirtualHost *:80>
    ServerName gestage.local
    DocumentRoot "C:\xampp\htdocs\gestage"
    <Directory "C:\xampp\htdocs\gestage">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
> IMPORTANT  
> Votre répertoire de travail sera maintenant C:\xampp\htdocs\gestage  

 * Enregistrez les modifications dans le fichier httpd-vhosts.conf et fermez-le.
 * Ouvrez le fichier hosts C :\Windows\System32\drivers\etc\hosts.
 * Ajoutez une nouvelle entrée au bas du fichier pour mapper le nom d'hote à votre IP locale.
``` BASH
127.0.0.1 gestage.local
```
 * Enregistrez les modifications apportées au fichier hosts et fermez-le. 
 * Redémarrez le serveur Apache depuis le panneau de configuration XAMPP. V
 * Vérrifiez depuis un navigateur que l'URL gestage.local soit accessible.

## Configuration Mariadb
Créez et configurez une base de donnéer comme suit:
$host = "localhost"  
$db_name = "gestion_stage"  
$username = "admin"  
$password = "admin"  
> NOTE  
> Evitez de changer ces paramètres afin que les autres développeurs s'appuient sur cette configuration de test.

## Configuration git
Pour Windows téléchargez https://desktop.github.com/

Pour rappel:  
Un commit est un instané de votre arborescence depuis un répertoire précis (le dépôt local). Faire un commit, revient prendre une photo de votre arborescence à un instant t. Si vous basculer d'une branche à l'autre, vous chargerez une arborescence tel qu'elle étaient lors du dernier commit de la branche en question. Ceci concerne également le contenu des fichiers.  

> Règles concernant les commits:  
> 1) Les commit seront toujours réalisés sur une branche dédiée à correspondant à un ```issue```
> 2) Chaque commit sera passera par une "Pull request", c'est à dire une vérification
> 3) Ne fait pas de commit de la branche ```DEV```.
> 4) Considérez la branche ```DEV``` comme étant la base de travail la plus à jour. Vous devriez pouvoir faire un "Fetch all" (récupérer toutes les branches) quotidiennement sans que cela pose problème.

> :warning: IMPORTANT:  
> Si vous récupérez la branche ```dev``` distante, votre branche ```dev``` local sera automatiquement écrasée. Vous devez donc impérativement travaillez sur une autre branche pour ne pas perdre votre travail.
> Si vous récupérez une branche distante existante en local, votre branche local sera écrasée. Ne faite JAMAIS de ```fetch``` sur une branche en cours de développement. Vous perdrez également votre travail.

Aide mémoire :  
Cliquez sur les différentes zones; Remisé, Espace de travail, dépot local, dépôt distant pour visualiser les actions possibles.    
https://ndpsoftware.com/git-cheatsheet.html

Aide-mémoire GitHub:    
https://training.github.com/downloads/fr/github-git-cheat-sheet.pdf

Documentation complète en Français:  
https://git-scm.com/book/fr/v2

## PHP
**PDO Php Data Object**  
PDO permet de créer une interface d'accès à une base de données sous la forme d'un objet PHP. Cela signifie que l'exécution des requêtes ou la récupération des données passeront par cet instance. Notez que vous devrez utiliser un [driver PDO spécifique](https://www.php.net/manual/fr/pdo.drivers.php) pour accéder à un type particulier de serveur de base de données. Pour notre cas ce sera mysql, qui est inclus par défaut.

 - Connexion avec PDO : https://www.php.net/manual/fr/pdo.connections.php
 - Requête préparée : https://www.php.net/manual/fr/pdo.prepared-statements.php
 - Récupérer une ligne : https://www.php.net/manual/fr/pdostatement.fetch.php
 - Récupérer un jeu de donnée: https://www.php.net/manual/fr/pdostatement.fetchall.php
 - Mooc openclassroot sur PDO: https://openclassrooms.com/fr/courses/918836-concevez-votre-site-web-avec-php-et-mysql/914293-accedez-aux-donnees-en-php-avec-pdo  

**Les class et objet PHP**
 - Documentation: https://www.php.net/manual/fr/language.oop5.php
 - Autre doc : https://www.w3schools.com/php/php_oop_classes_objects.asp

## Bootstrap
Se familiariser avec [Bootstrap](https://getbootstrap.com/)
 - Formgroup
 - Navbar
 - Button
 - Alert

Documentation: https://getbootstrap.com/docs/5.3/getting-started/introduction/

> NOTE:  
> Prenez du temps pour apprendre à manipuler ces différentes technologies; elles sont le coeur de ce projet. 
