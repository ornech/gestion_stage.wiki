# Description du projet GESTAGE
1) Application web capable de réaliser un suivi des étudiants quant à leur recherche de stage.
2) Valoriser au maximum l'information disponible.
3) Limiter les actions utilisateur au strict minimum de façon à 

## Cas d'utilisation
```mermaid
%%{init: {"theme": "base"}}%%
usecase Main as "Utilisateur Consulte Profil" {
  - Accéder au profil
  - Voir les informations
  - Modifier les paramètres
}

usecase Second as "Utilisateur Effectue une Recherche" {
  - Saisir la requête
  - Lancer la recherche
  - Afficher les résultats
}

Main --> Second : Effectue une recherche
Second --> Main : Affiche les résultats

