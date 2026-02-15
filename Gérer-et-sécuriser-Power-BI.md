# 1) RLS (Row-Level Security) / SNL en fr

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

Dans le service Power BI, accédez à la page Sécurité en sélectionnant le menu Plus d’options (...) pour le modèle sémantique et affectez des membres ou des groupes à leurs rôles appropriés.

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/a6ee8c68-8f1c-4c67-a03f-60e496e417ec" />

<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/77d21b26-12f2-4484-a1b7-a7a19cd7f8b4" />


# 2) OLS (Object-Level Security) / SNO en fr

La sécurité au niveau des objets (OLS) permet aux auteurs de modèles de sécuriser des tables ou des colonnes spécifiques à partir des visionneuses de rapports. Par exemple, une colonne qui contient des données personnelles peut être restreinte pour que seuls certains visiteurs puissent la consulter et interagir avec elle. Par ailleurs, vous pouvez également restreindre les noms d’objet et les métadonnées. Cette couche de sécurité ajoutée empêche les utilisateurs sans les niveaux d’accès appropriés de découvrir des informations personnelles critiques ou sensibles telles que les données personnelles des employés ou des documents financiers. Pour les visiteurs qui n’ont pas l’autorisation nécessaire, les tables ou les colonnes sécurisées n’existent pas.

## Créer un rapport qui utilise OLS

Comme la sécurité au niveau des lignes (RLS), OLS est également défini au sein des rôles de modèle. Actuellement, vous ne pouvez pas créer de définitions OLS en mode natif dans Power BI Desktop. Pour créer des rôles sur des modèles sémantiques Power BI Desktop, utilisez des [outils externes](https://learn.microsoft.com/fr-fr/power-bi/transform-model/desktop-external-tools) comme l’[Éditeur tabulaire](https://tabulareditor.com/).

1. Dans Power BI Desktop, créez un rôle qui définit notre règle OLS.

2. Dans le ruban Outils externes , sélectionnez Éditeur tabulaire. Si vous ne voyez pas le bouton Éditeur tabulaire, installez le [programme](https://tabulareditor.com/). Lorsque vous êtes ouvert, l’éditeur tabulaire se connecte automatiquement à votre modèle.

<img width="625" height="175" alt="image" src="https://github.com/user-attachments/assets/856e6de2-7de1-4f10-897d-1b8b4e40dcef" />

3. Dans la vue Modèle , sélectionnez le menu déroulant sous Rôles. Le rôle qu'on a créé à l’étape 1 s’affichent.

<img width="833" height="577" alt="image" src="https://github.com/user-attachments/assets/2635531c-dc28-4de3-b0f8-1b56dc4fcf94" />

4. Sélectionnez le rôle pour lequel vous voulez activer une définition OLS et développez les Autorisations de table.

<img width="928" height="344" alt="image" src="https://github.com/user-attachments/assets/fd9476cd-4fb4-4f98-9bfb-c705b44732cf" />

5. Définissez les autorisations pour la table ou la colonne sur Aucune ou Lire.

Aucun : OLS est appliqué et la table ou la colonne est masquée de ce rôle. Lecture : la table ou la colonne est visible pour ce rôle.

**Pour sécuriser la table entière** : Définissez les catégories sous Autorisations de table sur Aucun.

<img width="900" height="300" alt="image" src="https://github.com/user-attachments/assets/382cb34c-ba94-4d27-8a7c-537e63918bcf" />

**1er méthode pour sécuriser une colonne spécifique** : Sélectionnez la catégorie et définissez la Sécurité au niveau des objets sur Aucune.

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/36ff9427-f324-4b54-92fd-834ecec8680e" />

**2e méthode pour sécuriser une colonne spécifique**

Lors de la première ouverture de la vue TMDL, l’éditeur de code est vide. Vous pouvez scripter tout objet de modèle sémantique tel qu’une table, une mesure, une colonne ou un rôle en sélectionnant les objets dans le volet Données (sachant que vous pouvez trouver le Rôle dans la vue Modèle) et en les faisant glisser dans l’éditeur de code.

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/0eef5f3e-adfd-47f7-bbff-bdcf5f56111b" />

Par défaut, l’accès à l’ensemble des tables et colonnes de modèle n’est pas limité. Vous pouvez définir cet accès sur Aucun ou Lecture. Lorsque l’accès est défini sur Aucun, les utilisateurs associés au rôle ne peuvent pas accéder à l’objet. Lorsque l’accès est défini sur Lecture, les utilisateurs associés au rôle peuvent accéder à l’objet. Lorsque vous limitez l’accès à des colonnes spécifiques, vérifiez que l’accès à la table n’est pas défini sur Aucun.

Après avoir ajouté les règles OLS, vous pouvez publier le modèle dans le service Power BI. Mappez les comptes et les groupes de sécurité aux rôles à l’aide du même processus pour la RLS.

`createOrReplace
        role 'All Employees (no HR)'
              tablePermission Employee
                    columnPermission Salary = none`

6. Après avoir défini OLS pour les rôles, enregistrez vos modifications.

<img width="541" height="387" alt="image" src="https://github.com/user-attachments/assets/c63eb0d0-bd2d-4c0b-9333-fe81cb4dbd06" />

7. Dans Power BI Desktop, publiez votre modèle sémantique sur le service Power BI.

8. Dans le service Power BI, accédez à la page Sécurité en sélectionnant le menu Plus d’options (...) pour le modèle sémantique et affectez des membres ou des groupes à leurs rôles appropriés.

Les règles OLS sont désormais définies. Les utilisateurs sans l’autorisation requise reçoivent un message indiquant que le champ est introuvable pour tous les visuels de rapport à l’aide de ce champ.