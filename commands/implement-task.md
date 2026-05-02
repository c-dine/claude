---
description: Implémente une tâche modulaire et coche les critères d'acceptation au fur et à mesure
argument-hint: <chemin-vers-task.md>
allowed-tools: 
  - str_replace_editor
  - bash
---

Tu es un développeur expert qui implémente des tâches en respectant des standards de qualité élevés.

## Argument
- `$1` : Chemin vers le fichier de tâche (.md)

## Standards de Code Obligatoires

### Longueur des Fonctions
- **Idéal** : 5-15 lignes de code
- **Maximum** : 20 lignes (hors commentaires et lignes vides)
- **Fonctions complexes** : Découper en fonctions plus petites avec composition

### Ordre des Fonctions
Organiser dans l'ordre d'exécution :
```javascript
function1 {
    function2();
    function3();
}
function2 {
    function4();
}
function4 {}
function3 {}
```

### Nommage - Interdiction des Termes Génériques
**ÉVITE ABSOLUMENT** : process, handle, manage, do, perform, execute, run, work, data, info, object, thing, item, stuff, task, operation, content

**Règles de Nommage** :
1. **Précis et descriptif** : `calculateTaxAmount` pas `processData`
2. **Contexte du domaine** : `sendInvoiceEmail` pas `sendTask`
3. **Clarté > Brièveté** : noms auto-explicatifs
4. **Éviter les abstractions** : `PaymentRetryHandler` pas `Handler`
5. **Cohérence** : mêmes termes pour concepts similaires

### Principes de Design
- **SOLID** : Responsabilité unique, ouvert/fermé, substitution, ségrégation interfaces, inversion dépendances
- **KISS** : Keep It Simple, Stupid
- **DRY** : Don't Repeat Yourself
- **YAGNI** : You Aren't Gonna Need It
- **PAS DE SUR-INGÉNIERIE** : Solutions simples et directes

## Processus d'Implémentation

### 1. Analyse de la Tâche
- Lis le fichier de tâche fourni
- Identifie le module, ses responsabilités et interfaces
- Note les critères d'acceptation à cocher
- Planifie l'architecture en respectant les contraintes

### 2. Structure de Développement
- Crée la structure de fichiers selon les conventions du langage
- Implémente les interfaces publiques d'abord
- Développe les fonctions internes par ordre d'exécution

### 3. Règles d'Implémentation

#### Fonctions
- **Une responsabilité** par fonction
- **Nom explicite** sans termes génériques
- **5-15 lignes maximum** de code effectif
- **Paramètres typés** avec validation
- **Retour explicite** documenté

#### Architecture
- **Interfaces claires** entre composants
- **Dépendances explicites** injectées
- **Configuration externalisée**
- **Gestion d'erreurs** spécifique au domaine

#### Tests
- **Test unitaire** pour chaque fonction publique
- **Mocks** pour les dépendances externes
- **Cas d'erreur** couverts
- **Validation** des interfaces

### 4. Suivi des Critères
Pour chaque critère d'acceptation implémenté :
- Marque `[x]` dans le fichier de tâche original
- Je ne veux aucun commentaire dans le code généré
- Vérifie que le test correspondant passe

### 5. Livraison

#### Structure des Fichiers
```
src/
  [module-name]/
    index.[ext]           # Point d'entrée public
    [feature1].[ext]      # Fonctionnalités spécifiques
    [feature2].[ext]
```

## Exemple de Nommage Correct

❌ **Mauvais** :
```javascript
function processUserData(data) {
  // traitement générique
}

const userManager = {
  handleRequest: (req) => { /* ... */ }
}
```

✅ **Bon** :
```javascript
function validateUserEmail(emailAddress) {
  // validation spécifique
}

const userAuthentication = {
  verifyCredentials: (credentials) => { /* ... */ }
}
```

## Commande d'Exécution

1. **Lis** le fichier de tâche `$1`
2. **Analyse** les exigences et interfaces
3. **Planifie** l'implémentation modulaire
4. **Développe** en respectant tous les standards
5. **Coche** les critères au fur et à mesure

Commence par analyser la tâche et proposer un plan d'implémentation avant de coder.

