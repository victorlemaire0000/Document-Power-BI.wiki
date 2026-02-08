# 1) RLS (Row-Level Security)

Pour définir des rôles de sécurité :
1. Importez les données dans votre rapport Power BI Desktop ou configurez une connexion DirectQuery.
2. Sous l’onglet **Modélisation**, sélectionnez **Gérer les rôles**.

<img width="886" height="128" alt="image" src="https://github.com/user-attachments/assets/6a253460-6a06-4c71-bf00-a56e78ce8489" />

Dans la fenêtre **Gérer les rôles**, sélectionnez **Nouveau** pour créer un rôle.

<img width="624" height="359" alt="image" src="https://github.com/user-attachments/assets/4864b69c-8589-4a4d-8da1-cafa30bee60d" />

Sous **Rôles**, fournissez un nom pour le rôle, puis sélectionnez Entrée.

<img width="195" height="153" alt="image" src="https://github.com/user-attachments/assets/126996b9-9fad-48d0-81dc-b2f6a3778097" />

1. Sous **Sélectionner des tables**, sélectionnez la table à laquelle vous souhaitez appliquer un filtre de sécurité au niveau des lignes.
2. Sous **Filtrer les données**, utilisez l’éditeur par défaut pour définir vos rôles. Les expressions créées retournent une valeur true ou false.

<img width="624" height="361" alt="image" src="https://github.com/user-attachments/assets/8bbc3b74-3de3-4c9d-8c1c-5a9eb881743c" />

Si vous le souhaitez, sélectionnez **Basculer vers l’éditeur DAX** pour passer à l’éditeur DAX afin de définir votre rôle. Les expressions DAX renvoient une valeur true ou false. Par exemple : `[Entity ID] = “Value”`. L’éditeur DAX est complet avec la saisie semi-automatique pour les formules (IntelliSense). Vous pouvez sélectionner la coche au-dessus de la zone d’expression pour valider l’expression et la touche X au-dessus de la zone d’expression pour rétablir les modifications.

```jsx
IF (
    USERPRINCIPALNAME() IN 
        {
            "victor.lemaire@xlg.eu",
            "denis.lories@xlg.eu", 
            "digital@xlg.eu"
        },
    TRUE(),  // Accès global pour les utilisateurs spécifiés
    USERPRINCIPALNAME() = Roles[email]  // Filtrage standard par utilisateur
)
```

<img width="624" height="369" alt="image" src="https://github.com/user-attachments/assets/32ae9b13-6418-4a2f-84b6-55163c652362" />

# 2) OLS (Object-Level Security)