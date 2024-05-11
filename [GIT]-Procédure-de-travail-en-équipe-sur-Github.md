> Note
> Vous pouvez utiliser les outils "Github Desktop" ou "Gitkraken" pour simplifier certaines des étapes de la précédure.

**Documentation GIT en Français**  
https://git-scm.com/book/fr/v2

**Aide mémoire**   
Cliquez sur les différentes zones; Remisé, Espace de travail, dépot local, dépôt distant pour visualiser les actions possibles.    
https://ndpsoftware.com/git-cheatsheet.html
![image](https://github.com/ornech/gestion_stage/assets/101867500/2ac2094d-a14f-4252-a86e-4357fd1461bc)

![image](https://github.com/ornech/gestion_stage/assets/101867500/a45eab9c-4428-4dda-96a2-acb8fd2d7bbe)

![image](https://github.com/ornech/gestion_stage/assets/101867500/e7430033-2237-47c4-93ac-4bf3eddbcfe5)

**Aide-mémoire GitHub**      
https://training.github.com/downloads/fr/github-git-cheat-sheet.pdf


**1. Clonage du dépôt distant**  
Chaque développeur clone le dépôt distant sur sa machine avec la commande suivante :

```BASH
git clone https://github.com/ornech/gestion_stage.git --branch dev
```
 * La commande ```git clone``` crée un répertoire local portant le même nom que le dépôt distant.
* L'option ```--branch dev``` spécifie que la branche DEV du dépôt distant doit être clonée. Cela signifie que la branche dev locale sera identique à la branche dev distante.

**2. Création de branches dédiées**  
Pour chaque tâche, chaque développeur crée une nouvelle branche dédiée en utilisant la commande suivante :
```BASH
git checkout -b nom_de_la_branche
```
Remplacez "nom_de_la_branche" par un nom descriptif pour la branche.  
> **IMPORTANT**   
> Respectez la convention de nommage des branches. Elles doivent correspondre à un nom de tache ou d'issue.  


**3. Travail individuel**  
 * Chaque développeur travaille sur une fonctionnalité ou correctif localement sur sa branche dédiée.
 * Quand des modifications ont été apportés à un fichier
 * Ajoutez le à la "stagging area" (zone de préparation pour un commit)
  ```git add <fichier_sur_lequel_vous_travaillez>```  
 * Faite des commits fréquents pour documenter votre progression et identifier les points de contrôle.
  ```git commit <fichier_sur_lequel_vous_travaillez>``` 

**4. :warning: Synchronisation régulière**  
 * Pour éviter les conflits de fusion, chaque développeur devra suivre le workflow présenter ceci dessous
 * Ce workflow impose de l'oganisation, de la préparation et une communication régulière et en continu.
 * Voici le Worlflow à respecter:  
![image](https://github.com/ornech/gestion_stage/assets/101867500/e10c52bd-3dfd-41ef-ad39-7f1488d9096d)


**5. Création de Pull Requests**  
Une fois le travail terminé sur une branche, le développeur la pousse vers le dépôt distant son travail. Cela va créer une Pull Request qui devra être valiser avant d'aller plus loin.

**8. Revue de code**  
Les autres développeurs passent en revue le code de la Pull Request et fournissent des commentaires si nécessaire. Elle sera valider une fois ce processus passé.

**9. Fusion**  
Après l'approbation de la Pull Request, elle est fusionnée dans la branche "DEV" du dépôt principal. Les autre développeur peuvent alors récupérer la dernière version validée avec un ```git fetch```
