# Bitácora — Perfil preliminar del piloto Monarca

**Fecha:** 2026-12-02  
**Etapa:** Exploración y calidad inicial de datos  
**Estado:** Preliminar; no equivale a aprobación del sponsor, Riesgo o Compliance.

## Material utilizado

- Guía del estudiante del caso Monarca.
- Internal Solution Brief de Monarca.
- `monarca_clientes_campana.csv`, adjunto a la conversación.

El brief define el caso como ficticio. El usuario autorizó el análisis local del piloto. El CSV no se copió al repositorio; esta entrada solo conserva resultados agregados.

## Resultados de la revisión

- 5.000 registros y 14 columnas.
- 5.000 identificadores únicos.
- No se encontraron filas duplicadas ni celdas vacías.
- La variable objetivo `tomo_credito` tiene 375 positivos de 5.000 (**7,5%**), consistente con el brief.
- La prevalencia de la clase positiva es baja; las evaluaciones posteriores deberán priorizar métricas de ranking y de clase minoritaria en vez de exactitud global por sí sola.

### Tasas observadas por grupos

| Variable / grupo | Registros | Tasa `tomo_credito = 1` |
| --- | ---: | ---: |
| Abrió campaña anterior: sí | 1.784 | 15,08% |
| Abrió campaña anterior: no | 3.216 | 3,30% |
| Crédito previo: sí | 1.509 | 13,12% |
| Crédito previo: no | 3.491 | 5,07% |
| Mora últimos 12 meses: sí | 699 | 0,86% |
| Mora últimos 12 meses: no | 4.301 | 8,58% |
| Canal App | 3.401 | 8,17% |
| Canal Web | 1.041 | 6,34% |
| Canal SMS | 558 | 5,56% |

Las diferencias son descriptivas del piloto y **no prueban causalidad**. En particular, la relación observada con mora no autoriza a cambiar filtros ni políticas: la elegibilidad sigue bajo decisión de Riesgo.

## Decisiones y criterio aplicado

1. `pagos_credito_monarca_90d` no se debe usar como predictor del piloto. El dato está definido respecto a la extracción del 20 de noviembre de 2026, posterior al cutoff de campaña del 15 de julio de 2026. Usarlo sin evidencia de una versión histórica disponible al cutoff introduciría fuga temporal.
2. No se eliminaron ni modificaron registros. Los valores extremos de ingreso y saldo requieren validar unidades y definiciones con sus fuentes antes de decidir un tratamiento.
3. No se entrenó ni evaluó un modelo en esta etapa; estas tasas no deben presentarse como desempeño predictivo.
4. El perfil es preliminar porque el inventario de fuentes, los responsables individuales y la evidencia formal de permisos siguen pendientes. El alcance se limitó al archivo ficticio adjunto, según la autorización del usuario.

## Siguiente paso

Revisar el borrador de alcance y responsables con el sponsor; completar el inventario de fuentes y documentar las aprobaciones aplicables antes de cerrar las dependencias de las tareas de calidad y modelado.

## Evidencia detallada

Ver [perfil preliminar de calidad del piloto](../tasks/u1/004-data-quality-profile.md) para rangos, cuantiles, conteos por categoría y comprobaciones reproducibles.
