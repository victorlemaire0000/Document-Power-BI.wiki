# Automatisation d'extraction de données d'un PDF, remplissage d'une SharePoint List et matcher le planning avec le réalisé

<img width="137" height="605" alt="image" src="https://github.com/user-attachments/assets/7c02d14d-c8d6-470d-ab4a-8bd646beb5d2" />

# Automatisation de l'envoi d'un email via Artefact Claude

## 1. Créer le déclencheur HTTP

Ajouter l'action **Lorsqu'une requête HTTP est reçue**.

- Définir le schéma JSON attendu.
- Copier l'**URL HTTP** générée par Power Automate.

> ⚠️ Cette URL doit être collée dans le code Claude afin que Claude puisse appeler le flux Power Automate.

---

## 2. Ajouter l'action "Analyser JSON"

Configurer l'action **Analyser JSON** avec le schéma défini précédemment.

Cette étape permet de récupérer les champs transmis par Claude :

- firstName
- lastName
- date
- time
- score
- maxScore

---

## 3. Ajouter l'action "Envoyer un e-mail (V2)"

Configurer l'action Outlook **Envoyer un e-mail (V2)**.

Utiliser les champs issus de l'étape **Analyser JSON** pour construire le contenu du message.

---

## Flux final

```text
Claude
  ↓
URL HTTP Power Automate
  ↓
Analyser JSON
  ↓
Envoyer un e-mail (V2)
  ↓
Destinataire
```

<img width="1017" height="825" alt="image" src="https://github.com/user-attachments/assets/b719f669-feeb-4e13-a06d-7895cf779474" />

<img width="999" height="853" alt="image" src="https://github.com/user-attachments/assets/c85a83c7-4681-4945-8ab6-71e8574d5477" />

 