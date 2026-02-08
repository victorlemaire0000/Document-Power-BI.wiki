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

a sécurité au niveau des objets (OLS) permet aux auteurs de modèles de sécuriser des tables ou des colonnes spécifiques à partir des visionneuses de rapports. Par exemple, une colonne qui contient des données personnelles peut être restreinte pour que seuls certains visiteurs puissent la consulter et interagir avec elle. Par ailleurs, vous pouvez également restreindre les noms d’objet et les métadonnées. Cette couche de sécurité ajoutée empêche les utilisateurs sans les niveaux d’accès appropriés de découvrir des informations personnelles critiques ou sensibles telles que les données personnelles des employés ou des documents financiers. Pour les visiteurs qui n’ont pas l’autorisation nécessaire, les tables ou les colonnes sécurisées n’existent pas.

Créer un rapport qui utilise OLS
Comme la sécurité au niveau des lignes (RLS), OLS est également défini au sein des rôles de modèle. Actuellement, vous ne pouvez pas créer de définitions OLS en mode natif dans Power BI Desktop. Pour créer des rôles sur des modèles sémantiques Power BI Desktop, utilisez des [outils externes](https://learn.microsoft.com/fr-fr/power-bi/transform-model/desktop-external-tools) comme l’[Éditeur tabulaire](https://tabulareditor.com/).

Configurer la sécurité au niveau objet avec l’éditeur tabulaire
Dans Power BI Desktop, [créez le modèle](https://learn.microsoft.com/fr-fr/fabric/security/service-admin-row-level-security#define-roles-and-rules-in-power-bi-desktop) et les rôles qui définissent vos règles OLS.

Dans le ruban Outils externes , sélectionnez Éditeur tabulaire. Si vous ne voyez pas le bouton Éditeur tabulaire, installez le [programme](https://tabulareditor.com/). Lorsque vous êtes ouvert, l’éditeur tabulaire se connecte automatiquement à votre modèle.

Capture d’écran du menu Outils externes.

Dans la vue Modèle , sélectionnez le menu déroulant sous Rôles. Les rôles que vous avez créés à l’étape 1 s’affichent.

Capture d’écran des noms de rôle affichés sous le dossier Rôles dans la vue Modèle.

Sélectionnez le rôle pour lequel vous voulez activer une définition OLS et développez les Autorisations de table.

Capture d’écran montrant où accéder aux autorisations de table pour OLS.

Définissez les autorisations pour la table ou la colonne sur Aucune ou Lire.

Aucun : OLS est appliqué et la table ou la colonne est masquée de ce rôle. Lecture : la table ou la colonne est visible pour ce rôle.

[Pour sécuriser la table entière](https://learn.microsoft.com/fr-fr/fabric/security/service-admin-object-level-security?tabs=table#tabpanel_1_table)
[Pour sécuriser une colonne spécifique](https://learn.microsoft.com/fr-fr/fabric/security/service-admin-object-level-security?tabs=table#tabpanel_1_column)
Définissez les catégories sous Autorisations de table sur Aucun.

Capture d’écran de la définition de la règle OLS sur Aucune pour la table entière.

Après avoir défini OLS pour les rôles, enregistrez vos modifications.

Capture d’écran de l’enregistrement des définitions de rôle.

Dans Power BI Desktop, publiez votre modèle sémantique sur le service Power BI.

Dans le service Power BI, accédez à la page Sécurité en sélectionnant le menu Plus d’options (...) pour le modèle sémantique et affectez des membres ou des groupes à leurs rôles appropriés.

Les règles OLS sont désormais définies. Les utilisateurs sans l’autorisation requise reçoivent un message indiquant que le champ est introuvable pour tous les visuels de rapport à l’aide de ce champ.

Capture d’écran du message d’erreur indiquant que cette colonne est introuvable ou ne peut pas être utilisée dans cette expression.