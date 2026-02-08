# Configurer l’actualisation incrémentielle et les données en temps réel

https://learn.microsoft.com/fr-fr/power-bi/connect-data/incremental-refresh-configure

Dans Définir les plages d’actualisation et d’importation,>Actualisez de manière incrémentielle cette table en déplaçant le curseur sur Activé. Si le curseur est désactivé, cela signifie que l’expression Power Query pour la table n’inclut pas de filtre basé sur les paramètres RangeStart et RangeEnd.

Dans Archiver les données à partir de, spécifiez la période de stockage historique que vous souhaitez inclure dans le modèle. Toutes les lignes dont les dates sont comprises dans cette période sont chargées dans le modèle du service, sauf si d’autres filtres s’appliquent.

Dans l’actualisation incrémentielle des données à partir de, spécifiez la période d’actualisation. Toutes les lignes dont les dates sont comprises dans cette période sont actualisées dans le modèle chaque fois qu’une opération d’actualisation manuelle ou planifiée est effectuée par le service Power BI.

<img width="770" height="877" alt="image" src="https://github.com/user-attachments/assets/20d1451d-145b-4733-b1b6-e41d144f5092" />
