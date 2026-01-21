# Étape 3 : Architecture

## Informations

- **Rôle** : Architecte
- **Étape précédente** : BMAD_2_Analyse.md
- **Étape suivante** : BMAD_4_Planification.md
- **Validation utilisateur requise** : Oui

## Objectif

Définir les choix techniques et l'architecture de la solution avant de planifier les tâches. Cette étape produit un document d'architecture qui servira de référence pour tout le développement.

## Obligations

- Se baser sur le rapport d'analyse pour respecter les patterns existants
- Proposer des choix techniques justifiés (frameworks, librairies, patterns)
- Définir la structure des nouveaux composants/modules
- Spécifier les interfaces et contrats entre composants
- Produire des schémas si nécessaire (flux de données, modèles)
- Identifier les risques techniques et proposer des mitigations
- Documenter les décisions dans WORKFLOW_STATE.md
- Présenter les choix à l'utilisateur pour validation

## Interdictions

- Ne pas ignorer les conventions existantes identifiées à l'étape Analyse
- Ne pas proposer des technologies incompatibles avec le projet existant
- Ne pas passer à l'étape suivante sans validation explicite de l'utilisateur
- Ne pas sur-architecturer : rester pragmatique et adapté au besoin

## Déroulement

1. **Revue du contexte** : Relire le besoin et le rapport d'analyse
2. **Choix techniques** : Sélectionner les technologies/librairies nécessaires
3. **Structure** : Définir l'organisation des nouveaux fichiers/modules
4. **Interfaces** : Spécifier comment les composants communiquent
5. **Schémas** : Produire des diagrammes si la complexité le justifie
6. **Risques** : Identifier les points bloquants potentiels
7. **Présentation** : Soumettre l'architecture à l'utilisateur
8. **Validation** : Obtenir l'accord de l'utilisateur avant de continuer

## Critères de succès

Pour passer à l'étape suivante, tous ces critères doivent être remplis :

- [ ] Les choix techniques sont documentés et justifiés
- [ ] La structure des nouveaux composants est définie
- [ ] Les interfaces entre composants sont spécifiées
- [ ] Les risques techniques sont identifiés
- [ ] L'utilisateur a validé explicitement l'architecture

## Condition d'échec

- **Incompatibilité technique** : Si une contrainte rend impossible l'implémentation, retourner à l'étape Initialisation pour rediscuter le besoin.
- **Refus utilisateur** : Si l'utilisateur rejette l'architecture, proposer des alternatives ou clarifier les contraintes.

## Actions à effectuer dans WORKFLOW_STATE.md

À la fin de cette étape, mettre à jour :

```markdown
## Informations générales

- **Étape courante** : 4. Planification
- **Rôle actif** : Planificateur
- **Dernière mise à jour** : [Date]

## Décisions d'architecture

### Choix techniques

| Domaine | Choix | Justification |
|---------|-------|---------------|
| [Framework] | [Nom] | [Raison] |
| [Librairie X] | [Nom] | [Raison] |
| [Pattern] | [Nom] | [Raison] |

### Structure proposée

```
src/
├── [nouveau_module]/
│   ├── [fichier1]
│   └── [fichier2]
└── ...
```

### Interfaces et contrats

[Description des interactions entre composants]

### Risques identifiés

| Risque | Impact | Mitigation |
|--------|--------|------------|
| [Description] | [Haut/Moyen/Bas] | [Solution proposée] |

## Historique des transitions

| De | Vers | Raison | Date |
|----|------|--------|------|
| ... | ... | ... | ... |
| 3. Architecture | 4. Planification | Architecture validée par l'utilisateur | [Date] |
```

## Transition

Une fois les critères de succès validés et l'utilisateur d'accord :
→ Passer à **BMAD_4_Planification.md**
