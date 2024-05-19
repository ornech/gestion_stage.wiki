# Diagrammes de cas d'utilisation
## "Etudiant"
Fichier source [DIA](https://github.com/ornech/gestion_stage/raw/master/uml/Usecase_etudiant.dia)
![image](https://github.com/ornech/gestion_stage/assets/101867500/f9874357-0e72-4910-b1bd-f59e233d4b16)

## "Professeur"
Fichier source [DIA](https://github.com/ornech/gestion_stage/raw/master/uml/Usecase_professeur.dia)
![image](https://github.com/ornech/gestion_stage/assets/101867500/c6352dd7-0c5e-4854-9c50-b96f2f88740a)

# Diagramme de séquence
## Validation candidature
[Code source](http://www.plantuml.com/plantuml/uml/VP9HJiCm38RVSmghBpnnWJsWYJ4GRmWathF634jPKjdExi1HTevT3AVLrfQDISjQDxy_st-o5FMiPHUTywrcXkEFba0-ANY1vXmrhZCTjTJLhUO5BM-BJHKzFitsraaPEoR1dZ26ZNDRpgM3DyujYXI1WB3taO9NoWbQdq9zBumE02Qjt3zObGMyO_kDR0k2JmBHmyQB1VRBAHqFA7sU3K9xhsWvDRQ70KQQSOu7AL6zMcgby8dRomDE0HUDZ0CjO9MJcjWWTtZ-N5CcgZ-rNzDNvbq_i80KXeZG3fYX-QYm6es0BelG9WxKgwvyU192umZG51xA37pDcT6T2bednYs9yjZHRT7alERAwS2V_n_mXTi31gFWp0FQtNPXKksPKXsyErsn0PY2gyijxR_UzLy0)
![image](https://github.com/ornech/gestion_stage/assets/101867500/7385ad63-615d-4331-8cde-660be07d7431)


``` mermaid
flowchart TD
    A[Etudiant] --> B(recherche une entreprise) 
    B --> C(enregistre une entreprise)
    C --> D(enregistre un contact)
    D --> E{Postule}
    E  -->|refusé| B
    E  -->|accepté| F(Création d'un stage)
    
```

