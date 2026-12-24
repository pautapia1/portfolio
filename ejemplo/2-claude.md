<div align="center">

[🏠 Inicio](../README.md) · [1️⃣ Análisis](1-analisis.md) · **2️⃣ Generación con Claude** · [3️⃣ Automatización](3-automatizacion.md) · [4️⃣ Regresión](4-regresion.md) · [5️⃣ Jenkins y Xray](5-jenkins-xray.md)

</div>

---

# 2️⃣ Generación con Claude
<sub>🇬🇧 Generation with Claude · 🇫🇷 Génération avec Claude</sub>

Claude convierte requisitos en escenarios y scripts; yo los apruebo.<br>
<sub>🇬🇧 <i>Claude turns requirements into scenarios and scripts; I approve them.</i></sub><br>
<sub>🇫🇷 <i>Claude transforme les exigences en scénarios et scripts ; je les valide.</i></sub>

```mermaid
flowchart LR
    A[Requisitos y contrato] --> B[Claude propone] --> C{QA aprueba}
    C -- ajustes --> B
    C -- sí --> D[Claude genera Karate] --> E[QA revisa y ejecuta]
```

## Paso 1: dar contexto a Claude Code
<sub>🇬🇧 Step 1: give Claude Code context · 🇫🇷 Étape 1 : donner le contexte à Claude Code</sub>

Un archivo <code>CLAUDE.md</code> en el repositorio fija las convenciones para no repetirlas en cada petición.<br>
<sub>🇬🇧 <i>A <code>CLAUDE.md</code> file in the repository sets the conventions, so they are not repeated in every request.</i></sub><br>
<sub>🇫🇷 <i>Un fichier <code>CLAUDE.md</code> dans le dépôt fixe les conventions, sans les répéter à chaque demande.</i></sub>

```markdown
# Convenciones de test
- Karate 1.x, sin Selenium.
- Features en src/test/resources/features/coupons/.
- Datos en src/test/resources/data/.
- Tags: @coupon, @smoke, @regression, @negative.
- No modificar el contrato de la API.
```

## Paso 2: el prompt
<sub>🇬🇧 Step 2: the prompt · 🇫🇷 Étape 2 : le prompt</sub>

```text
Actúa como Senior QA Automation Engineer.

Lee la historia de usuario, los criterios CA-1 a CA-5 y el contrato de la API.

1. Propón los escenarios (positivos, negativos y límite) en una tabla,
   indicando el criterio que cubre cada uno y la técnica usada.
2. Espera mi aprobación.
3. Genera los .feature de Karate de los escenarios aprobados.

Reglas:
- No inventes campos, códigos ni mensajes que no estén en el contrato.
- Si falta información, pregunta en lugar de suponer.
- Cada escenario debe ser independiente.
```

## Paso 3: escenarios propuestos
<sub>🇬🇧 Step 3: proposed scenarios · 🇫🇷 Étape 3 : scénarios proposés</sub>

| ID | Escenario<br><sub>🇬🇧 <i>Scenario</i></sub><br><sub>🇫🇷 <i>Scénario</i></sub> | Criterio<br><sub>🇬🇧 <i>Criterion</i></sub><br><sub>🇫🇷 <i>Critère</i></sub> | Técnica<br><sub>🇬🇧 <i>Technique</i></sub><br><sub>🇫🇷 <i>Technique</i></sub> |
|---|---|---|---|
| TC-001 | Cupón válido<br><sub>🇬🇧 <i>Valid coupon</i></sub><br><sub>🇫🇷 <i>Coupon valide</i></sub> | CA-1, CA-4 | Equivalencia<br><sub>🇬🇧 <i>Equivalence</i></sub><br><sub>🇫🇷 <i>Équivalence</i></sub> |
| TC-002 | Cupón vencido<br><sub>🇬🇧 <i>Expired coupon</i></sub><br><sub>🇫🇷 <i>Coupon expiré</i></sub> | CA-2, CA-5 | Negativo<br><sub>🇬🇧 <i>Negative</i></sub><br><sub>🇫🇷 <i>Négatif</i></sub> |
| TC-003 | Carrito de 49,99 €<br><sub>🇬🇧 <i>€49.99 cart</i></sub><br><sub>🇫🇷 <i>Panier à 49,99 €</i></sub> | CA-3, CA-5 | Valor límite<br><sub>🇬🇧 <i>Boundary value</i></sub><br><sub>🇫🇷 <i>Valeur limite</i></sub> |
| TC-004 | Carrito de 50,00 €<br><sub>🇬🇧 <i>€50.00 cart</i></sub><br><sub>🇫🇷 <i>Panier à 50,00 €</i></sub> | CA-3, CA-4 | Valor límite<br><sub>🇬🇧 <i>Boundary value</i></sub><br><sub>🇫🇷 <i>Valeur limite</i></sub> |

## Paso 4: preguntas abiertas de Claude
<sub>🇬🇧 Step 4: Claude's open questions · 🇫🇷 Étape 4 : questions ouvertes de Claude</sub>

- ¿Qué código se devuelve si el cupón no existe o está inactivo?<br><sub>🇬🇧 <i>What is returned if the coupon does not exist or is inactive?</i></sub><br><sub>🇫🇷 <i>Que renvoie l'API si le coupon n'existe pas ou est inactif ?</i></sub>
- ¿El cupón vence al inicio o al final del día, y en qué zona horaria?<br><sub>🇬🇧 <i>Does the coupon expire at the start or end of the day, and in which time zone?</i></sub><br><sub>🇫🇷 <i>Le coupon expire-t-il au début ou à la fin de la journée, et dans quel fuseau horaire ?</i></sub>

Estos casos quedan pendientes hasta tener respuesta, en lugar de inventar el comportamiento.<br>
<sub>🇬🇧 <i>These cases stay pending until answered, instead of making up the behaviour.</i></sub><br>
<sub>🇫🇷 <i>Ces cas restent en attente d'une réponse, au lieu d'inventer le comportement.</i></sub>

## Paso 5: revisión QA
<sub>🇬🇧 Step 5: QA review · 🇫🇷 Étape 5 : revue QA</sub>

- Cada test cubre un criterio y no duplica otro.<br><sub>🇬🇧 <i>Each test covers a criterion and duplicates none.</i></sub><br><sub>🇫🇷 <i>Chaque test couvre un critère sans doublon.</i></sub>
- No hay campos ni códigos inventados.<br><sub>🇬🇧 <i>No invented fields or codes.</i></sub><br><sub>🇫🇷 <i>Aucun champ ni code inventé.</i></sub>
- Las aserciones comprueban valores exactos.<br><sub>🇬🇧 <i>Assertions check exact values.</i></sub><br><sub>🇫🇷 <i>Les assertions vérifient des valeurs exactes.</i></sub>
- Se ejecuta solo y en paralelo.<br><sub>🇬🇧 <i>It runs alone and in parallel.</i></sub><br><sub>🇫🇷 <i>Il s'exécute seul et en parallèle.</i></sub>

```gherkin
# Débil: pasa aunque el descuento sea incorrecto
And match response.discount == '#number'

# Correcto: 10 % de un carrito de 100 €
And match response.discount == 10
```

---

<div align="center">

[⬅️ Análisis](1-analisis.md) · [Automatización ➡️](3-automatizacion.md)

</div>
