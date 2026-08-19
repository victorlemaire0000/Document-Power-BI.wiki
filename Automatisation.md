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

<img width="1040" height="859" alt="image" src="https://github.com/user-attachments/assets/b719f669-feeb-4e13-a06d-7895cf779474" />

<img width="999" height="853" alt="image" src="https://github.com/user-attachments/assets/c85a83c7-4681-4945-8ab6-71e8574d5477" />

# Quiz Sécurité — Documentation

Bienvenue sur le wiki du **Quiz Sécurité** (passeport sécurité ArcelorMittal / XLG).

Ce projet est un fichier HTML autonome, distribué directement aux collègues (pas d'hébergement web), qui envoie automatiquement les résultats par email et les enregistre dans un Google Sheets de suivi.

## Sommaire

- [[Architecture]] — vue d'ensemble des 3 briques et de leurs échanges
- [[Partage et distribution|Partage]] — comment diffuser le fichier aux utilisateurs
- [[Intégration Google Sheets|Sheets]] — script Apps Script et déploiement
- [[Envoi email (Power Automate)|Email]] — webhook, schéma attendu, limites connues
- [[Dépannage|Debug]] — problème connu (erreur 400) et procédure de diagnostic

## État actuel

⚠️ Problème connu en cours de résolution : l'envoi automatique d'email via Power Automate renvoie une erreur **400 (Bad Request)** — voir la page [[Dépannage|Debug]] pour le détail et la procédure de test.

# Architecture

Le projet repose sur 3 briques indépendantes, sans backend commun ni hébergement web :

![Architecture](img/archi.svg)

À la fin du quiz, `finishQuiz()` appelle `sendResultsAutomatically()`, qui envoie 2 requêtes `fetch()` en parallèle (mode `no-cors`) : une vers Google Apps Script, une vers Power Automate.

## Le payload envoyé

À chaque fin de quiz, `buildResultsPayload()` construit un objet JSON envoyé identiquement aux deux webhooks :

\`\`\`json
{
  "firstName": "...",
  "lastName": "...",
  "date": "19/08/2026",
  "time": "10:00",
  "score": 20,
  "maxScore": 40,
  "correctCount": 1,
  "totalQuestions": 2,
  "subject": "Résultats Quiz Sécurité — ...",
  "bodyHtml": "<div>...</div>",
  "wrongAnswers": [
    { "question": "...", "correctAnswer": "..." }
  ]
}
\`\`\`

## Point d'attention important : `mode: 'no-cors'`

Les deux appels `fetch()` utilisent `mode: 'no-cors'` pour éviter une requête preflight que ni Power Automate ni Apps Script ne gèrent nativement. Conséquence : **la réponse est opaque**, le JavaScript ne peut pas lire le vrai code HTTP retourné. Le code considère donc la requête comme "réussie" dès qu'il n'y a pas eu d'erreur réseau — même si le serveur distant a en réalité rejeté la requête (ex. 400).

C'est la cause du problème documenté dans [[Dépannage|Debug]] : le message "✓ Résultats transmis" peut s'afficher alors que l'email n'est jamais parti.

# Partage et distribution

Le quiz est un **fichier HTML unique**, sans dépendance serveur. Il n'est lié à aucun compte : c'est un fichier statique comme un PDF ou un .docx.

## Comment le diffuser

N'importe quel canal de transfert de fichier fonctionne : pièce jointe email, Teams / SharePoint / OneDrive, clé USB.

La personne qui le reçoit télécharge le fichier puis double-clique dessus : il s'ouvre dans son navigateur par défaut, en local (URL de type `file:///C:/Users/.../quiz2.html`).

## Limite connue : les images des questions

Certaines questions référencent des images (`assets/nom-image.png`). Le fichier HTML pointe vers un dossier `assets/` relatif à son propre emplacement. Si ce dossier n'est pas fourni à côté du `.html`, les images ne se chargent pas (erreur console `ERR_FILE_NOT_FOUND`) — le quiz reste toutefois fonctionnel, seules les illustrations manquent.

Deux options pour corriger ça :
1. Distribuer le dossier `assets/` en même temps que le `.html` (ex. dans un `.zip`), en conservant la structure de dossier.
2. Embarquer les images directement dans le HTML en base64 (`data:` URI) pour n'avoir qu'un seul fichier à distribuer.

## Aucun lien avec un compte

Ouvrir le fichier ne déclenche jamais de connexion vers Claude, Anthropic, ou un quelconque compte : c'est du HTML/CSS/JS statique qui s'exécute entièrement dans le navigateur du destinataire.

# Intégration Google Sheets

Chaque résultat de quiz est enregistré comme une nouvelle ligne dans un Google Sheets de suivi, via une **Google Apps Script Web App**.

## Où vit ce code

Ce n'est **pas** dans le fichier `quiz2.html`. C'est un projet Apps Script séparé, attaché à la Google Sheet (menu **Extensions → Apps Script**). Le HTML ne contient que l'URL de déploiement, dans la constante `SHEETS_WEBHOOK_URL`.

> ⚠️ À faire : coller ici le vrai code actuellement déployé. Le script ci-dessous est un modèle de référence correspondant au payload envoyé par le quiz — à comparer avec l'existant.

## Script de référence

\`\`\`javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName("Résultats");
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    new Date(),
    data.firstName,
    data.lastName,
    data.date,
    data.time,
    data.score,
    data.maxScore,
    data.correctCount,
    data.totalQuestions,
    JSON.stringify(data.wrongAnswers)
  ]);

  return ContentService
    .createTextOutput(JSON.stringify({ status: "ok" }))
    .setMimeType(ContentService.MimeType.JSON);
}
\`\`\`

## Déploiement

1. Dans le projet Apps Script : **Déployer → Nouveau déploiement**.
2. Type : **Application Web**.
3. Exécuter en tant que : **Moi**.
4. Qui a accès : **Tout le monde** (indispensable — la requête part d'un fichier local, sans compte Google authentifié).
5. Copier l'URL générée (se termine par `/exec`) dans `SHEETS_WEBHOOK_URL`.

## Point d'attention

L'appel se fait en `mode: 'no-cors'` : impossible de vérifier côté JavaScript que l'écriture a bien fonctionné. Le plus fiable reste de contrôler directement la Sheet après un test, ou l'historique d'exécution du script.

# Envoi email (Power Automate)

L'email de résultats (à Claire et Kevin) part via un **trigger HTTP Power Automate**.

## Où vit ce flow

Géré dans [Power Automate](https://make.powerautomate.com) (**Mes flows**). Le fichier `quiz2.html` ne contient que l'URL du déclencheur, dans `RESULTS_WEBHOOK_URL`.

## Deux façons d'envoyer l'email

| Méthode | Déclenchement | Fiabilité |
|---|---|---|
| Automatique | `sendResultsAutomatically()`, fin du quiz | `fetch` en `no-cors` — réponse illisible, le "✓ transmis" ne garantit rien |
| Manuel | Bouton "Renvoyer les résultats" → `mailto:` | Nécessite un client mail configuré + clic "Envoyer" manuel |

## Schéma attendu par le trigger

Le déclencheur valide le corps de la requête contre un schéma JSON généré à sa création. Le payload envoyé contient :

\`\`\`
firstName, lastName, date, time, score, maxScore,
correctCount, totalQuestions, subject, bodyHtml, wrongAnswers
\`\`\`

Si ce schéma ne correspond pas exactement, le trigger renvoie **400** — voir [[Dépannage|Debug]].

## Comment vérifier/corriger le schéma

1. Ouvrir le flow dans Power Automate.
2. Cliquer sur le déclencheur ("Quand une requête HTTP est reçue").
3. **Utiliser l'exemple de charge utile pour générer le schéma**, coller l'exemple JSON ci-dessus.
4. Enregistrer, retester.
 