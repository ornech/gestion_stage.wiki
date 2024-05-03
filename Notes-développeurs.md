# Pré-requis Logiciel
## En local
1. Un Serveur HTTP (Apache2)
2. Un serveur SQL (Mariadb)
3. Un client GIT

Configuration serveur HTTP -> Virtualhost (gestage.localhost)  
Configuration Mariadb -> sans objet  
Configuration git -> (voir la doc)

# Règles d'utilisation

## Règles sur les "Issues"
Les "issues" ou prôblemes sont utilisée pour suivre les tâches, les bugs, les demandes ou tout autre élément qui nécessite un suivi dans le projet.
1) La finalité d'un issue est la création d'une branche qui portera son nom afin de réaliser une modification ou une amélioration.
Utilisez TOUJOURS les "Labels"
2) Utilisez TOUJOURS un préfix pour nommer votre issue. Par exemple [DB] xxxx , si votre issues est en lien avec la base de données, ou [FIX] s'il s'agit d'une correction à apparter
3) Soyez clair et concis dans votre description

## Règles sur les "branches"
1) Branche "master est vérrouillée en lecture seul. Aucun PUSH ne sera accepté
2) :+1: Toutes les nouvelles fonctionnalités, améliorations ou corretions devront être développées sur de la branche DEV.
3) Utilisez les "pull requests" sur la branche DEV pour demander une validation de la fonctionnalitée et correctif que vous avez developpé et testé.

> :warning: **REGLE ABSOLUE :**  
> Avant de commencer quoi que ce soit (même boire un café), créez une branche à partir de la branche DEV qui porte le nom de l'issue ou de la tâche sur laquelle vous travaillez.

