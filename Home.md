# Table qui permet de trier les dates par ordre décroissant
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

# Variabiliser l'accès à un fichier Excel en local via les paramètres dans Power Query
<img width="566" height="430" alt="image" src="https://github.com/user-attachments/assets/e747eda3-c19b-4a5d-952f-17145739b7ff" />
<img width="754" height="563" alt="image" src="https://github.com/user-attachments/assets/eb25a9cc-ac3a-4f45-8e02-50a54a3a3b4f" />

