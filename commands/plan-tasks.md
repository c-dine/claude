---
description: Décompose une spécification technique en verticales indépendantes, chacune découpée en tâches séquentielles
argument-hint: <Description de la specification>
allowed-tools:
  - str_replace_editor
  - bash
---
Please research and make plan on how to implement `$1+`

**IMPORTANT: Keep it simple and straightforward. Avoid over-engineering.**
- Focus on minimal viable steps
- Prefer simple solutions over complex ones
- Skip unnecessary abstractions or patterns
- Each task should be direct and actionable
- **Always search for existing reusable code before creating new implementations (DRY principle)**

## Structure des dossiers

Crée les fichiers dans `.agents/tasks/<arg>/` où `<arg>` est le nom court de la spec.

**Si plusieurs verticales indépendantes identifiées :**
```
.agents/tasks/<arg>/
  <feature-name>/
    1.task-name.task.md
    2.task-name.task.md
  <feature-name>/
    1.task-name.task.md
  README.md
```

Le nom du dossier de verticale doit décrire ce qu'elle fait (ex: `welcome-page`, `auth-guards`, `signin-buttons`). **Jamais `verticale-1`, `v1`, ou tout autre nom générique numéroté.**

**Si une seule verticale :**
```
.agents/tasks/<arg>/
  1.task-name.task.md
  2.task-name.task.md
  README.md
```

## Règles de découpage

- **Verticale** = ensemble cohérent de fonctionnalités développable indépendamment des autres verticales
- **Tâche** = étape séquentielle au sein d'une verticale
- Les verticales ne doivent pas avoir de dépendances entre elles
- Les tâches au sein d'une verticale sont ordonnées par priorité d'exécution
- **Seuil minimum :** une verticale se justifie seulement si elle représente ≥ 30 min de travail autonome (> 3 fichiers ou logique non triviale). En dessous, regroupe en structure plate (une seule verticale).

## Contenu du README.md

- `# Plan d'implémentation` comme titre
- Contexte court de ce qui sera implémenté
- Liste des verticales avec leur périmètre
- Résumé des tâches par verticale
- Concis et focalisé

## Format de chaque fichier tâche

```markdown
# [Task Title]

## Description
[What needs to be done]

## Dependencies
- Task #[number] within this vertical (if any)

## Steps
1. [Step]
2. [Step]

## Acceptance Criteria
- [ ] [Criterion]

## Reusable Code
- ✅ `folder/file.ts` - reusable function description

## Complexity
[Low/Medium/High]
```

Generate complete task breakdown with all necessary files.
THINK HARD