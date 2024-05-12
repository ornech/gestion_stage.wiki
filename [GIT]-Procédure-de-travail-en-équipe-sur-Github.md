> Note
> Utiliser les outils "Github Desktop" ou "Gitkraken" pour simplifier certaines des étapes de la précédure.

**Documentation GIT en Français**  
https://git-scm.com/book/fr/v2

**Aide mémoire**   
Cliquez sur les différentes zones; Remisé, Espace de travail, dépot local, dépôt distant pour visualiser les actions possibles.    
https://ndpsoftware.com/git-cheatsheet.html  
https://training.github.com/downloads/fr/github-git-cheat-sheet.pdf

**Git distribué - Contribution à un projet**  
https://git-scm.com/book/fr/v2/Git-distribu%C3%A9-Contribution-%C3%A0-un-projet

# Bonnes pratiques
 * Utilisez la commande ``` git diff --check``` pour vérifiez que vous n'avez pas insérer les espaces ou tabulations. Git les interprétera comme une modificatin ce qui généra de la confusion pour les autres développeurs.
 * Ne codez pas un week-end entier sur cinq sujets différents pour les pousser dans une énorme validation (```commit```) le lundi matin.
 * Utilisez intelligement la zone d’indexation (Stagging area) pour segmenter votre travail: une validation = problème.
 * Si certaines modifications touchent au même fichier, essayez d’utiliser ```git add --patch``` pour indexer partiellement des fichiers (cette fonctionnalité est traitée au chapitre [Indexation interactive](https://git-scm.com/book/fr/v2/ch00/s_interactive_staging))
 * Vos messages de vaidation (```commit```) doivent débuter par titre d’au plus 50 caractères décrivant la modification, suivie d’une ligne vide, suivie d’une explication détaillée de plusieurs lignes au besoin.
 * Suivez le workflow présenté plus bas.

# Configuration initiale

**1. Clonage du dépôt distant**  
Chaque développeur clone le dépôt distant sur sa machine avec la commande suivante :

```BASH
git clone https://github.com/ornech/gestion_stage.git --branch dev
```
![image](https://github.com/ornech/gestion_stage/assets/101867500/90819d64-f8d8-461a-8382-911b94c08078)

 * La commande ```git clone``` crée un répertoire local portant le même nom que le dépôt distant.
 * L'option ```--branch dev``` spécifie que la branche DEV du dépôt distant doit être clonée. Cela signifie que la branche dev locale sera identique à la branche dev distante.

**2. Création de branches dédiées**  
Pour chaque tâche, chaque développeur crée une nouvelle branche dédiée en utilisant la commande suivante :
```BASH
git checkout -b nom_de_la_branche
```
Remplacez "nom_de_la_branche" par un nom de branche cohérent.  
> **IMPORTANT**   
> Respectez la convention de nommage des branches. Ces noms doivent correspondre à un nom d'une tache ou d'un issue avec son numéro précédé d'un #.  


**3. Travail individuel**  
 * Chaque développeur travaille sur une fonctionnalité ou un correctif à la fois, en local et sur une branche dédiée.
 * Faite un ```git fetch``` régulièrement pour récupérer les dernières modifications de la branche dev distante.
 * Quand vos modifications ont été réalisées, ajoutez le ou les fichiers modifiés à la "stagging area" (zone d'indexation)
  ```git add <fichier_modifié>```. Au besoin pensez à l'indexation partielle.
 * Effectuez ```git merge``` lorsque vous êtes prêt à intégrer vos changements dans votre copie local de la branche dev distante.
 * Vérifiez que votre modification fonctionne toujours correctement
 * Faite un ```git commit``` pour valider vos diffications
 * Une fois les dernières vérifications vérifiées et validées, faite un ```git push``` pour mettre à jour la branche distante avec vos modifications locales.

 > :warning: Synchronisation régulière**  
 > * Pour éviter les conflits de fusion, chaque développeur devra suivre le workflow présenter ceci dessous
 > * Ce workflow impose de l'organisation, de la préparation et une communication régulière entre les développeur.
 >  Voici le Worlflow à respecter:  
 > ![image](https://github.com/ornech/gestion_stage/assets/101867500/18218abd-47fd-443c-afa2-23b2f48564ec)

**4. Création de Pull Requests**  
Une fois le travail terminé sur une branche, le développeur la pousse vers le dépôt distant son travail. Cela va créer une Pull Request qui devra être valiser avant d'aller plus loin.

**5. Revue de code**  
Les autres développeurs passent en revue le code de la Pull Request et fournissent des commentaires si nécessaire. Elle sera valider une fois ce processus passé.

**6. Fusion**  
Après l'approbation de la Pull Request, la branche dev sera fusionnée au dépôt distant. Les autres développeurs pourront alors récupérer la dernière version de la branche ```dev``` avec ```git fetch```.
