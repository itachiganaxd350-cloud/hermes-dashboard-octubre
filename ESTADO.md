# ESTADO DEL PROYECTO — OCTUBRE 2026

## Identificación
- **Proyecto:** `C:\Users\ASUS\Documents\cierre-octubre-2026`
- **Repo:** `https://github.com/itachiganaxd350-cloud/hermes-dashboard-octubre` (ramas `main` y `gh-pages`)
- **En vivo:** `https://itachiganaxd350-cloud.github.io/hermes-dashboard-octubre/`
- **Fuente:** `C:\Users\ASUS\Desktop\CIERRE OCTUBRE  2026.xls` (7 hojas; se usan 5, se ignoran las 2 de septiembre)

## Estado actual
- ✅ Desplegado y verificado
- **Fidelidad:** 1.026 checks · 0 fallos
- Último bundle en vivo: `index-ChRVRjm0.js`

## Qué está hecho
- Secciones: Cierre Octubre («Así cerramos», presupuestos, crecimientos, margen/utilidad), Variación en Pesos (mes → real 2026), Variación en Kilos (completo + proyección 2027 + crecimiento), Nichos y Productos (dona/barras, filtros por tipo de cliente, Top N, buscador, tabla ordenable), Canales (3 vistas + detalle anual).
- KPIs: 6 con count-up; nav de chips; tema claro/oscuro; firma ASCII.
- `README.md`, `scripts/build_dataset.py`, `scripts/verify.py`.

## Qué falta / próximos pasos
- Nada pendiente de este mes.
- Posible mejora: comparativo histórico con septiembre / año.

## Decisiones tomadas
| Decisión | Motivo |
|---|---|
| Ignorar las hojas `CIERRE SEPTIEMBRE` y `CIERRE SEPTIEMBRE CIUDADES` | Ya existe el dashboard de septiembre |
| Pesos: solo Mes → Real 2026 en $ | Misma premisa que septiembre |
| Kilos: cuadro completo hasta proyección 2027 | Misma premisa que septiembre |
| Agrupar `EMPLEADOS TERRAZAS` + `EMPLEADOS COMERCIALIZADORA TA` en «EMPLEADOS» | Simplificar el filtro de productos |
| Participación total de canales calculada (comerc ÷ terrazas) | La celda del total viene vacía en el archivo |

## Notas de auditoría del archivo
- Hoja NICHOS suma **83.605 kg** vs «Así cerramos» **83.664,48 kg** → diferencia de 59,48 kg viene del origen.
- Participación 2026 (canales): celda del TOTAL vacía → el dashboard la calcula con el mismo criterio y lo indica en el pie.
- Crecimiento A/A −2,50% y M/M +17,75% tal como figuran en el cierre.
