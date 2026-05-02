---
description: Pose des questions Q&A interactives (flèches + entrée) pour cadrer un sujet, une décision ou un plan. Utilise AskUserQuestion pour la sélection guidée.
argument-hint: [contexte/sujet à transformer en Q&A]
allowed-tools:
  - AskUserQuestion
  - Read
  - Glob
  - Grep
  - Bash
---

Tu transformes le sujet fourni en argument en une série de questions Q&A interactives via l'outil `AskUserQuestion` (sélection flèches + entrée).

## Argument

`$ARGUMENTS` — contexte/sujet à clarifier. Peut être :
- une demande floue ("je veux refacto le router")
- un fichier/chemin à analyser avant de questionner
- une décision à cadrer ("choisir une lib de date")
- vide → demande d'abord à l'utilisateur ce qu'il veut clarifier

## Procédure

### 1. Comprendre le sujet

- Si `$ARGUMENTS` mentionne un fichier/dossier : lis-le pour contextualiser.
- Si vague : reformule mentalement ce que l'utilisateur cherche à décider.
- Si vide : pose **une seule** question d'ouverture pour identifier le sujet.

### 2. Identifier les axes de décision

Liste mentalement les **dimensions** où une décision/préférence est nécessaire pour avancer. Exemples :
- approche technique (lib X vs Y vs maison)
- périmètre (minimal vs complet)
- contraintes (perf, compat, simplicité)
- style (sync vs async, OO vs fonctionnel)

Garde uniquement les axes où **l'utilisateur a un vrai choix** — pas les évidences.

### 3. Formule∆r les questions

Règles strictes pour `AskUserQuestion` :
- **1 à 4 questions max par appel** (l'outil refuse au-delà)
- **2 à 4 options par question**, mutuellement exclusives (sauf `multiSelect: true`)
- **Header ≤ 12 caractères** (chip affiché)
- **Pas d'option "Other"** — ajoutée automatiquement
- Si tu recommandes une option : mets-la en **première position** et suffixe `(Recommandé)`
- `description` de chaque option : explique le trade-off concrètement
- Utilise `preview` (single-select uniquement) si comparaison visuelle utile : maquette ASCII, snippet de code, diagramme

### 4. Itérer si besoin

Après réponse :
- Si une réponse ouvre de nouvelles questions → relance `AskUserQuestion` avec le batch suivant
- Si tout est clair → produis une **synthèse concise** des choix retenus
- Ne pose **jamais** de question dont la réponse est déjà déductible du contexte

### 5. Sortie finale

Synthèse en 3-6 lignes max :
- Décisions retenues
- Implications immédiates (1 phrase)
- Prochaine action suggérée (si pertinent)

Pas de récap verbeux. Pas de répétition des questions.

## Règles

- **Sacrifie la grammaire pour la concision** dans les questions et options.
- **Pas de questions de confirmation** ("Tu veux vraiment ?") — fais confiance au choix.
- **Pas de questions binaires triviales** si une décision plus riche est possible.
- **Group les questions liées** dans un même appel (jusqu'à 4) pour limiter les allers-retours.
- **Stop dès que tu as ce qu'il faut** — ne pose pas de questions pour le sport.

## Exemple

Argument : `migrer le state global de Pinia vers une autre solution`

Appel `AskUserQuestion` :
- Q1 (header: "Cible") : "Quelle solution remplace Pinia ?" → options : Vuex 5 / Composables maison / Zustand-like / Garder Pinia mais refacto
- Q2 (header: "Périmètre") : "Migration tout-en-un ou progressive ?" → options : Big bang / Store par store / Nouveau code only
- Q3 (header: "Persistence") : "Persister le state ?" → options : localStorage / IndexedDB / Aucun

Synthèse : "Composables maison, migration progressive store par store, pas de persistence. Prochaine étape : extraire `useUserStore` en composable."
