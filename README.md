# Zona Rentable
## Análisis territorial para cualquier giro comercial en la CDMX
### Caso demostrativo: tienda de conveniencia en Moctezuma, Venustiano Carranza

> [!IMPORTANT]
> **Demo publicada:** [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/)  
> **Qué ofrezco:** Un motor local de análisis territorial y comercial para la CDMX capaz de evaluar ubicaciones y giros comerciales, ya demostrado en un caso real de tienda de conveniencia en Moctezuma.  
> **Estado:** `v0.1` funcional y demostrada en un caso · `v1.0` en desarrollo.  
> **Alcance de este repositorio:** Vitrina metodológica y técnica. No publica el código fuente completo, los algoritmos internos, los datos crudos ni archivos con datos de contacto de terceros.

## Índice

* [Cómo leer este README](#cómo-leer-este-readme)
* [Demo: qué puedes verificar](#demo-qué-puedes-verificar)
* [Qué cubre el motor](#qué-cubre-el-motor)
* [Caso demostrativo: Moctezuma](#caso-demostrativo-moctezuma)
* [Cómo funciona](#cómo-funciona)
* [Estado y documentación en desarrollo](#estado-y-documentación-en-desarrollo)

## Cómo leer este README

* Si vienes a ver la demo, empieza por [Demo: qué puedes verificar](#demo-qué-puedes-verificar).
* Si vienes a evaluar el alcance del motor y el caso real, revisa [Qué cubre el motor](#qué-cubre-el-motor) y [Caso demostrativo: Moctezuma](#caso-demostrativo-moctezuma).
* Si vienes a revisar cómo opera el flujo y los entregables, ve a [Cómo funciona](#cómo-funciona).

## Demo: qué puedes verificar

La demo muestra el caso **Moctezuma** (no todo el universo del motor). Las **60 celdas** corresponden a una malla de **500 m** sobre un círculo de **2 km** alrededor del pin; las poblaciones se reportan a **250, 500 y 1,000 m**. La demo es pública: tener el repositorio en privado no la vuelve privada; si se comparte solo con clientes, hay que enviar el enlace directamente.

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Portal / dashboard principal | [Ver portal](https://zona-rentable-demo.web.app/) | Lectura ejecutiva y criterios de decisión. |
| Dashboard de zonas candidatas | [Ver dashboard](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | 60 celdas, 4 zonas candidatas y mapa con OpenStreetMap. |
| Guía de decisión | [Abrir PDF](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Criterios y ruta de decisión. |
| Informe territorial | [Abrir PDF](https://zona-rentable-demo.web.app/pdf/informe-territorial.pdf) | Informe completo del caso. |

**Ruta sugerida:** portal → zonas candidatas → guía de decisión → informe territorial.

## Qué cubre el motor

**Zona Rentable** no es un estudio único de Moctezuma: es un motor local que ejecuta el mismo flujo para otra colonia y otro giro comercial en la CDMX. Lo que cambia entre corridas es el nivel de validación disponible en cada caso.

| Dimensión | Cobertura |
|---|---|
| Territorio | Toda la CDMX |
| Entrada de ubicación | Colonia, lat/lng o enlace de Google Maps |
| Colonias disponibles | 3,318 colonias de CDMX |
| Entrada de giro | Texto libre: “spa”, “pizzería”, “consultorio”, etc. |
| Familias comerciales | 279 familias curadas y SCIAN4 |
| Radio de análisis | 0.25 a 2.0 km alrededor del punto |
| Unidad de análisis | Radio, celdas de 500 m y AGEB |
| Universo DENUE | 462,732 registros de la CDMX |
| Censo por AGEB | 2,433 AGEB de la CDMX |
| Anclas OpenStreetMap | 30,558 registros de la CDMX |
| Movilidad | 6 bandas horarias, celdas CDMX (corte 2021) |
| Caso validado a fondo | Tienda de conveniencia en Moctezuma |

> [!NOTE]
> **Nota de alcance:** Que el flujo acepte “cualquier giro” no implica que todos tengan la misma precisión SCIAN ni que estén validados. Hoy el catálogo curado de giros tiene **4 entradas**, todas en estado pendiente.

## Caso demostrativo: Moctezuma

### Resultados principales

| Indicador | Resultado |
|---|---|
| Fichas levantadas | 41 |
| Fichas afines al giro | 35 (85.4%) |
| Fichas no afines | 6 (14.6%) |
| Proporción de afinidad, IC 95% Wilson | 71.6%–93.1% |
| Presencia web | 23 de 41 (cifra en revisión) |
| Cadenas con presencia web | 22 de 24 |
| Independientes con presencia web | 1 de 17 |
| Clasificación de oportunidad | 3 alta, 9 media, 29 baja |
| Celdas de la malla | 60 |
| Zonas candidatas | 4 celdas (1 celda por zona; *nota: `LEER_PRIMERO.txt` indica 3, discrepancia documental en revisión*) |
| Población estimada a 250 m | 3,805 habitantes |
| Población estimada a 500 m | 14,965 habitantes |
| Población estimada a 1 km | 52,487 habitantes |
| Unidades DENUE a 1 km | 2,742 |
| Anclas OSM a 1 km | 158 |

La población es una estimación por prorrateo de área desde AGEB, no un conteo directo dentro del radio. Las anclas OSM no miden afluencia. La movilidad SEDATU-BID no mide peatones únicos. Los conteos DENUE son sectoriales.

### Lectura por radio

| Radio | Población estimada | Unidades DENUE | Anclas OSM |
|---|---|---|---|
| 250 m | 3,805 | 190 | 14 |
| 500 m | 14,965 | 777 | 46 |
| 1,000 m | 52,487 | 2,742 | 158 |
| 2,000 m | No publicada | 10,342 | No publicado |

Los radios son círculos de referencia, no áreas de influencia real ni isócronas. Las cifras de 2 km se usan como contexto de la malla, no como población publicada.

## Cómo funciona

```text
Giro + ubicación + radio
        ↓
Resolución de giro a familia comercial / SCIAN
        ↓
Importación de fichas públicas de Google Maps (CSV/Excel)
        ↓
Cruce con DENUE, Censo 2020, OSM y movilidad SEDATU-BID
        ↓
Indicadores y scoring exploratorio
        ↓
Dashboards HTML + PDFs + Excel + CSV + KMZ
        ↓
ENTREGAS_CLIENTE / PARA_ENTREGAR
        ↓
Firebase Hosting (solo selección pública)
