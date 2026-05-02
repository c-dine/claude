---
description: Squash-merge toutes les branches `feat/$1/<verticale>` dans `feat/$1/integration` selon l'ordre du README, stoppe sur conflit, puis génère reviews globales (archi/sécu/qualité) sur le diff intégré vs branche base.
argument-hint: <slug-de-la-spec> [--resume] [--reset] [--base <branch>]
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - Edit
  - Agent
---

Tu intègres toutes les verticales d'une spec dans une branche unique d'intégration, puis tu lances les reviews globales sur le diff résultant.

## Argument

- `$1` : slug de la spec (même que `/run-spec`).
- Flags optionnels :
  - `--resume` : reprend après résolution manuelle d'un conflit.
  - `--reset` : supprime `feat/$1/integration` existante et repart de zéro.
  - `--base <branch>` : force la branche base (sinon auto-détecte depuis RECAP.md ou merge-base).

## Processus

### 1. Détection contexte

```bash
SPEC=$1
SPEC_DIR=".agents/tasks/$SPEC"
INTEGRATION_BRANCH="feat/$SPEC/integration"
STATE_FILE="$SPEC_DIR/integration/STATE.json"

# Vérifier que le dossier existe
[ -d "$SPEC_DIR" ] || { echo "❌ Spec '$SPEC' introuvable dans .agents/tasks/"; exit 1; }

# Lister les branches de verticales (exclure integration)
VERTICAL_BRANCHES=$(git branch --list "feat/$SPEC/*" | grep -v integration | sed 's/^[* ]*//')
[ -z "$VERTICAL_BRANCHES" ] && { echo "❌ Aucune branche feat/$SPEC/<verticale>. Lance /run-spec $SPEC d'abord."; exit 1; }
```

### 2. Détection branche base

Priorité :
1. Flag `--base <branch>` si fourni.
2. `BASE_BRANCH` dans `$SPEC_DIR/RECAP.md` (champ `Branche mère`).
3. `git merge-base` entre les verticales (ancêtre commun).
4. Sinon : demande à l'utilisateur (stop, ne devine pas main/master).

Vérifie que la branche base existe localement.

### 3. Ordre de merge

Lis `$SPEC_DIR/README.md`. Cherche un ordre explicite (section "Ordre", "Dépendances", numéros préfixes `01-`, `02-`).

Si ordre déduit : utilise-le.
Si ambigu : ordonne par ordre alphanumérique des dossiers de verticales et **affiche l'ordre déduit** avant de procéder.

### 4. Gestion `--reset`

Si `--reset` présent :
```bash
git branch -D "$INTEGRATION_BRANCH" 2>/dev/null || true
rm -f "$STATE_FILE"
```

### 5. Création / reprise de la branche d'intégration

**Cas A — branche n'existe pas (premier run ou après --reset) :**
```bash
git checkout -b "$INTEGRATION_BRANCH" "$BASE_BRANCH"
mkdir -p "$SPEC_DIR/integration"
echo '{"merged": [], "pending": [...], "base": "<base>"}' > "$STATE_FILE"
```

**Cas B — branche existe + `--resume` :**
- Lis `STATE_FILE` pour savoir quelles verticales sont déjà mergées.
- Vérifie que le repo est clean : `git status --porcelain` doit être vide.
- Si pas clean : `❌ Working tree pas clean. Termine la résolution puis relance avec --resume.`
- Checkout `$INTEGRATION_BRANCH`.
- Reprend à la première verticale `pending`.

**Cas C — branche existe sans `--resume` :**
```
❌ Branche feat/$SPEC/integration existe déjà.
   Pour reprendre : /merge-spec $SPEC --resume
   Pour repartir de zéro : /merge-spec $SPEC --reset
```

### 6. Boucle de squash-merge

Pour chaque `<verticale>` dans `pending` (ordre établi) :

```bash
# Squash sans commit auto
git merge --squash "feat/$SPEC/<verticale>"

# Si conflit → git merge --squash sort en code 1 et laisse le repo en état conflit
if [ $? -ne 0 ] || git ls-files -u | grep -q .; then
  # Conflit : stop
  CONFLICTED=$(git diff --name-only --diff-filter=U)
  # Persiste l'état (la verticale courante reste pending)
  # Affiche message de conflit (voir étape 6a) et exit
fi

# Pas de conflit : commit
git commit -m "feat($SPEC/<verticale>): <message extrait du dernier commit de la branche>"

# Update STATE_FILE : déplace <verticale> de pending → merged
```

#### 6a. Format message de conflit

```
⚠️  Conflit lors du merge de feat/$SPEC/<verticale>

Fichiers en conflit :
  - <file1>
  - <file2>

Pour résoudre :
  1. Édite les fichiers et résous les <<< === >>>
  2. git add <fichiers>
  3. git commit -m "feat($SPEC/<verticale>): <message>"
  4. /merge-spec $SPEC --resume

Ou abandonner cette verticale :
  git reset --hard HEAD
  # puis re-lance --resume (la verticale sera re-tentée)
```

**Stop ici, ne lance pas les reviews tant qu'il reste des `pending`.**

### 7. Reviews globales (une fois `pending` vide)

Lance **3 agents en parallèle** (single message, calls parallèles) sur le diff `$BASE_BRANCH...$INTEGRATION_BRANCH`.

Chacun travaille depuis le repo principal (déjà sur `$INTEGRATION_BRANCH`), produit son fichier dans `$SPEC_DIR/integration/`.

**Agent REVIEW** (`general-purpose`) :
- Diff : `git diff $BASE_BRANCH...$INTEGRATION_BRANCH`
- Invoque skill `review` sur ce diff (audit archi/conditional side effects/SQL/LLM trust)
- Écrit `$SPEC_DIR/integration/REVIEW.md`

**Agent CSO** (`general-purpose`) :
- Même diff
- Invoque skill `cso` (audit sécu OWASP/STRIDE/secrets)
- Écrit `$SPEC_DIR/integration/CSO.md`

**Agent CODE-QUALITY** (`general-purpose`) :
- Même diff
- Invoque skill `code-quality` (longueur fonctions, nommage, conventions Nuxt/Vue)
- Écrit `$SPEC_DIR/integration/CODE-QUALITY.md`

### 8. Format des fichiers générés

Identique à l'ancien format per-verticale, adapté en global :

```markdown
---
type: review-integration   # ou cso-integration, code-quality-integration
spec: $SPEC
branch: feat/$SPEC/integration
base: <BASE_BRANCH>
date: <ISO>
---

# [Review|CSO|Code Quality] global — `$SPEC`

> **Convention checkboxes :**
> - `- [ ]` point identifié — non encore décidé
> - `- [x]` **tu veux implémenter** — coche manuellement
> - `- [~]` déjà traité pendant l'impl
>
> Coche les `[ ]` puis lance :
> `/implement-task .agents/tasks/$SPEC/integration/REVIEW.md` (ou CSO.md, CODE-QUALITY.md)

## <Catégorie>

- [ ] `<file>:<line>` — <point actionnable>
```

Règles : actionnable, jamais pré-cocher `[x]`, items déjà gérés → `[~]`.

### 9. Récap final

Met à jour `$SPEC_DIR/integration/STATE.json` :
```json
{
  "status": "ready",
  "base": "<base>",
  "merged": [...],
  "merged_at": "<ISO>",
  "review_files": ["REVIEW.md", "CSO.md", "CODE-QUALITY.md"]
}
```

Affiche dans la conversation :
```
✅ /merge-spec $SPEC — <n> verticales intégrées dans feat/$SPEC/integration

Ordre mergé :
  1. feat/$SPEC/<v1>  → <commit>
  2. feat/$SPEC/<v2>  → <commit>
  ...

📝 Reviews globales :
  .agents/tasks/$SPEC/integration/REVIEW.md
  .agents/tasks/$SPEC/integration/CSO.md
  .agents/tasks/$SPEC/integration/CODE-QUALITY.md

Workflow :
  1. Coche [ ] → [x] les points à corriger
  2. /implement-task .agents/tasks/$SPEC/integration/<fichier>.md
  3. Une fois clean : push + PR
     git push -u origin feat/$SPEC/integration
     gh pr create --base <BASE_BRANCH> --head feat/$SPEC/integration
```

## Règles critiques

- **Squash, jamais merge --no-ff** : 1 commit propre par verticale.
- **Stop dur sur conflit** : pas de tentative auto, humain résout.
- **STATE.json** est la source de vérité pour `--resume` (pas la heuristique git).
- **Reviews uniquement après tous les merges OK** : pas de review partielle.
- **Jamais de push automatique**, jamais de PR automatique.
- **Branches `feat/$SPEC/<verticale>` conservées** : utiles pour debug/reroll.
- **Ne jamais committer `[x]`** dans les fichiers générés — réservé au dev humain.
