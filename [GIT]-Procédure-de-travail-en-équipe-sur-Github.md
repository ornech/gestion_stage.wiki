> Note
> Utiliser les outils "Github Desktop" ou "Gitkraken" pour simplifier certaines des étapes de la procédure.

**Documentation GIT en Français**  
https://git-scm.com/book/fr/v2

**Aide mémoire**   
Cliquez sur les différentes zones; Remisé, Espace de travail, dépot local, dépôt distant pour visualiser les actions possibles.    
https://ndpsoftware.com/git-cheatsheet.html  
https://training.github.com/downloads/fr/github-git-cheat-sheet.pdf

**Git distribué - Contribution à un projet**  
https://git-scm.com/book/fr/v2/Git-distribu%C3%A9-Contribution-%C3%A0-un-projet

# Bonnes pratiques
 * Utilisez la commande ``` git diff --check``` pour vérifier que vous n'avez pas inséré les espaces ou tabulations. Git les interprétera comme une modification ce qui généra de la confusion pour les autres développeurs.
 * Ne codez pas un week-end entier sur cinq sujets différents pour les pousser dans une énorme validation (```commit```) le lundi matin.
 * Utilisez intelligemment la zone d’indexation (Stagging area) pour segmenter votre travail: une validation = problème.
 * Si certaines modifications touchent au même fichier, essayez d’utiliser ```git add --patch``` pour indexer partiellement des fichiers (cette fonctionnalité est traitée au chapitre [Indexation interactive](https://git-scm.com/book/fr/v2/ch00/s_interactive_staging))
 * Vos messages de validation (```commit```) doivent débuter par titre décrivant la validation, puis d’une ligne vide, suivie d’une explication détaillée sur plusieurs lignes.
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
> Respectez la convention de nommage des branches. Ces noms doivent correspondre à un nom d'une ```tache``` ou d'un ```issue``` avec son numéro précédé d'un #.  


**3. Travail individuel**  
Chaque développeur travaille sur une fonctionnalité ou un correctif à la fois, 
 * Si vous utilisez GitKraken (fortement recommendé) : 
  - Remote -> Open my issues -> Sélectionnez une issue qui vous a été assignée et su laquel vous allez travailler 
  - Créez une branche à partir de cet issue.  
![image](https://github.com/ornech/gestion_stage/assets/101867500/ca70330f-7a28-4015-8450-309f8de99493)
 * Sinon faite un ``git checkout -b "nom branche"``` .  
 * Travaillez sur votre issue 
 * Une fois le travail, potentiellement terminé, ajoutez le ou les fichiers modifiés à la "stagging area" (zone d'indexation)
  ```git add <fichier_modifié>```. Au besoin pensez à l'indexation partielle.
 * Valider vos modification avec ```git commit -m "un titre, un saut de ligne et une desciption claire et précise"``` 
 * Poussez votre branche vers le serveur ```git push```.
 * Les autres collaborateurs récupèrent et basculent sur votre branche, 
 * Les tests sont effectuées et des observations sont faites si des erreurs remontent
 * Quand le commit est conforme aux attentes de l'issue : faite une ```pull requet``` depuis Github.

 > :warning: Synchronisation régulière**  
 > * Pour éviter les conflits de fusion, chaque développeur devra suivre le workflow présenter ci-dessous
 > * Ce workflow impose de l'organisation, de la préparation et une communication régulière entre les développeurs.
 >  Voici le Worlflow à respecter:  
 > ![image](https://github.com/ornech/gestion_stage/assets/101867500/4cfae1b5-4e9a-4f8a-8cdc-db392bab99ca)
 > [source](//www.plantuml.com/plantuml/png/fP31QiCm38RlVWhXUruWZ96DmQvZXzqTMqiCIkp6Sj-fpz4NQuG8f11wQ4zH_k-N-71Ns2rS9p8chqFqCRkPuJFru8fyZ4z4w3cckO3zkbvoOlYEFDRUIaN7k-KFYXvNfeCnMe7c7UHi2qDa-4Vsev7_jqPYJITS1fHKohe6Id8jutP9LdHguHVF5I4W-1JmWFyvYi69lPJ8WVsfHB3WgM9XkvTJxRsU9XlQAIfvBAdmM5BvCv8llc27SwWJtG00)

**4. Création de Pull Requests**  
Une fois son travail terminé sur sa branche dédiée, le développeur fusionne et pousse son travail vers le dépôt distant. Cela va créer une ```Pull Request```.

**5. Revue de code**  
Les autres développeurs passent en revue le code de la ```Pull Request``` et rédigent des observations si nécessaire. La ```Pull Request``` sera validée une fois ce processus terminé.

**6. Fusion**  
Après l'approbation de la Pull Request, la branche ```dev``` sera fusionnée au dépôt distant. Les autres développeurs pourront alors récupérer la dernière version de la branche ```dev``` avec un ```git fetch```.
