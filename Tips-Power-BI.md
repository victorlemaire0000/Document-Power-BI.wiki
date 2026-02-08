# 1) Table qui permet de trier les dates par ordre décroissant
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

# 2) Obtenir des informations sur les colonnes d'une table

Il faut cliquer sur la vue DAX et ensuite sélectionner la table, les requêtes rapides puis afficher les statistiques de colonne.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ea6d5278-be68-4130-a26c-568737db3698" />
