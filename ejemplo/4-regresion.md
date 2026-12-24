<div align="center">

[🏠 Inicio](../README.md) · [1️⃣ Análisis](1-analisis.md) · [2️⃣ Generación con Claude](2-claude.md) · [3️⃣ Automatización](3-automatizacion.md) · **4️⃣ Regresión** · [5️⃣ Jenkins y Xray](5-jenkins-xray.md)

</div>

---

# 4️⃣ Regresión
<sub>🇬🇧 Regression · 🇫🇷 Régression</sub>

| Ejecución<br><sub>🇬🇧 <i>Run</i></sub><br><sub>🇫🇷 <i>Exécution</i></sub> | Cuándo<br><sub>🇬🇧 <i>When</i></sub><br><sub>🇫🇷 <i>Quand</i></sub> | Filtro<br><sub>🇬🇧 <i>Filter</i></sub><br><sub>🇫🇷 <i>Filtre</i></sub> |
|---|---|---|
| Smoke | Tras cada despliegue.<br><sub>🇬🇧 <i>After each deployment.</i></sub><br><sub>🇫🇷 <i>Après chaque déploiement.</i></sub> | `@smoke` |
| Targeted | Cambio en cupones.<br><sub>🇬🇧 <i>Change in coupons.</i></sub><br><sub>🇫🇷 <i>Changement sur les coupons.</i></sub> | `@coupon` |
| Full | Antes de una release.<br><sub>🇬🇧 <i>Before a release.</i></sub><br><sub>🇫🇷 <i>Avant une release.</i></sub> | Sin filtro<br><sub>🇬🇧 <i>No filter</i></sub><br><sub>🇫🇷 <i>Sans filtre</i></sub> |

## Análisis de impacto
<sub>🇬🇧 Impact analysis · 🇫🇷 Analyse d'impact</sub>

Claude Code revisa el diff del Pull Request y propone qué tests ejecutar; yo confirmo la selección.<br>
<sub>🇬🇧 <i>Claude Code reviews the Pull Request diff and suggests which tests to run; I confirm the selection.</i></sub><br>
<sub>🇫🇷 <i>Claude Code examine le diff de la Pull Request et propose les tests à lancer ; je confirme la sélection.</i></sub>

```text
Revisa el diff de esta rama contra main.
Indica qué escenarios de Karate cubren el código modificado,
por qué, y qué cambios quedan sin cobertura.
```

Fuera de este ejemplo quedan rendimiento (Gatling), concurrencia, autorización y zonas horarias.<br>
<sub>🇬🇧 <i>Out of scope here: performance (Gatling), concurrency, authorisation and time zones.</i></sub><br>
<sub>🇫🇷 <i>Hors périmètre ici : performance (Gatling), concurrence, autorisation et fuseaux horaires.</i></sub>

---

<div align="center">

[⬅️ Automatización](3-automatizacion.md) · [Jenkins y Xray ➡️](5-jenkins-xray.md)

</div>
