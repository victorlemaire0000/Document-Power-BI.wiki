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

# 2) Variabiliser l'accès à un fichier Excel en local via les paramètres dans Power Query
La première étape est de copier le chemin d'accès du fichier en local<br>
Ensuite, il faut créer un paramètre et coller le chemin d'accès

<img width="566" height="430" alt="image" src="https://github.com/user-attachments/assets/e747eda3-c19b-4a5d-952f-17145739b7ff" /><br>
Enfin, il faut remplacer le chemin en local (ex: C:\Users\Victor.LEMAIRE\OneDrive - XL Group SA\Documents\Documents\Dossier perso\Power_BI\Inspection_chantier.xlsx) par le nom du paramètre (ex: chemin_acces_fichier)
<img width="1145" height="446" alt="image" src="https://github.com/user-attachments/assets/21e0f049-fbf2-47b0-98c5-1b1af26686f3" /><br>
Pour plus d'explication, voir la vidéo <https://www.youtube.com/watch?v=XZi2KoiJMnA&t=207s>

# 3) Versioning Power BI

# 4) RLS (Row-Level Security)
Pour définir des rôles de sécurité :
1. Importez les données dans votre rapport Power BI Desktop ou configurez une connexion DirectQuery.
2. Sous l’onglet **Modélisation**, sélectionnez **Gérer les rôles**.

# 5) OLS (Object-Level Security)