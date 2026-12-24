<div align="center">

[🏠 Inicio](../README.md) · [1️⃣ Análisis](1-analisis.md) · [2️⃣ Generación con Claude](2-claude.md) · [3️⃣ Automatización](3-automatizacion.md) · [4️⃣ Regresión](4-regresion.md) · **5️⃣ Jenkins y Xray**

</div>

---

# 5️⃣ Jenkins y Xray
<sub>🇬🇧 Jenkins and Xray · 🇫🇷 Jenkins et Xray</sub>

```mermaid
flowchart LR
    A[Git / Bitbucket] --> B
    subgraph J[Jenkins]
      direction LR
      B[Checkout] --> C[Maven + Karate] --> D[Reportes] --> E[cucumber.json + info.json]
    end
    E --> X[Xray: Test Execution en el Test Plan]
```

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'TEST_SCOPE', choices: ['SMOKE', 'TARGETED', 'FULL'],
               description: 'Test execution scope')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Execute Tests') {
            steps {
                script {
                    def tags = [SMOKE: '@smoke', TARGETED: '@coupon']
                    def tag = tags[params.TEST_SCOPE]
                    def options = tag ? "-Dkarate.options=\"--tags ${tag}\"" : ''
                    sh "mvn clean test ${options}"
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'target/karate-reports/**', allowEmptyArchive: true
            junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true

            withCredentials([string(credentialsId: 'xray-client-id', variable: 'XRAY_ID'),
                             string(credentialsId: 'xray-client-secret', variable: 'XRAY_SECRET')]) {
                sh '''
                    jq -s add target/karate-reports/*.json > target/cucumber.json
                    BODY=$(jq -n --arg id "$XRAY_ID" --arg secret "$XRAY_SECRET" \
                        '{client_id: $id, client_secret: $secret}')
                    TOKEN=$(curl -sf -H "Content-Type: application/json" -d "$BODY" \
                        https://xray.cloud.getxray.app/api/v2/authenticate | tr -d '"')
                    curl -sf -H "Authorization: Bearer $TOKEN" \
                        -F results=@target/cucumber.json -F info=@info.json \
                        https://xray.cloud.getxray.app/api/v2/import/execution/cucumber/multipart
                '''
            }
        }
    }
}
```

Requiere un agente Linux con Java, Maven, <code>jq</code> y <code>curl</code>, y las dos credenciales de Xray en Jenkins.<br>
<sub>🇬🇧 <i>Requires a Linux agent with Java, Maven, <code>jq</code> and <code>curl</code>, plus the two Xray credentials in Jenkins.</i></sub><br>
<sub>🇫🇷 <i>Nécessite un agent Linux avec Java, Maven, <code>jq</code> et <code>curl</code>, et les deux identifiants Xray dans Jenkins.</i></sub>

`info.json` (Xray Cloud)

```json
{
  "fields": {
    "project": { "key": "QA" },
    "summary": "Automated Coupon Regression",
    "issuetype": { "name": "Test Execution" }
  },
  "xrayFields": { "testPlanKey": "QA-100", "environments": ["QA"] }
}
```

El tag <code>@TEST_QA-xxx</code> vincula cada escenario con su Test en Xray.<br>
<sub>🇬🇧 <i>The <code>@TEST_QA-xxx</code> tag links each scenario to its Xray Test.</i></sub><br>
<sub>🇫🇷 <i>Le tag <code>@TEST_QA-xxx</code> relie chaque scénario à son Test Xray.</i></sub>

## Ante un fallo
<sub>🇬🇧 When a test fails · 🇫🇷 En cas d'échec</sub>

Con ayuda de Claude analizo logs y confirmo si es producto, datos o entorno antes de abrir el defecto.<br>
<sub>🇬🇧 <i>With Claude's help I analyse logs and confirm whether it is product, data or environment before raising a defect.</i></sub><br>
<sub>🇫🇷 <i>Avec l'aide de Claude, j'analyse les logs et je confirme s'il s'agit du produit, des données ou de l'environnement avant d'ouvrir un défaut.</i></sub>

Nunca envío a Claude datos personales ni credenciales.<br>
<sub>🇬🇧 <i>I never send Claude personal data or credentials.</i></sub><br>
<sub>🇫🇷 <i>Je n'envoie jamais à Claude de données personnelles ni d'identifiants.</i></sub>

---

<div align="center">

[⬅️ Regresión](4-regresion.md) · [🏠 Inicio](../README.md)

</div>
