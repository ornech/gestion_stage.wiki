1. Un Serveur HTTP (Apache2)
2. Un serveur SQL (Mariadb)
3. Un client GIT

**Configuration serveur HTTP**  
 -> Virtualhost (gestage.localhost)

Exemple de configuration vhost:  
 - /etc/apache2/sites-enabled/gestage.conf sous Linux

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

* Ouvrez le panneau de configuration XAMPP et démarrez le serveur Apache.
* Ouvrez le fichier de configuration Apache C :\xampp\apache\conf\httpd.conf. 
* Faites défiler vers le bas jusqu'à la section intitulée ```# Virtual Hostss```. 
* Décommentez la ligne suivante en supprimant le # au début de la ligne : ```#Include conf/extra/httpd-vhosts.conf``` 
* Enregistrez les modifications dans le fichier ```httpd.conf``` et fermez-le. 
* Ouvrez le fichier de configuration de l'hôte virtuel xampp\apache\conf\extra\httpd-vhosts.conf. 
* Ajoutez une nouvelle entrée d'hôte virtuel au bas du fichier. 
```
<VirtualHost *:80>
    ServerName example.local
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
127.0.0.1 gestage.localhost
```
 * Enregistrez les modifications apportées au fichier hosts et fermez-le. 
 * Redémarrez le serveur Apache depuis le panneau de configuration XAMPP. V
 * Vérrifiez depuis un navigateur Web que gestage.localhost soit accessible.

**Configuration Mariadb**  
Créez et configurez une base de donnéer comme suit:
$host = "localhost";
$db_name = "gestion_stage";
$username = "admin";
$password = "admin";

**Configuration git**  
Pour Windows récupérez https://desktop.github.com/


