# 1) RLS (Row-Level Security)
Pour définir des rôles de sécurité :
1. Importez les données dans votre rapport Power BI Desktop ou configurez une connexion DirectQuery.
2. Sous l’onglet **Modélisation**, sélectionnez **Gérer les rôles**.

# 2) OLS (Object-Level Security)

Pour définir des rôles de sécurité :
1. Importez les données dans votre rapport Power BI Desktop ou configurez une connexion DirectQuery.
2. Sous l’onglet **Modélisation**, sélectionnez **Gérer les rôles**.

![powerbi-desktop-security.png](attachment:0561c7ef-9082-48e3-bdac-c27b9bcd17aa:powerbi-desktop-security.png)

Dans la fenêtre **Gérer les rôles**, sélectionnez **Nouveau** pour créer un rôle.

![powerbi-security-newrole.png](attachment:9548e211-6561-478d-99f8-796cb2b5306b:powerbi-security-newrole.png)

Sous **Rôles**, fournissez un nom pour le rôle, puis sélectionnez Entrée.

![powerbi-security-renamerole.png](attachment:1949711b-5032-48f2-a236-4ab7b9d0ce7a:powerbi-security-renamerole.png)

1. Sous **Sélectionner des tables**, sélectionnez la table à laquelle vous souhaitez appliquer un filtre de sécurité au niveau des lignes.
2. Sous **Filtrer les données**, utilisez l’éditeur par défaut pour définir vos rôles. Les expressions créées retournent une valeur true ou false.

![powerbi-security-defaulteditor.png](attachment:3a94c058-8a86-403c-95ca-b32bcb21d59b:powerbi-security-defaulteditor.png)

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

![powerbi-security-daxeditor.png](attachment:831df8ba-aea9-4fd5-b993-1fad5145886b:powerbi-security-daxeditor.png)