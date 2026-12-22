# Caso práctico QA Automation
## Gestión de cupones y estrategia de pruebas de regresión

**Paula Tapia | Senior QA Automation**

Java · Maven · Karate · Jenkins · REST API · Git · Jira/Xray · CI/CD · Claude AI

---

## 1. Descripción del proyecto

Este caso práctico presenta una estrategia de QA orientada a validar la funcionalidad de gestión y aplicación de cupones promocionales en una aplicación de comercio electrónico.

El objetivo es demostrar un enfoque integral de calidad de software, desde el análisis funcional y el diseño de pruebas hasta la automatización de escenarios, la ejecución continua y el seguimiento de resultados.

Se contemplan pruebas funcionales, de API, regresión, análisis de impacto y automatización asistida por inteligencia artificial.

### Objetivos

- Validar las reglas de negocio relacionadas con los cupones.
- Identificar escenarios positivos, negativos y casos límite.
- Diseñar y automatizar pruebas de API con Karate.
- Definir una estrategia de regresión basada en el impacto de los cambios.
- Integrar la ejecución automatizada en Jenkins.
- Gestionar resultados y defectos mediante Jira/Xray.
- Utilizar Claude como apoyo para el diseño y la generación de pruebas automatizadas.

---

## 2. Análisis funcional

### Funcionalidad: aplicación de cupones

El sistema permite aplicar códigos promocionales a una compra, siempre que se cumplan determinadas condiciones.

**Reglas de negocio consideradas:**

| Regla | Descripción |
|---|---|
| Código válido | El cupón debe existir y estar activo. |
| Fecha de vigencia | La fecha actual debe estar dentro del período de validez. |
| Compra mínima | El importe del carrito debe cumplir el mínimo requerido. |
| Uso máximo | El cupón no debe haber superado su límite de utilización. |
| Compatibilidad | El cupón debe ser compatible con los productos del carrito. |
| Usuario | El usuario debe cumplir las condiciones de elegibilidad. |
| Aplicación | El descuento debe calcularse correctamente. |

### Riesgos identificados

- Aplicación de cupones vencidos.
- Descuentos incorrectos por errores de cálculo.
- Aplicación simultánea de promociones incompatibles.
- Problemas de concurrencia cuando varios usuarios utilizan el mismo cupón.
- Errores relacionados con fechas, zonas horarias o límites de utilización.
- Inconsistencias entre el importe del carrito y el total del pedido.

---

## 3. Diseño de pruebas

El diseño de pruebas se basa en técnicas de testing funcional, análisis de riesgos y criterios de aceptación.

### Técnicas aplicadas

- Partición de equivalencia.
- Análisis de valores límite.
- Tablas de decisión.
- Pruebas basadas en reglas de negocio.
- Pairwise testing.
- Análisis de escenarios positivos y negativos.

### Ejemplos de escenarios

| ID | Escenario | Resultado esperado |
|---|---|---|
| TC-001 | Aplicar un cupón válido | Cupón aplicado correctamente. |
| TC-002 | Aplicar un cupón inexistente | Mensaje de error. |
| TC-003 | Aplicar un cupón vencido | Aplicación rechazada. |
| TC-004 | Compra inferior al mínimo | Aplicación rechazada. |
| TC-005 | Cupón que alcanzó su límite | Aplicación rechazada. |
| TC-006 | Aplicar un cupón incompatible | Aplicación rechazada. |
| TC-007 | Aplicar un cupón válido con importe límite | Cálculo correcto del descuento. |
| TC-008 | Reutilizar un cupón de uso único | Segunda utilización rechazada. |

### Ejemplo de criterios de aceptación

**Historia de usuario**

Como cliente, quiero aplicar un código promocional a mi carrito para obtener un descuento sobre mi compra.

**Criterios de aceptación:**

1. El sistema debe validar que el código exista.
2. El cupón debe encontrarse dentro de su período de vigencia.
3. El importe del carrito debe cumplir las condiciones de compra mínima.
4. El descuento debe calcularse según las reglas configuradas.
5. El sistema debe informar claramente el motivo cuando el cupón no pueda aplicarse.

---

## 4. Automatización de pruebas con Karate

### Objetivo

Automatizar las validaciones funcionales de la API de cupones utilizando Karate, Java y Maven.

La automatización permite ejecutar escenarios de forma independiente, reutilizar datos y validar tanto las respuestas HTTP como las reglas de negocio.

### Ejemplo de escenario automatizado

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

*Ejemplo ilustrativo: endpoint, datos y contrato sujetos a la implementación real de la API.*

### Buenas prácticas

- Separación entre configuración, datos y escenarios.
- Reutilización de funciones y componentes comunes.
- Validación de códigos HTTP y estructuras JSON.
- Uso de tags para organizar las ejecuciones.
- Independencia de los escenarios.
- Gestión de datos de prueba y ambientes.
- Evidencias y reportes de ejecución.

### Estructura orientativa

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

## 5. Generación asistida de pruebas con Claude AI

La inteligencia artificial puede incorporarse al proceso de QA como herramienta de apoyo para el análisis de requisitos, el diseño de escenarios y la generación de scripts automatizados.

En este enfoque, Claude y Claude Code se utilizan para transformar información funcional en propuestas concretas de pruebas, manteniendo la revisión y validación técnica bajo responsabilidad del QA.

### Flujo de trabajo

```mermaid
flowchart TD
    A[Historia de usuario y criterios de aceptación] --> B[Análisis con Claude]
    B --> C[Identificación de escenarios]
    C --> D[Generación del caso de prueba]
    D --> E[Generación del script Karate]
    E --> F[Revisión técnica del QA]
    F --> G[Ejecución automatizada]
    G --> H[Análisis de resultados]
    H --> I[Actualización de cobertura y documentación]
```

### Ejemplo práctico: generación de un test determinado

**Entrada para Claude**

Historia de usuario:

Como cliente, quiero aplicar un cupón promocional a mi carrito para obtener un descuento.

Criterios de aceptación:

- El cupón debe existir y estar activo.
- El carrito debe cumplir el importe mínimo.
- El descuento debe calcularse correctamente.
- Si el cupón está vencido, la API debe rechazar la operación.

**Prompt de generación**

```text
Actúa como Senior QA Automation Engineer.

Analiza la historia de usuario y los criterios de aceptación.

Necesito generar un caso de prueba específico:

Test: Aplicación de un cupón vencido.

Genera:

1. Identificador y título del test.
2. Objetivo.
3. Precondiciones.
4. Datos de prueba.
5. Pasos de ejecución.
6. Resultado esperado.
7. Validaciones de API.
8. Script automatizado utilizando Karate.

Condiciones técnicas:
- Utilizar sintaxis nativa de Karate.
- No utilizar Selenium.
- Validar status HTTP y contenido JSON.
- Mantener el escenario independiente.
- No inventar campos o contratos que no estén definidos.
- Si falta información, indicar qué datos deben confirmarse.

El resultado debe ser claro, reutilizable y orientado a automatización.
```

### Resultado esperado: caso de prueba

| Campo | Definición |
|---|---|
| ID | TC-003 |
| Título | Rechazar la aplicación de un cupón vencido |
| Objetivo | Validar la vigencia del cupón. |
| Precondición | Existe un cupón cuya fecha de expiración ya pasó. |
| Datos | Código: EXPIRED2026 |
| Acción | Enviar una solicitud para aplicar el cupón. |
| Resultado esperado | La API rechaza la aplicación e informa que el cupón está vencido. |

### Ejemplo de script generado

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

*El código es una propuesta ilustrativa. El status HTTP y los nombres de los campos deben ajustarse al contrato real de la API.*

### Revisión y validación humana

La generación mediante IA no sustituye el análisis del QA.

Antes de incorporar un test al repositorio, es necesario:

- Verificar que el escenario respete los criterios de aceptación.
- Confirmar que los datos y contratos sean correctos.
- Revisar las aserciones y los resultados esperados.
- Comprobar que no existan dependencias entre escenarios.
- Ejecutar el test y validar su comportamiento.
- Revisar que aporte cobertura nueva y no duplique casos existentes.

### Posibles aplicaciones de Claude Code

- Analizar historias de usuario y criterios de aceptación.
- Proponer escenarios positivos, negativos y casos límite.
- Generar scripts Karate a partir de casos de prueba aprobados.
- Revisar scripts existentes y detectar posibles omisiones.
- Identificar escenarios duplicados.
- Sugerir mejoras de cobertura.
- Analizar errores de ejecución y logs.
- Apoyar la documentación técnica de las pruebas.

---

## 6. Estrategia de pruebas de regresión

La estrategia de regresión se define teniendo en cuenta el alcance del cambio, los componentes afectados y el riesgo funcional.

### Tipos de ejecución

| Tipo | Objetivo | Alcance |
|---|---|---|
| Smoke | Validar funcionalidades críticas. | Pruebas esenciales. |
| Targeted | Validar componentes afectados. | Pruebas seleccionadas por impacto. |
| Full Regression | Validar el comportamiento global. | Suite completa de regresión. |

### Retesting vs Regression Testing

**Retesting**

Verifica que un defecto corregido haya sido solucionado.

**Regression Testing**

Verifica que los cambios realizados no hayan afectado funcionalidades existentes.

### Ejemplo de selección de regresión

| Cambio | Pruebas recomendadas |
|---|---|
| Modificación del cálculo del descuento | Cálculo, límites y carrito. |
| Modificación de la vigencia | Cupones activos y vencidos. |
| Modificación del límite de utilización | Uso máximo y concurrencia. |
| Modificación de la API | Contrato, validaciones y regresión de integración. |

La selección de pruebas debe basarse en el análisis de impacto y en la relación entre los componentes modificados y los escenarios existentes.

---

## 7. Análisis de impacto de cambios de código

El análisis de impacto permite identificar qué pruebas deben ejecutarse cuando se modifica una parte del sistema.

### Ejemplo

Cambio realizado:

```text
CouponValidationService.java
```

Componentes potencialmente afectados:

```text
Coupon API
    |
    ├── CouponValidationService
    ├── Cart Service
    ├── Promotion Service
    └── Order Service
```

### Pruebas relacionadas

- Validación de cupones activos.
- Validación de cupones vencidos.
- Compra mínima.
- Límites de utilización.
- Compatibilidad entre promociones.
- Cálculo del descuento.
- Actualización del total del carrito.
- Persistencia del pedido.

### Objetivo

Evitar ejecuciones innecesarias sin comprometer la cobertura de las funcionalidades afectadas.

El análisis puede apoyarse en:

- Pull Requests y diferencias de código.
- Dependencias entre componentes.
- Tags de Karate.
- Trazabilidad entre requisitos y casos de prueba.
- Historial de defectos.
- Resultados de ejecuciones anteriores.

---

## 8. Integración CI/CD con Jenkins

La automatización se integra en Jenkins para ejecutar las pruebas de forma controlada y repetible.

### Flujo de ejecución

```mermaid
flowchart TD
    A[Git / Bitbucket] --> B[Jenkins]
    B --> C[Checkout]
    C --> D[Maven]
    D --> E[Karate Tests]
    E --> F[Generate Reports]
    F --> G[Analyze Results]
    G --> H[Jira / Xray]
```

### Ejemplo de Jenkinsfile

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

*Ejemplo orientativo para un agente Jenkins Linux. Para agentes Windows se deben adaptar los comandos `sh` a `bat` o PowerShell. Los tags y las rutas de reportes deben corresponder a la configuración real del proyecto.*

### Quality Gates

- Ejecución correcta de los escenarios críticos.
- Ausencia de errores bloqueantes.
- Disponibilidad de reportes.
- Identificación de escenarios fallidos.
- Seguimiento de defectos.
- Control de resultados antes de promover una versión.

---

## 9. Integración con Jira/Xray y gestión de resultados

La integración con Jira/Xray permite mantener la trazabilidad entre requisitos, casos de prueba y ejecuciones automatizadas.

### Flujo de integración

```mermaid
flowchart TD
    A[Jenkins] --> B[Karate Execution]
    B --> C[cucumber.json]
    C --> D[info.json]
    D --> E[Xray API]
    E --> F[Test Execution]
    F --> G[Test Plan / Test Cases]
    G --> H[Results and Traceability]
```

### Información gestionada

| Elemento | Función |
|---|---|
| Test Plan | Agrupar y organizar las pruebas planificadas. |
| Test Case | Identificar cada caso de prueba. |
| Test Execution | Registrar una ejecución automatizada. |
| Cucumber Report | Informar los resultados de los escenarios. |
| info.json | Incorporar información adicional de la ejecución. |
| Defect | Registrar y realizar el seguimiento de errores. |

### Ejemplo de información de integración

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

La asociación de casos automatizados puede gestionarse mediante identificadores de Test Case incluidos en los tags o en la configuración de integración, según el mecanismo utilizado por el proyecto.

### Análisis de reportes

Después de cada ejecución se revisan:

- Escenarios exitosos y fallidos.
- Errores de aserción.
- Errores de infraestructura o disponibilidad.
- Fallos de datos de prueba.
- Diferencias respecto de ejecuciones anteriores.
- Impacto sobre la cobertura funcional.

### Reporte y seguimiento de incidencias

Cuando se detecta un fallo, el QA debe analizar la evidencia antes de registrar un defecto.

Información recomendada:

| Campo | Descripción |
|---|---|
| Summary | Descripción breve del problema. |
| Environment | Ambiente donde se reprodujo. |
| Test Case | Caso de prueba relacionado. |
| Steps | Pasos para reproducir el error. |
| Expected Result | Resultado esperado. |
| Actual Result | Resultado obtenido. |
| Evidence | Logs, respuesta API y reportes. |
| Severity / Priority | Clasificación del impacto. |

El objetivo es facilitar la reproducción, el análisis de causa raíz y la trazabilidad entre el defecto y las pruebas automatizadas.

---

## 10. Consideraciones adicionales de calidad

Además de las validaciones funcionales, se consideran otros aspectos relevantes:

### Concurrencia

Validar el comportamiento cuando varios usuarios intentan utilizar simultáneamente un cupón con un límite de utilización.

### Seguridad

Verificar que los usuarios no puedan aplicar cupones para los que no tienen autorización.

### Fechas y zonas horarias

Validar correctamente las fechas de inicio y expiración, incluyendo límites horarios y diferencias de zona horaria.

### Rendimiento

Utilizar Gatling para evaluar tiempos de respuesta y comportamiento bajo carga.

### Mantenibilidad

Mantener escenarios independientes, reutilizables y organizados para facilitar su evolución.

---

## 11. Conclusión

Este caso práctico refleja un enfoque integral de QA Automation que combina análisis funcional, diseño de pruebas, automatización de APIs, regresión, análisis de impacto e integración continua.

La incorporación de Claude AI permite acelerar tareas de diseño y generación de pruebas, mejorar el análisis de cobertura y facilitar la revisión de scripts automatizados.

La calidad no depende únicamente de automatizar escenarios, sino también de diseñar pruebas relevantes, validar resultados, analizar riesgos y mantener una trazabilidad efectiva durante todo el ciclo de desarrollo.

**Tecnologías y herramientas:** Java · Maven · Karate · Jenkins · REST API · Git · Bitbucket · Jira/Xray · Gatling · Claude AI · CI/CD.