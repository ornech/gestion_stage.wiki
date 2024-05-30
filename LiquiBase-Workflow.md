Une fois que vous avez exécuté votre première mise à jour, vous pouvez suivre l'ensemble du flux de travail du développeur du début à la fin.

Ajoutez de nouveaux ensembles de modifications au changelog : Sur votre machine de développement locale, ajoutez de nouveaux ensembles de modifications à votre changelog.

Appliquez les modifications à la base de données du développeur :

Exécutez la commande suivante pour appliquer les modifications à la base de données du développeur. Itérez jusqu'à ce que vous soyez satisfait de l'état final :

```
liquibase update
```
Comprenez les modifications de la base de données avant de les enregistrer et de les appliquer :
Il est toujours recommandé de comprendre les modifications AVANT de les enregistrer et de les appliquer au changelog... surtout si quelqu'un d'autre a modifié ou créé le changelog.

Exécutez la commande suivante pour voir s'il existe des modifications qui n'ont pas été appliqués à la base de données d'intégration :

```
liquibase --url=jdbc:mariadb://localhost:3306/your_database status --verbose
```
Vérifiez votre SQL avant d'appliquer les mises à jour :
Exécutez la commande suivante pour vérifier le SQL avant d'appliquer les mises à jour :
```
liquibase --url=jdbc:mariadb://localhost:3306/your_database updateSQL
```
Enregistrez dans le source control :
Enregistrez votre changelog dans le source control lorsque vous êtes satisfait des modifications qui seront appliquées.

```
liquibase --url=jdbc:mariadb://localhost:3306/your_database update
```
Pour vérifier que toutes les modifications ont été appliquées à la base de données :
Réexécutez les commandes suivantes :

```
liquibase --url=jdbc:mariadb://localhost:3306/your_database status
liquibase --url=jdbc:mariadb://localhost:3306/your_database updateSQL
liquibase --referenceUrl=jdbc:mariadb://localhost:3306/your_database --referenceUsername dbuser --referencePassword letmein diff
```