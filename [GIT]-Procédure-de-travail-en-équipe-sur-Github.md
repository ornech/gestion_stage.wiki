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

**2. Configuration initiale**  
Une fois le clonage terminé, chaque développeur ajoute le dépôt principal en tant que remote sous le nom "upstream" en utilisant la commande suivante :

```BASH
cd gestion_stage
git remote add upstream https://github.com/ornech/gestion_stage
```

**3. Synchronisation initiale**  
Avant de commencer à travailler sur une nouvelle fonctionnalité, chaque développeur synchronise sa branche locale "DEV" avec la branche distante "DEV" en utilisant les commandes suivantes :

```BASH
git checkout DEV
git fetch upstream DEV
git merge upstream/DEV
```
* ```git checkout DEV```: Basculer sur la branche "DEV".
* ```git fetch upstream DEV```: Récupère les dernières modifications de la branche "DEV" du dépôt principal distant et les stocke localement.
* ```git merge upstream/DEV```: Fusionne les modifications récupérées depuis la branche "DEV" du dépôt principal distant avec votre branche locale "DEV". Cela met à jour votre branche locale avec les derniers changements effectués par d'autres contributeurs.


**4. Création de branches dédiées**  
Pour chaque tâche, chaque développeur crée une nouvelle branche dédiée en utilisant la commande suivante :
```BASH
git checkout -b nom_de_la_branche
```
Remplacez "nom_de_la_branche" par un nom descriptif pour la branche.  
> **IMPORTANT**   
> Respectez la convention de nommage des branches. Elles doivent correspondre à un nom de tache ou d'issue.  


**5. Travail individuel**  
 * Chaque développeur travaille sur une fonctionnalité ou correctif localement sur sa branche dédiée.
 * Quand des modifications ont été apportés à un fichier
 * Ajoutez le à la "stagging area" (zone de préparation pour un commit)
  ```git add <fichier_sur_lequel_vous_travaillez>```  
 * Faite des commits fréquents pour documenter votre progression et identifier les points de contrôle.
  ```git commit <fichier_sur_lequel_vous_travaillez>``` 

**6. :warning: Synchronisation régulière**  
 * Pour éviter les conflits de fusion, chaque développeur devra travailler un des fichier différents
 * Si des fichiers font référence à des fichiers en cours de développement, il faudra beaucoup communiquer et respecter la séquence de fusion.
 * Synchronisez **régulièrement** votre branche locale avec la branche "DEV" en utilisant les commandes suivantes :
```BASH
git fetch origin dev
git checkout dev
git merge ma_branche
git push origin/dev
```
Voici le Worlflow à respecter:
![image](https://github.com/ornech/gestion_stage/assets/101867500/e10c52bd-3dfd-41ef-ad39-7f1488d9096d)


**7. Création de Pull Requests**  
Une fois le travail terminé sur une branche, le développeur la pousse vers le dépôt distant et crée une Pull Request vers la branche "DEV" du dépôt principal.

**8. Revue de code**  
Les autres développeurs passent en revue le code sur la Pull Request et fournissent des commentaires si nécessaire.

**9. Fusion**  
Après l'approbation de la Pull Request, elle peut être fusionnée dans la branche "DEV" du dépôt principal.
