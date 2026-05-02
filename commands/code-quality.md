---
description: Audit qualité de code sur le diff courant — longueur, nommage, nesting, conventions Nuxt/Vue, effets de bord. Produit CODE-QUALITY.md format /cso.
argument-hint: [base-branch]
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - Edit
---

Audite le diff `BRANCH` vs `BASE`. Produit `CODE-QUALITY.md` (checkboxes) + sortie terminale `/review`-style.

## Checkboxes

- `[ ]` open · `[x]` à corriger (humain seul) · `[~]` AUTO-FIXED
- Coche `[x]` → `/implement-task CODE-QUALITY.md`

---

## Étape 1 — Base

```bash
BASE=${1:-}
[ -z "$BASE" ] && BASE=$(gh pr view --json baseRefName -q .baseRefName 2>/dev/null) \
  || BASE=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||') \
  || BASE=main
BRANCH=$(git branch --show-current)
git fetch origin "$BASE" --quiet 2>/dev/null || true
```

Si `BRANCH == BASE` ou diff vide → afficher `Rien à auditer.` et stop.

## Étape 2 — Diff

```bash
git diff origin/$BASE
```

N'inspecte que les lignes `+`. Ignore suppressions pures.

---

## Étape 3 — Critères

Pour chaque violation : `file:line` · sévérité · confiance · catégorie · description · recommandation.

- **Sévérité** : `CRIT` (bloque merge) · `HIGH` (forte, isolée) · `MED` (amélioration).
- **Confiance** 1–10 : 9–10 vérifié · 7–8 pattern fiable · 5–6 → `Status: TENTATIVE` + `(verify)` · <5 → exclu.

### 3.1 Length

- Fonction > 20 lignes effectives (hors commentaires/blanks) → `CRIT` "découper".
- 16–20 → `MED` "approche limite".
- Composant Vue > 150 lignes → `CRIT` "extraire sous-composants".

### 3.2 Order

Caller doit précéder callee. Sinon → `MED` "réordonner".

### 3.3 Naming

Termes interdits **non qualifiés** : `process`, `handle`, `manage`, `do`, `perform`, `execute`, `run`, `work`, `object`, `thing`, `item`, `stuff`, `task`, `operation`, `content`, `data`, `info`, `util`.
→ `CRIT` "renommer selon action+domaine (ex: `filterActiveSubscriptions`)".
Exception : qualifié (`PaymentRetryHandler`, `userProfileData`) OK.

### 3.4 Nuxt 3 / Vue

- Options API → `CRIT` (utiliser `<script setup lang="ts">`).
- `any` explicite → `CRIT`.
- Texte hardcodé dans template Vue → `CRIT` (passer par `@/locales/fr.ts`).
- Préfixe `<Ui...>` sur balises shadcn → `MED`.
- Couleurs hex/rgb hardcodées → `MED` (variables CSS `@/assets/css/tailwind.css`).
- `ref`/`reactive` globaux hors composable/Pinia → `MED`.

### 3.5 YAGNI / DRY / KISS

- Helper appelé 1× → `MED` "inline".
- Code mort (var/import non utilisés) → `CRIT`.
- Commentaire qui paraphrase le code → `MED` "supprimer".

### 3.6 Side-Effects

Fonction qui mute un état externe sans l'annoncer dans son nom → `MED` "renommer ou extraire la mutation".

### 3.7 Testability

Fonction non testable en <5 min (deps non injectées · logique métier mêlée à I/O · `void` sur logique complexe) → `MED`.

### 3.8 Nesting

Profondeur max d'une fonction (niveau 0 = corps). Comptent : `if`/`else`, `for`/`while`, `switch`, `try`/`catch`, callback imbriqué.

- **> 2** → `CRIT` "aplatir : early-return, extraction, ou pattern fonctionnel **si opportun**".
- **= 2 multi-branches** → `MED` "envisager refacto **si elle clarifie**".

**`map`/`filter`/`reduce`/`flatMap` ne sont pas une fin en soi.** Les recommander **uniquement si** :

- elles raccourcissent ET clarifient le code
- la transformation est pure (pas d'effet de bord)
- elles ne forcent pas un `reduce` opaque pour éviter une boucle lisible

Sinon, préférer : early-return, extraction de helper nommé, lookup table (`Record<K, fn>`) si dispatch pur, composition de petites fonctions.

Exception : try/catch séquentiel unique à profondeur 2 reste OK.

---

## Étape 4 — Auto-corrections

Appliquer directement (note `[~]`) :

- imports non utilisés
- `console.log`/`console.debug` oubliés
- `any` → `unknown` si le typage tient

Toute correction risquée ou ambiguë → `[ ]`.

---

## Étape 5 — CODE-QUALITY.md

Écrire à la racine du repo. Format :

```markdown
---
type: code-quality-audit
branch: <BRANCH>
base: <BASE>
date: <ISO-8601>
totals: { crit: N, high: N, med: N, auto_fixed: N }
---

# Code Quality Audit — <BRANCH> vs <BASE>

> `[ ]` open · `[x]` à corriger · `[~]` AUTO-FIXED → `/implement-task CODE-QUALITY.md`

## Summary
```

QUALITY POSTURE
═══════════════
Critical : N High : N Medium : N Auto-fixed : N
Coverage : N fichiers / N fonctions inspectés

```

## Findings Table

```

# Sev Conf Status Category Finding File:Line

── ──── ──── ────── ──────── ─────── ─────────
1 CRIT 9/10 OPEN Naming Generic `handleData` src/composables/useData.ts:8
2 CRIT 9/10 OPEN Nesting `computeTotals` depth 3 src/services/billing.ts:30
3 HIGH 8/10 OPEN Length `fetchUserData` 34 lines src/components/Foo.vue:42
4 MED 7/10 OPEN Order `formatInvoice` after caller src/services/billing.ts:88
5 MED 8/10 AUTO-FIXED Cleanup Unused `lodash` import src/utils/helpers.ts:15

```

Vide → `> No findings.`

## Findings (NEEDS INPUT)

### Finding 1 — Naming — `src/composables/useData.ts:8`
- [ ] **Sev:** CRIT · **Conf:** 9/10
- **Desc:** `handleData` — terme générique masque l'intention.
- **Fix:** renommer en `filterActiveSubscriptions`.

### Finding 2 — Nesting — `src/services/billing.ts:30`
- [ ] **Sev:** CRIT · **Conf:** 9/10
- **Desc:** `computeTotals` profondeur 3 (`for` → `if` → `if`).
- **Fix:** extraire `isActive(item)` + early return. (`reduce` ici opportun si la somme reste lisible.)

## AUTO-FIXED
- [~] `src/utils/helpers.ts:15` — Unused `lodash` import → removed
- [~] `src/components/Bar.vue:5` — `console.log` → removed
```

**Règles** :

- N'invente pas. Trier table : `CRIT` → `HIGH` → `MED`, puis par fichier.
- Conf 5–6 → `TENTATIVE` + `(verify)`. Conf <5 → exclu.
- Jamais de `[x]` — humain seul.

---

## Étape 6 — Terminal

```
Code Quality Audit: N findings (X critical, Y high, Z medium, W auto-fixed)

**AUTO-FIXED:**
- [file:line] description → fix

**NEEDS INPUT:**
- [file:line] problème
  Fix: recommandation

→ CODE-QUALITY.md generated → /implement-task CODE-QUALITY.md
```

Zéro finding → `Code Quality Audit: No issues found.`
Terse. Pas de préambule, pas de "looks good".

---

## Règles globales

- Ne pas committer, ne pas pusher.
- Auto-fix : suppressions mécaniques sans risque uniquement.
- Inspecter uniquement les lignes ajoutées/modifiées du diff.
