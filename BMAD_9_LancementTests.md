# Étape 9 : Lancement des tests

## Informations

- **Rôle** : Testeur
- **Étape précédente** : BMAD_8_Test.md
- **Étape suivante** : BMAD_10_Finalisation.md
- **Validation utilisateur requise** : Non

## Objectif

Exécuter les tests créés et analyser les résultats. Cette étape valide que le code fonctionne comme attendu ou identifie les problèmes à corriger.

## Obligations

- Exécuter tous les tests créés à l'étape précédente
- Documenter les résultats (passés, échoués, ignorés)
- Analyser chaque test échoué pour identifier la cause
- Décider de l'action pour chaque échec
- Mettre à jour WORKFLOW_STATE.md avec les résultats

## Interdictions

- Ne pas ignorer les tests échoués sans analyse
- Ne pas modifier le code source sans retourner à l'étape appropriée
- Ne pas supprimer des tests pour faire "passer" la suite

## Déroulement

1. **Exécution** : Lancer la suite de tests complète
2. **Collecte** : Noter les résultats (passés/échoués/ignorés)
3. **Analyse** : Pour chaque test échoué, identifier la cause :
   - Test mal écrit ?
   - Bug dans le code ?
   - Problème de conception ?
4. **Décision** : Déterminer l'action pour chaque échec
5. **Documentation** : Mettre à jour WORKFLOW_STATE.md

## Analyse des échecs

Pour chaque test échoué, classifier la cause :

| Cause | Description | Action |
|-------|-------------|--------|
| Test incorrect | Le test est mal écrit ou teste le mauvais comportement | Retourner à l'étape Test pour corriger |
| Bug code | Le code ne fait pas ce qu'il devrait | Retourner à l'étape Execution pour corriger |
| Problème conception | L'architecture ne permet pas le comportement attendu | Retourner à l'étape Architecture |

## Critères de succès

Pour passer à l'étape suivante :

- [ ] Tous les tests ont été exécutés
- [ ] Tous les tests passent
- [ ] OU les échecs sont analysés avec une décision prise

## Condition d'échec

### Tests échoués - Actions possibles

1. **Test mal écrit** → Retourner à **BMAD_8_Test.md**
   - Corriger le test
   - Revenir ici pour re-exécuter

2. **Bug dans le code** → Retourner à **BMAD_5_Execution.md**
   - Ajouter une tâche de correction dans la todo list
   - Repasser par Execution → Revue → Resolution → Test → ici

3. **Problème de conception** → Retourner à **BMAD_3_Architecture.md**
   - Revoir l'architecture
   - Reprendre le workflow depuis là

## Actions à effectuer dans WORKFLOW_STATE.md

À la fin de cette étape, mettre à jour :

```markdown
## Résultats des tests

### Exécution

- **Date** : [Date]
- **Commande** : `npm test` / `pytest` / etc.
- **Durée** : [X secondes]

### Résumé

| Statut | Nombre |
|--------|--------|
| ✅ Passés | [N] |
| ❌ Échoués | [N] |
| ⏭ Ignorés | [N] |
| **Total** | [N] |

### Tests échoués (si applicable)

| Test | Fichier | Cause | Action |
|------|---------|-------|--------|
| should validate email | validator.test.ts | Bug code | Retour Execution |
| should create user | userService.test.ts | Test incorrect | Retour Test |

### Décision finale

[Tous les tests passent → Passer à Finalisation]
ou
[X tests échoués → Retour à l'étape Y pour correction]
```

Si tous les tests passent :

```markdown
## Informations générales

- **Étape courante** : 10. Finalisation
- **Rôle actif** : Facilitateur
- **Dernière mise à jour** : [Date]

## Historique des transitions

| De | Vers | Raison | Date |
|----|------|--------|------|
| ... | ... | ... | ... |
| 9. Lancement des tests | 10. Finalisation | Tous les tests passent | [Date] |
```

## Transition

Selon les résultats :
- **Tous les tests passent** → Passer à **BMAD_10_Finalisation.md**
- **Tests mal écrits** → Retourner à **BMAD_8_Test.md**
- **Bugs dans le code** → Retourner à **BMAD_5_Execution.md**
- **Problème de conception** → Retourner à **BMAD_3_Architecture.md**
