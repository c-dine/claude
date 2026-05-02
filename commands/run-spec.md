---
description: Implémente toutes les verticales d'une spec en parallèle via agent team. Un worktree git par verticale, DAG interne dans chaque worktree. Laisse les branches ouvertes à la fin.
argument-hint: <slug-de-la-spec>
allowed-tools:
  - Read
  - Glob
  - Bash
  - Agent
  - TeamCreate
  - TeamDelete
  - TaskCreate
  - TaskUpdate
  - TaskList
---

Tu es un orchestrateur qui implémente une spec complète via le système de team d'agents. Chaque verticale est un membre de l'équipe qui travaille dans son propre git worktree.

## Argument
- `$1` : slug de la spec. Le dossier des tâches est `.agents/tasks/$1/`.

## Processus

### 1. Détection de la structure

Liste `.agents/tasks/$1/`.

Détermine la structure :
- **Verticales** : sous-dossiers contenant des `*.task.md`
- **Plate** : `*.task.md` directement dans `.agents/tasks/$1/`

Si aucune des deux : stoppe avec un message clair.

Lis `.agents/tasks/$1/README.md` pour extraire le **nom descriptif** de chaque verticale.

### 2. Branche d'origine et re-run support

```bash
ORIGIN_BRANCH=$(git rev-parse --abbrev-ref HEAD)
REPO_ROOT=$(git rev-parse --show-toplevel)
ALREADY_DONE=$(git branch --list "feat/$1/*" | sed 's/*//' | tr -d ' ')
```

Si des branches existent déjà : affiche `Re-run détecté. Verticales déjà complétées : <liste>. Elles seront skippées.`

### 3. Création du team

```
TeamCreate(team_name: "run-spec-$1", description: "Implémentation de la spec $1")
```

### 4. Cas verticales

Liste les verticales à exécuter : toutes trouvées à l'étape 1, **moins** celles dans `ALREADY_DONE`.

Si la liste est vide : passe au récap (étape 7), tout est déjà fait.

**Seuil de complexité :** si **toutes** les verticales restantes n'ont que des tâches `Low` et ≤ 3 fichiers estimés, implémente directement dans la conversation principale. Passe à l'étape 7 avec les branches créées manuellement.

Sinon, continue avec les étapes suivantes.

### 4a. Créer les tâches dans le team

Pour chaque verticale à exécuter :
```
TaskCreate(
  title: "<verticale> — <nom descriptif>",
  description: "TASK_DIR: <chemin absolu>\nWORKTREE_PATH: $REPO_ROOT/.claude/worktrees/$1/<verticale>",
  status: "pending"
)
```

### 4b. Créer les git worktrees

Crée **tous** les worktrees avant de spawner le moindre agent :
```bash
mkdir -p "$REPO_ROOT/.claude/worktrees/$1"
# Pour chaque <verticale> :
git -C "$REPO_ROOT" worktree add "$REPO_ROOT/.claude/worktrees/$1/<verticale>" -b feat/$1/<verticale>
# Si branche existante (re-run) :
git -C "$REPO_ROOT" worktree add "$REPO_ROOT/.claude/worktrees/$1/<verticale>" feat/$1/<verticale>
```

Vérifie avec `git worktree list` que tous les worktrees sont présents avant de continuer.

### 4c. Spawner les agents en parallèle

Dispatche **tous** les agents dans un seul message (appels parallèles), chacun avec :
```
Agent(
  subagent_type: "vertical-implementer",
  team_name: "run-spec-$1",
  name: "<verticale>",
  prompt: "
    TASK_DIR: <chemin absolu vers .agents/tasks/$1/<verticale>>
    WORKTREE_PATH: $REPO_ROOT/.claude/worktrees/$1/<verticale>
    TEAM: run-spec-$1
    TON NOM DANS LE TEAM : <verticale>
  "
)
```

Assigne immédiatement chaque tâche à son agent :
```
TaskUpdate(task_id: <id>, owner: "<verticale>", status: "in_progress")
```

### 5. Attente des résultats

Les messages des agents arrivent automatiquement. Chaque agent envoie un message final avec :
- `STATUS: success|failed`
- `BRANCH: feat/$1/<verticale>`
- `WORKTREE: <chemin>`
- `FILES_MODIFIED: <n>`
- `ERROR: <détail si failed>`
- `MANUAL_STEPS: <contenu si présent>`

Attends que **tous** les agents aient envoyé leur message final.

### 6. Traitement des résultats (drain)

Sépare en `succeeded` et `failed`.

**Pour chaque verticale dans `succeeded` :**

Retire le worktree (la branche est conservée) :
```bash
git worktree remove "$REPO_ROOT/.claude/worktrees/$1/<verticale>"
```
Affiche `✅ <verticale> (<nom>) : <FILES_MODIFIED> fichiers — branche feat/$1/<verticale> prête`

Les reviews (archi, sécurité, qualité) ne sont **pas** générées par verticale. Elles seront générées globalement sur le diff intégré par `/merge-spec $1`.

**Pour chaque verticale dans `failed` :**
- Ne touche pas au worktree, ne supprime pas la branche
- Affiche :
  ```
  ❌ <verticale> (<nom>) a échoué
  Worktree : <WORKTREE>
  Branche  : feat/$1/<verticale>
  Erreur   :
  <ERROR>
  ```

**Artefacts manuels** — pour chaque verticale avec `MANUAL_STEPS` :
Génère un fichier dans `.agents/tasks/$1/manual/` :
- SQL → `<verticale>.sql`, Shell → `<verticale>.sh`, autre → `<verticale>.md`
- En-tête : `-- [<verticale>] <nom>\n-- À exécuter manuellement avant/après le merge\n-- Ordre : <n>/<total>`

### 7. Shutdown du team

```
SendMessage(to: chaque agent encore actif, message: {type: "shutdown_request"})
TeamDelete()
```

### 8. Écrire `RECAP.md`

Écris un fichier de récap persisté dans `.agents/tasks/$1/RECAP.md`. C'est l'artefact central que le dev consulte après `/run-spec`. Utilise les données agrégées des rapports d'agents (BRANCH, commit, FILES_MODIFIED, TESTS, MANUAL_STEPS, ERROR).

Format :

```markdown
# Récap `/run-spec $1` — <YYYY-MM-DD>

<1 phrase contexte : quelle spec, combien de verticales, branche mère>.

## ✅ Verticales réussies (<n>/<total>)

| Verticale | Branche | Commit | Tests | Files |
|---|---|---|---|---|
| <verticale> | `feat/$1/<verticale>` | `<short-sha>` | <résultat tests> | <n> |
...

**Branche mère :** `<ORIGIN_BRANCH>` · **Push :** non · **Worktrees :** retirés (branches conservées).

## ❌ Verticales échouées (si applicable, sinon omettre la section)

| Verticale | Branche | Worktree (préservé) | Erreur |
|---|---|---|---|
| <verticale> | `feat/$1/<verticale>` | `<path>` | <résumé 1 ligne> |

## Livrables par verticale

### <verticale> — `<commit>`
<3-8 bullets résumant les fichiers/features livrés, issus du rapport de l'agent>

...

## 🔀 Prochaine étape : intégration

Lance `/merge-spec $1` pour squash-merger toutes les verticales dans `feat/$1/integration` (selon l'ordre du README) puis générer les reviews globales (archi/sécu/qualité) sur le diff intégré.

```bash
/merge-spec $1
```

Ordre de merge déduit (référence — `/merge-spec` l'utilisera) :
- feat/$1/<v1>
- feat/$1/<v2>
- ...

## 📋 Artefacts manuels

`.agents/tasks/$1/manual/` (<n> fichiers) :
- `<verticale>.md` — <résumé 1 ligne des étapes manuelles>
...

## Notes méta (si applicable)

<mentionner incidents notables : retry d'agents, stubs hors scope créés pour débloquer, deps non mergées, etc. Omettre la section si RAS.>

## Commandes utiles

```bash
# Voir les branches
git branch --list 'feat/$1/*'

# Diff d'une verticale vs mère
git diff <ORIGIN_BRANCH>...feat/$1/<verticale>

# Merger une verticale (squash)
git checkout <ORIGIN_BRANCH> && git merge --squash feat/$1/<verticale>

# Relancer /run-spec (branches existantes seront skippées)
/run-spec $1
```
```

### 9. Récap final (conversation)

Affiche un résumé court dans la conversation, pas un dump intégral :

```
## `/run-spec $1` — <n>/<total> verticales réussies

<table compact : verticale | branche | tests>

❌ Échouées (si applicable) : <liste courte + worktree path pour debug>

📝 Récap complet : .agents/tasks/$1/RECAP.md
📋 Manuel : .agents/tasks/$1/manual/

🔀 Prochaine étape : /merge-spec $1
   (squash chaque verticale dans feat/$1/integration + reviews globales)

Pour relancer après fix : /run-spec $1
```

Garde ça serré : le fichier RECAP.md contient les détails, la conversation pointe dessus.

## Règles critiques

- **Worktrees créés avant tout agent** : garantit la persistance dans le repo réel.
- **Toutes les verticales en parallèle**, pas de batching.
- **Drain** : les réussies sont traitées même si d'autres ont échoué.
- **Re-run intelligent** : branches déjà existantes → skippées.
- **Branches toujours conservées** : l'utilisateur merge quand il veut.
- **Jamais de push automatique**, jamais de PR automatique.
- **Worktrees des verticales échouées préservés** pour debug humain.
