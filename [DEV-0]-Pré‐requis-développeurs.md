1. Un Serveur HTTP (Apache2)
2. Un serveur SQL (Mariadb)
3. Un client GIT

**Configuration serveur HTTP**  
 -> Virtualhost (gestage.localhost)

Exemple de configuration du fichier /etc/apache2/sites-enabled/gestage.conf sous Linux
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

**Configuration Mariadb**  

sans objet  
Configuration git -> (voir la doc)

