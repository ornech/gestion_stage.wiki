# Description du projet GESTAGE
1) Application web capable de réaliser un suivi des étudiants quant à leur recherche de stage.
2) Valoriser au maximum l'information disponible.
3) Limiter les actions utilisateur au strict minimum de façon à 

## Cas d'utilisation

```mermaid
%%{init: {"theme": "base"}}%%
usecase ConsulteProfil as "Utilisateur Consulte Profil"
usecase EffectueRecherche as "Utilisateur Effectue une Recherche"

ConsulteProfil {
  - Accéder au profil
  - Voir les informations
  - Modifier les paramètres
}

EffectueRecherche {
  - Saisir la requête
  - Lancer la recherche
  - Afficher les résultats
}

ConsulteProfil --> EffectueRecherche : Effectue une recherche
EffectueRecherche --> ConsulteProfil : Affiche les résultats


```