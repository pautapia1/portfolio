# Cas pratique QA Automation
## Gestion des coupons et stratégie de tests de régression

**Paula Tapia | Senior QA Automation**

Java · Maven · Karate · Jenkins · REST API · Git · Jira/Xray · CI/CD · Claude AI

---

## 1. Présentation du projet

Ce cas pratique présente une stratégie QA visant à valider la fonctionnalité de gestion et d'application des coupons promotionnels dans une application e-commerce.

L'objectif est de démontrer une approche globale de la qualité logicielle, depuis l'analyse fonctionnelle et la conception des tests jusqu'à l'automatisation des scénarios, leur exécution continue et le suivi des résultats.

L'approche comprend des tests fonctionnels, des tests API, des tests de régression, l'analyse d'impact et l'automatisation assistée par l'intelligence artificielle.

### Objectifs

- Valider les règles métier liées aux coupons promotionnels.
- Identifier les scénarios positifs, négatifs et les cas limites.
- Concevoir et automatiser des tests API avec Karate.
- Définir une stratégie de régression basée sur l'analyse des risques et des impacts.
- Intégrer l'exécution automatisée dans Jenkins.
- Gérer les résultats et les anomalies via Jira/Xray.
- Utiliser Claude AI pour accompagner la conception et la génération de tests automatisés.

---

## 2. Analyse fonctionnelle

### Fonctionnalité : application d'un coupon promotionnel

Le système permet aux clients d'appliquer des codes promotionnels à leur panier, sous réserve du respect de certaines conditions métier.

**Règles métier :**

| Règle | Description |
|---|---|
| Code valide | Le coupon doit exister et être actif. |
| Période de validité | La date actuelle doit être comprise dans la période de validité du coupon. |
| Montant minimum | Le montant du panier doit atteindre le minimum requis. |
| Limite d'utilisation | Le coupon ne doit pas avoir dépassé son nombre maximal d'utilisations. |
| Compatibilité | Le coupon doit être compatible avec les produits du panier. |
| Éligibilité utilisateur | Le client doit répondre aux conditions d'éligibilité. |
| Application de la remise | La remise doit être calculée correctement. |

### Risques identifiés

- Acceptation de coupons expirés.
- Erreurs dans le calcul des remises.
- Application simultanée de promotions incompatibles.
- Problèmes de concurrence lorsque plusieurs clients utilisent le même coupon.
- Incohérences liées aux dates, aux fuseaux horaires ou aux limites d'utilisation.
- Différences entre le montant du panier et le montant final de la commande.

---

## 3. Conception des tests

La conception des tests repose sur les techniques de test fonctionnel, l'analyse des risques et les critères d'acceptation.

### Techniques de test utilisées

- Partitionnement en classes d'équivalence.
- Analyse des valeurs limites.
- Tables de décision.
- Tests basés sur les règles métier.
- Tests pairwise.
- Tests positifs et négatifs.

### Exemples de scénarios de test

| ID | Scénario | Résultat attendu |
|---|---|---|
| TC-001 | Appliquer un coupon valide | Coupon appliqué correctement. |
| TC-002 | Appliquer un coupon inexistant | Message d'erreur retourné. |
| TC-003 | Appliquer un coupon expiré | Application refusée. |
| TC-004 | Montant du panier inférieur au minimum | Application refusée. |
| TC-005 | Coupon ayant atteint sa limite d'utilisation | Application refusée. |
| TC-006 | Appliquer un coupon incompatible | Application refusée. |
| TC-007 | Appliquer un coupon valide au seuil minimum | Remise calculée correctement. |
| TC-008 | Réutiliser un coupon à usage unique | Deuxième utilisation refusée. |

### Exemple de critères d'acceptation

**User Story**

En tant que client, je souhaite appliquer un code promotionnel à mon panier afin de bénéficier d'une remise sur mon achat.

**Critères d'acceptation :**

1. Le système doit vérifier que le coupon existe.
2. Le coupon doit être dans sa période de validité.
3. Le montant du panier doit respecter le minimum d'achat requis.
4. La remise doit être calculée conformément aux règles métier configurées.
5. Le système doit indiquer clairement pourquoi un coupon ne peut pas être appliqué.

---

## 4. Automatisation des tests avec Karate

### Objectif

Automatiser les validations fonctionnelles de l'API des coupons avec Karate, Java et Maven.

L'automatisation permet d'exécuter les scénarios de manière indépendante, de réutiliser les données de test et de vérifier aussi bien les réponses HTTP que les règles métier.

### Exemple de scénario automatisé

```gherkin
Feature: Coupon API - Apply coupon

  Background:
    * url baseUrl
    * def couponCode = 'SUMMER2026'

  @coupon @smoke
  Scenario: Apply a valid coupon
    Given path 'coupons', couponCode, 'apply'
    And request
      """
      {
        "cartId": "CART-001",
        "userId": "USER-001"
      }
      """
    When method post
    Then status 200
    And match response.applied == true
    And match response.discount == '#number'
    And match response.finalAmount == '#number'
```

*Exemple illustratif : l'endpoint, les données et le contrat de réponse doivent être adaptés à l'implémentation réelle de l'API.*

### Bonnes pratiques

- Séparer la configuration, les données de test et les scénarios.
- Réutiliser les fonctions et composants communs.
- Vérifier les codes HTTP et les structures JSON.
- Utiliser des tags pour organiser les exécutions.
- Garantir l'indépendance des scénarios.
- Gérer les données de test et les environnements.
- Conserver les preuves d'exécution et les rapports.

### Structure de projet proposée

```text
src
 └── test
     ├── java
     │   └── examples
     │       └── CouponRunner.java
     └── resources
         ├── features
         │   └── coupons
         │       ├── apply-coupon.feature
         │       ├── invalid-coupon.feature
         │       └── coupon-expiration.feature
         ├── data
         │   └── coupons.json
         └── karate-config.js

pom.xml
Jenkinsfile
```

---

## 5. Génération de tests assistée par Claude AI

L'intelligence artificielle peut être intégrée au processus QA comme outil d'aide à l'analyse des exigences, à la conception des scénarios et à la génération de scripts automatisés.

Dans cette approche, Claude et Claude Code permettent de transformer des informations fonctionnelles en propositions concrètes de tests, tout en conservant la validation technique sous la responsabilité du QA.

### Workflow

```mermaid
flowchart TD
    A[User Story et critères d'acceptation] --> B[Analyse avec Claude]
    B --> C[Identification des scénarios]
    C --> D[Génération du cas de test]
    D --> E[Génération du script Karate]
    E --> F[Revue technique QA]
    F --> G[Exécution automatisée]
    G --> H[Analyse des résultats]
    H --> I[Mise à jour de la couverture et documentation]
```

### Exemple pratique : génération d'un test spécifique

**Entrée fournie à Claude**

User Story :

En tant que client, je souhaite appliquer un coupon promotionnel à mon panier afin de bénéficier d'une remise.

Critères d'acceptation :

- Le coupon doit exister et être actif.
- Le panier doit respecter le montant minimum requis.
- La remise doit être calculée correctement.
- Si le coupon est expiré, l'API doit refuser la demande.

**Prompt de génération**

```text
Agis comme un Senior QA Automation Specialist.

Analyse la User Story et les critères d'acceptation.

Je souhaite générer un cas de test spécifique :

Test : Refuser l'application d'un coupon expiré.

Génère les éléments suivants :

1. Identifiant et titre du test.
2. Objectif du test.
3. Préconditions.
4. Données de test.
5. Étapes d'exécution.
6. Résultat attendu.
7. Vérifications API.
8. Script automatisé utilisant Karate.

Contraintes techniques :
- Utiliser la syntaxe native de Karate.
- Ne pas utiliser Selenium.
- Vérifier le statut HTTP et le contenu JSON.
- Garantir l'indépendance du scénario.
- Ne pas inventer de champs ou de contrats API non définis.
- Si des informations manquent, préciser les éléments à confirmer.

Le résultat doit être clair, réutilisable et adapté à l'automatisation des tests.
```

### Résultat attendu : cas de test généré

| Champ | Définition |
|---|---|
| ID | TC-003 |
| Titre | Refuser l'application d'un coupon expiré |
| Objectif | Vérifier les règles d'expiration du coupon. |
| Précondition | Un coupon existe avec une date d'expiration passée. |
| Données de test | Code : EXPIRED2026 |
| Action | Envoyer une requête pour appliquer le coupon. |
| Résultat attendu | L'API refuse l'application et indique que le coupon est expiré. |

### Exemple de script Karate généré

```gherkin
Feature: Coupon API - Expired coupon

  Background:
    * url baseUrl

  @coupon @negative @regression
  Scenario: Reject an expired coupon
    Given path 'coupons', 'EXPIRED2026', 'apply'
    And request
      """
      {
        "cartId": "CART-001",
        "userId": "USER-001"
      }
      """
    When method post
    Then status 400
    And match response.applied == false
    And match response.message contains 'expired'
```

*Exemple de code généré à titre illustratif. Le code HTTP et les noms des champs doivent être adaptés au contrat réel de l'API.*

### Revue et validation humaine

Les tests générés par l'IA ne doivent pas être intégrés au dépôt sans revue technique préalable.

Avant d'intégrer un test, le QA doit :

- Vérifier la conformité du scénario avec les critères d'acceptation.
- Confirmer l'exactitude des données de test et des contrats API.
- Vérifier les assertions et les résultats attendus.
- S'assurer de l'absence de dépendances entre les scénarios.
- Exécuter le test et valider son comportement.
- Vérifier qu'il apporte une couverture pertinente sans dupliquer les tests existants.

### Applications possibles de Claude Code

- Analyser les User Stories et les critères d'acceptation.
- Proposer des scénarios positifs, négatifs et des cas limites.
- Générer des scripts Karate à partir de cas de test validés.
- Réviser les scripts existants et identifier les éventuelles lacunes.
- Détecter les scénarios de test en doublon.
- Proposer des améliorations de couverture.
- Analyser les erreurs d'exécution et les logs applicatifs.
- Faciliter la documentation des tests automatisés.

---

## 6. Stratégie de tests de régression

La stratégie de régression est définie en fonction de la portée du changement, des composants impactés et du niveau de risque fonctionnel.

### Types d'exécution

| Type | Objectif | Périmètre |
|---|---|---|
| Smoke | Vérifier les fonctionnalités critiques. | Tests essentiels. |
| Targeted | Vérifier les composants impactés. | Tests sélectionnés selon l'analyse d'impact. |
| Full Regression | Vérifier le comportement global de l'application. | Suite complète de régression. |

### Retesting vs Regression Testing

**Retesting**

Vérifie qu'une anomalie corrigée a bien été résolue.

**Regression Testing**

Vérifie que les modifications apportées n'ont pas introduit de régressions sur les fonctionnalités existantes.

### Exemple de sélection des tests de régression

| Modification | Tests recommandés |
|---|---|
| Modification du calcul de la remise | Calcul, valeurs limites et panier. |
| Modification de la période de validité | Coupons actifs et expirés. |
| Modification de la limite d'utilisation | Nombre maximal d'utilisations et concurrence. |
| Modification de l'API | Contrat, validations et tests de régression d'intégration. |

La sélection des tests doit reposer sur l'analyse d'impact et sur les relations entre les composants modifiés et les scénarios existants.

---

## 7. Analyse d'impact des modifications de code

L'analyse d'impact permet d'identifier les tests à exécuter lorsqu'une partie spécifique de l'application est modifiée.

### Exemple

Composant modifié :

```text
CouponValidationService.java
```

Composants potentiellement impactés :

```text
Coupon API
    |
    ├── CouponValidationService
    ├── Cart Service
    ├── Promotion Service
    └── Order Service
```

### Scénarios de test associés

- Validation des coupons actifs.
- Validation des coupons expirés.
- Montant minimum d'achat.
- Limites d'utilisation.
- Compatibilité des promotions.
- Calcul de la remise.
- Mise à jour du montant du panier.
- Persistance de la commande.

### Objectif

Éviter les exécutions de tests inutiles sans compromettre la couverture des fonctionnalités impactées.

L'analyse d'impact peut s'appuyer sur :

- Les Pull Requests et les différences de code.
- Les dépendances entre composants.
- Les tags Karate.
- La traçabilité entre exigences et cas de test.
- L'historique des anomalies.
- Les résultats des exécutions précédentes.

---

## 8. Intégration CI/CD avec Jenkins

L'automatisation est intégrée dans Jenkins afin de permettre des exécutions de tests contrôlées et reproductibles.

### Workflow d'exécution

```mermaid
flowchart TD
    A[Git / Bitbucket] --> B[Jenkins]
    B --> C[Checkout]
    C --> D[Maven]
    D --> E[Karate Tests]
    E --> F[Génération des rapports]
    F --> G[Analyse des résultats]
    G --> H[Jira / Xray]
```

### Exemple de Jenkinsfile

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'TEST_SCOPE',
            choices: ['SMOKE', 'TARGETED', 'FULL'],
            description: 'Test execution scope'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Execute Tests') {
            steps {
                script {
                    def testTag = ''

                    if (params.TEST_SCOPE == 'SMOKE') {
                        testTag = '@smoke'
                    } else if (params.TEST_SCOPE == 'TARGETED') {
                        testTag = '@coupon'
                    } else {
                        testTag = '@regression'
                    }

                    sh """
                        mvn test \
                        -Dkarate.options="--tags ${testTag}"
                    """
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'target/karate-reports/**',
                allowEmptyArchive: true
            )

            junit(
                testResults: '**/surefire-reports/*.xml',
                allowEmptyResults: true
            )
        }
    }
}
```

*Exemple illustratif pour un agent Jenkins Linux. Pour les agents Windows, les commandes `sh` doivent être adaptées à `bat` ou PowerShell. Les tags et les chemins des rapports doivent correspondre à la configuration réelle du projet.*

### Quality Gates

- Exécution réussie des scénarios critiques.
- Absence d'erreurs bloquantes.
- Disponibilité des rapports de test.
- Identification des scénarios en échec.
- Suivi des anomalies.
- Vérification des résultats avant la promotion d'une version.

---

## 9. Intégration Jira/Xray et gestion des résultats

L'intégration avec Jira/Xray permet de maintenir la traçabilité entre les exigences, les cas de test et les exécutions automatisées.

### Workflow d'intégration

```mermaid
flowchart TD
    A[Jenkins] --> B[Exécution Karate]
    B --> C[cucumber.json]
    C --> D[info.json]
    D --> E[Xray API]
    E --> F[Test Execution]
    F --> G[Test Plan / Test Cases]
    G --> H[Résultats et traçabilité]
```

### Informations gérées

| Élément | Fonction |
|---|---|
| Test Plan | Regrouper et organiser les tests planifiés. |
| Test Case | Identifier chaque cas de test. |
| Test Execution | Enregistrer une exécution automatisée. |
| Cucumber Report | Présenter les résultats des scénarios. |
| info.json | Ajouter des informations complémentaires à l'exécution. |
| Defect | Enregistrer et suivre les anomalies identifiées. |

### Exemple d'informations d'intégration

`info.json`

```json
{
  "fields": {
    "project": {
      "key": "QA"
    },
    "summary": "Automated Coupon Regression",
    "description": "Execution triggered by Jenkins",
    "labels": [
      "automation",
      "karate",
      "regression"
    ]
  },
  "xrayFields": {
    "testPlanKey": "QA-100",
    "testEnvironments": [
      "QA"
    ]
  }
}
```

L'association des cas de test automatisés peut être réalisée à l'aide d'identifiants de Test Case inclus dans les tags ou dans la configuration d'intégration, selon le mécanisme utilisé par le projet.

### Analyse des rapports de test

Après chaque exécution, les éléments suivants sont analysés :

- Scénarios réussis et échoués.
- Erreurs d'assertion.
- Erreurs d'infrastructure ou de disponibilité.
- Problèmes liés aux données de test.
- Écarts par rapport aux exécutions précédentes.
- Impact sur la couverture fonctionnelle.

### Déclaration et suivi des anomalies

Lorsqu'un échec est détecté, le QA doit analyser les éléments disponibles avant de créer une anomalie.

Informations recommandées :

| Champ | Description |
|---|---|
| Summary | Description courte du problème. |
| Environment | Environnement dans lequel le problème a été reproduit. |
| Test Case | Cas de test associé. |
| Steps | Étapes permettant de reproduire le problème. |
| Expected Result | Résultat attendu. |
| Actual Result | Résultat constaté. |
| Evidence | Logs, réponse API et rapports. |
| Severity / Priority | Classification de l'impact. |

L'objectif est de faciliter la reproduction du problème, l'analyse de la cause racine et la traçabilité entre les anomalies et les tests automatisés.

---

## 10. Autres aspects liés à la qualité

Au-delà des validations fonctionnelles, d'autres aspects importants sont pris en compte.

### Concurrence

Valider le comportement du système lorsque plusieurs utilisateurs tentent d'utiliser simultanément un coupon disposant d'un nombre limité d'utilisations.

### Sécurité

Vérifier que les utilisateurs ne peuvent pas appliquer des coupons pour lesquels ils ne sont pas autorisés.

### Dates et fuseaux horaires

Valider les dates de début et d'expiration, y compris les limites horaires et les différences de fuseaux horaires.

### Performance

Utiliser Gatling pour évaluer les temps de réponse et le comportement de l'application sous charge.

### Maintenabilité

Conserver des scénarios indépendants, réutilisables et bien organisés afin de faciliter leur maintenance et leur évolution.

---

## 11. Conclusion

Ce cas pratique illustre une approche globale de QA Automation combinant analyse fonctionnelle, conception des tests, automatisation API, tests de régression, analyse d'impact et intégration continue.

L'intégration de Claude AI dans le processus QA permet d'accélérer la conception et la génération des tests, d'améliorer l'analyse de couverture et de faciliter la revue des scripts automatisés.

La qualité logicielle ne repose pas uniquement sur l'automatisation des scénarios. Elle nécessite également de concevoir des tests pertinents, de valider les résultats, d'analyser les risques et de maintenir une traçabilité efficace tout au long du cycle de développement logiciel.

**Technologies et outils :** Java · Maven · Karate · Jenkins · REST API · Git · Bitbucket · Jira/Xray · Gatling · Claude AI · CI/CD.