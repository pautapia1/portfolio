<div align="center">

[🏠 Inicio](../README.md) · **1️⃣ Análisis** · [2️⃣ Generación con Claude](2-claude.md) · [3️⃣ Automatización](3-automatizacion.md) · [4️⃣ Regresión](4-regresion.md) · [5️⃣ Jenkins y Xray](5-jenkins-xray.md)

</div>

---

# 1️⃣ Análisis
<sub>🇬🇧 Analysis · 🇫🇷 Analyse</sub>

## Historia de usuario
<sub>🇬🇧 User story · 🇫🇷 User story</sub>

Como cliente, quiero aplicar un cupón a mi carrito para obtener un descuento.<br>
<sub>🇬🇧 <i>As a customer, I want to apply a coupon to my cart to get a discount.</i></sub><br>
<sub>🇫🇷 <i>En tant que client, je veux appliquer un coupon à mon panier pour obtenir une remise.</i></sub>

## Criterios de aceptación
<sub>🇬🇧 Acceptance criteria · 🇫🇷 Critères d'acceptation</sub>

| ID | Criterio<br><sub>🇬🇧 <i>Criterion</i></sub><br><sub>🇫🇷 <i>Critère</i></sub> |
|---|---|
| CA-1 | El cupón debe existir y estar activo.<br><sub>🇬🇧 <i>The coupon must exist and be active.</i></sub><br><sub>🇫🇷 <i>Le coupon doit exister et être actif.</i></sub> |
| CA-2 | El cupón no debe estar vencido.<br><sub>🇬🇧 <i>The coupon must not be expired.</i></sub><br><sub>🇫🇷 <i>Le coupon ne doit pas être expiré.</i></sub> |
| CA-3 | El carrito debe sumar al menos 50 €.<br><sub>🇬🇧 <i>The cart total must be at least €50.</i></sub><br><sub>🇫🇷 <i>Le panier doit atteindre au moins 50 €.</i></sub> |
| CA-4 | El descuento es del 10 %.<br><sub>🇬🇧 <i>The discount is 10%.</i></sub><br><sub>🇫🇷 <i>La remise est de 10 %.</i></sub> |
| CA-5 | Un rechazo debe indicar el motivo.<br><sub>🇬🇧 <i>A rejection must state the reason.</i></sub><br><sub>🇫🇷 <i>Un refus doit indiquer le motif.</i></sub> |

## Contrato de la API (ficticio)
<sub>🇬🇧 API contract (fictitious) · 🇫🇷 Contrat d'API (fictif)</sub>

```text
POST /coupons/{code}/apply
Body:  { "cartId": "...", "userId": "..." }

200 -> { "applied": true,  "discount": 10.00, "finalAmount": 90.00 }
400 -> { "applied": false, "errorCode": "COUPON_EXPIRED" | "COUPON_MIN_NOT_MET" }
```

## Riesgos principales
<sub>🇬🇧 Main risks · 🇫🇷 Principaux risques</sub>

- Aceptar cupones vencidos.<br><sub>🇬🇧 <i>Accepting expired coupons.</i></sub><br><sub>🇫🇷 <i>Accepter des coupons expirés.</i></sub>
- Calcular mal el descuento en los valores límite.<br><sub>🇬🇧 <i>Wrong discount at boundary values.</i></sub><br><sub>🇫🇷 <i>Remise mal calculée aux valeurs limites.</i></sub>
- Superar el límite de uso por concurrencia.<br><sub>🇬🇧 <i>Exceeding the usage limit under concurrency.</i></sub><br><sub>🇫🇷 <i>Dépasser la limite d'utilisation en cas de concurrence.</i></sub>

---

<div align="center">

[Generación con Claude ➡️](2-claude.md)

</div>
