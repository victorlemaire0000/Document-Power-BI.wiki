# 1) Comment faire du versionning dans Power BI

Installer Git et Github et VS code

Sauvegarder les fichiers en "pibp"

https://www.youtube.com/watch?v=FersORVL4lk

# 2) Table qui permet de trier les dates par ordre décroissant
`Table_Date = 
FILTER(
    ADDCOLUMNS(
        CALENDAR(DATE(2022, 1, 1), TODAY()),  -- Plage de dates du 1er janvier 2022 jusqu'à aujourd'hui
        "Année", YEAR([Date]),
        "Mois", MONTH([Date]),
        "Nom du Mois", FORMAT([Date], "MMMM"),
        "Jour", DAY([Date]),
        "Jour Semaine", WEEKDAY([Date], 2),  -- Jour de la semaine (1 = Lundi, 7 = Dimanche)
        "Diff_Aujourd'hui", DATEDIFF([Date], TODAY(), DAY)  -- Colonne pour trier en ordre décroissant
    ),
    [Jour Semaine] <= 5  -- Filtre pour exclure les samedis (6) et dimanches (7)
)`

# 3) Obtenir des informations sur les colonnes d'une table

Il faut cliquer sur la vue DAX et ensuite sélectionner la table, les requêtes rapides puis afficher les statistiques de colonne.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ea6d5278-be68-4130-a26c-568737db3698" />

# 4) Profiler des données dans Power BI (Rechercher les anomalies des données et les statistiques des données)

Cliquez sur Afficher dans le ruban, puis vous avez le choix entre plusieurs options sous Aperçu des données. Pour comprendre les anomalies et les statistiques des données, sélectionnez les options Distribution des colonnes, Qualité de la colonne et Profil de colonne. L’illustration suivante montre les statistiques qui s’affiche.

Les paramètres Qualité de la colonne et Distribution des colonnes sont illustrés dans les graphiques au-dessus des colonnes de données. Le paramètre Qualité de la colonne affiche les pourcentages de données valides, erronées et vides. Dans une situation idéale, vous souhaitez que 100 % des données soient valides.

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/c541f8cd-b8a6-4b33-9c27-518d3854f091" />