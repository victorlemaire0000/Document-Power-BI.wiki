# 1) Variabiliser l'accès à un fichier Excel en local via les paramètres dans Power Query
La première étape est de copier le chemin d'accès du fichier en local<br>
Ensuite, il faut créer un paramètre et coller le chemin d'accès

<img width="566" height="430" alt="image" src="https://github.com/user-attachments/assets/e747eda3-c19b-4a5d-952f-17145739b7ff" /><br>
Enfin, il faut remplacer le chemin en local (ex: C:\Users\Victor.LEMAIRE\OneDrive - XL Group SA\Documents\Documents\Dossier perso\Power_BI\Inspection_chantier.xlsx) par le nom du paramètre (ex: chemin_acces_fichier)
<img width="1145" height="446" alt="image" src="https://github.com/user-attachments/assets/21e0f049-fbf2-47b0-98c5-1b1af26686f3" /><br>
Pour plus d'explication, voir la vidéo <https://www.youtube.com/watch?v=XZi2KoiJMnA&t=207s>

# 2) Configurer l’actualisation incrémentielle et les données en temps réel

https://learn.microsoft.com/fr-fr/power-bi/connect-data/incremental-refresh-configure

Dans Définir les plages d’actualisation et d’importation,>Actualisez de manière incrémentielle cette table en déplaçant le curseur sur Activé. Si le curseur est désactivé, cela signifie que l’expression Power Query pour la table n’inclut pas de filtre basé sur les paramètres RangeStart et RangeEnd.

Dans Archiver les données à partir de, spécifiez la période de stockage historique que vous souhaitez inclure dans le modèle. Toutes les lignes dont les dates sont comprises dans cette période sont chargées dans le modèle du service, sauf si d’autres filtres s’appliquent.

Dans l’actualisation incrémentielle des données à partir de, spécifiez la période d’actualisation. Toutes les lignes dont les dates sont comprises dans cette période sont actualisées dans le modèle chaque fois qu’une opération d’actualisation manuelle ou planifiée est effectuée par le service Power BI.

<img width="770" height="877" alt="image" src="https://github.com/user-attachments/assets/20d1451d-145b-4733-b1b6-e41d144f5092" />