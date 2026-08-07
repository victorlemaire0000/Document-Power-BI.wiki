# Automatisation d'extraction de données d'un PDF, remplissage d'une SharePoint List et matcher le planning avec le réalisé

<img width="137" height="605" alt="image" src="https://github.com/user-attachments/assets/7c02d14d-c8d6-470d-ab4a-8bd646beb5d2" />

# Automatisation de l'envoi d'un email via Artefact Claude

Étapes du flux Power Automate
1. Créer le déclencheur HTTP

Ajouter l'action "Lorsqu'une requête HTTP est reçue".

Dans cette étape :

Définir le schéma JSON attendu.
Copier l'URL HTTP générée par Power Automate.

⚠️ Cette URL devra être collée dans le code Claude afin que Claude puisse envoyer les données vers le flux Power Automate.

Exemple :

{
  "firstName": "Jean",
  "lastName": "Dupont",
  "date": "2026-08-07",
  "time": "14:00",
  "score": 85,
  "maxScore": 100
}

2. Configurer l'action "Analyser JSON"

Ajouter l'action Analyser JSON.

Cette étape permet de :

Lire les données reçues depuis Claude.
Vérifier que le format est conforme au schéma défini.
Rendre les champs disponibles dans le reste du flux.

Champs utilisés :

firstName
lastName
date
time
score
maxScore

3. Ajouter l'action "Envoyer un e-mail (V2)"

Configurer l'action Outlook Envoyer un e-mail (V2).

4. Intégration avec Claude

Dans le code de Claude :

Récupérer l'URL HTTP du déclencheur Power Automate.
La coller dans la variable ou le paramètre d'appel API prévu à cet effet.
Envoyer les données au format JSON vers cette URL.

<img width="1017" height="825" alt="image" src="https://github.com/user-attachments/assets/b719f669-feeb-4e13-a06d-7895cf779474" />

<img width="999" height="853" alt="image" src="https://github.com/user-attachments/assets/c85a83c7-4681-4945-8ab6-71e8574d5477" />

 