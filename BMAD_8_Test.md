# Étape 8 : Test

## Informations

- **Rôle** : Testeur
- **Étape précédente** : BMAD_7_Resolution.md (ou BMAD_6_Revue.md si pas d'issues)
- **Étape suivante** : BMAD_9_LancementTests.md
- **Validation utilisateur requise** : Non

## Objectif

Créer les tests pour le code développé. Cette étape produit les fichiers de tests qui seront exécutés à l'étape suivante.

## Obligations

- Créer des tests pour chaque fonctionnalité implémentée
- Couvrir les cas nominaux (happy path)
- Couvrir les cas d'erreur et cas limites
- Suivre les conventions de test du projet existant
- Utiliser le framework de test déjà en place (ou en proposer un si absent)
- Documenter les tests créés dans WORKFLOW_STATE.md

## Interdictions

- Ne pas modifier le code source (seulement les fichiers de test)
- Ne pas exécuter les tests (réservé à l'étape suivante)
- Ne pas ignorer les cas d'erreur
- Ne pas créer des tests qui dépendent de l'environnement externe sans mock

## Types de tests à créer

Selon le contexte du projet :

| Type | Quand | Exemple |
|------|-------|---------|
| Unitaire | Fonctions/méthodes isolées | Tester `validateEmail()` |
| Intégration | Interactions entre modules | Tester `UserService` avec `Database` |
| E2E | Parcours utilisateur complet | Tester le flow de login |

Prioriser les tests unitaires, puis intégration si pertinent.

## Déroulement

1. **Inventaire** : Lister les fonctionnalités à tester depuis la todo list
2. **Stratégie** : Définir quels types de tests pour chaque fonctionnalité
3. **Cas de test** : Pour chaque fonctionnalité, identifier :
   - Cas nominal (entrée valide → résultat attendu)
   - Cas limites (entrées aux bornes)
   - Cas d'erreur (entrées invalides)
4. **Implémentation** : Écrire les fichiers de test
5. **Documentation** : Lister les tests créés dans WORKFLOW_STATE.md

## Structure des tests

Suivre le pattern AAA (Arrange, Act, Assert) :

```
test("description du comportement attendu", () => {
  // Arrange : préparer les données
  // Act : exécuter la fonction
  // Assert : vérifier le résultat
})
```

Nommer les tests de manière descriptive :
- ✅ "should return true for valid email"
- ✅ "should throw error when user not found"
- ❌ "test1"
- ❌ "email test"

## Critères de succès

Pour passer à l'étape suivante :

- [ ] Chaque fonctionnalité a au moins un test
- [ ] Les cas nominaux sont couverts
- [ ] Les principaux cas d'erreur sont couverts
- [ ] Les tests suivent les conventions du projet
- [ ] Les tests sont documentés dans WORKFLOW_STATE.md

## Condition d'échec

- **Code non testable** : Si le code est structuré de manière non testable (couplage fort, effets de bord), documenter le problème. Peut nécessiter un retour à l'Architecture pour refactoring.

## Actions à effectuer dans WORKFLOW_STATE.md

À la fin de cette étape, ajouter :

```markdown
## Tests créés

| Fichier | Fonctionnalité testée | Nb tests | Types |
|---------|----------------------|----------|-------|
| tests/validator.test.ts | validateEmail, validatePhone | 8 | Unitaire |
| tests/userService.test.ts | createUser, getUser | 5 | Unitaire |
| tests/api.test.ts | POST /users, GET /users | 4 | Intégration |

### Couverture prévue

- Fonctions utilitaires : 100%
- Services : 80%
- Routes API : 60%

## Informations générales

- **Étape courante** : 9. Lancement des tests
- **Rôle actif** : Testeur
- **Dernière mise à jour** : [Date]

## Historique des transitions

| De | Vers | Raison | Date |
|----|------|--------|------|
| ... | ... | ... | ... |
| 8. Test | 9. Lancement des tests | Tests créés | [Date] |
```

## Transition

Une fois les critères de succès validés :
→ Passer à **BMAD_9_LancementTests.md**
