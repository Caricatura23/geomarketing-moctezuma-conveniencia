# Zona Rentable · Caso de Estudio CDMX

**Análisis territorial e inteligencia de ubicación para decisiones comerciales e inmobiliarias en la Ciudad de México**  
*Caso demostrativo: polígono Moctezuma (Alcaldía Venustiano Carranza) — Tienda de Conveniencia (`SCIAN 4621`)*

> [!IMPORTANT]
> **Demo interactiva en vivo:** [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/)  
> Este repositorio presenta la **vitrina pública del caso de estudio** (tableros interactivos y reportes ejecutivos/técnicos) diseñada para responder dos preguntas reales de expansión comercial:
> 1. **¿En qué cuadrantes y esquinas de la zona conviene buscar un local?** *(escala 2 km)*
> 2. **Entre varios locales concretos, ¿cuál ofrece mejor equilibrio entre flujo, afinidad territorial y competencia?** *(escala 100 m)*

---

## Qué puedes ver en la demo (4 pantallas conectadas)

La aplicación web guía la lectura desde el diagnóstico general de la alcaldía hasta la evaluación esquina por esquina, compartiendo navegación unificada y buscador de coordenadas o enlaces de Google Maps:

| Paso | Pantalla en vivo | Qué muestra |
|---|---|---|
| **1. Resumen del Caso** | [index.html](https://zona-rentable-demo.web.app/) | Vista ejecutiva inicial con los hallazgos principales del estudio, acceso directo a las escalas de análisis y descarga de los dos reportes PDF. |
| **2. Radar CDMX** | [expansion-cdmx.html](https://zona-rentable-demo.web.app/expansion-cdmx.html#moctezuma) | Diagnóstico de salud comercial (`2023→2026`), contraste de permanencia entre cadenas e independientes, zonas descartadas por uso de suelo o infraestructura federal (AICM, parques) y espacio disponible por cuadrante. |
| **3. Explorar Zona 2 km** | [dashboard-zonas-candidatas.html](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Malla territorial de `500 × 500 m` (`60` celdas), flujo estimado en calles por horario, esquinas estratégicas priorizadas con frente comercial real y botón `+ Comparar` para enviar cualquier punto al Paso 4. |
| **4. Comparar Locales** | [comparador/](https://zona-rentable-demo.web.app/comparador/) | **Mesa de Trabajo** hiperlocal (escala `100 m`) para comparar ubicaciones lado a lado, revisar perfil del entorno (uso de suelo, oficinas, rivales cercanos, vocación multi-giro) y evaluar en vivo cualquier ubicación de campo. |

### Documentos descargables del caso (2 PDFs)

| Documento | Qué contiene | Enlace |
|---|---|---|
| **Dossier Ejecutivo (8 págs.)** | Lectura directa para toma de decisiones (sin jerga matemática): diagnóstico de la zona, supervivencia `2023→2026`, Top 5 esquinas priorizadas, comparativa de 7 ubicaciones, vocación comercial y filtros prácticos antes de rentar. | [pdf/dossier-ejecutivo.pdf](https://zona-rentable-demo.web.app/pdf/dossier-ejecutivo.pdf) |
| **Informe Técnico Completo (12 págs.)** | Respaldo metodológico, métricas de validación y **Atlas Cartográfico** en alta resolución (malla 500 m, red vial y flujos, zoom hiperlocal y polígonos AGEB). | [pdf/informe-tecnico.pdf](https://zona-rentable-demo.web.app/pdf/informe-tecnico.pdf) |

---

## Hallazgos clave del caso Moctezuma (`2023→2026`)

- **Crecimiento selectivo por formato:** En el radio de `2 km`, las **cadenas de conveniencia** pasaron de `52` a `81` unidades con **`94.2%` de permanencia** en 3 años, mientras que las **tiendas independientes** bajaron de `22` a `15` (**`31.8%` de permanencia**).
- **La esquina importa más que estar “sin rivales”:** Las ubicaciones en **esquina con frente comercial activo** registraron **`100%` de permanencia a 3 años** frente a **`92.1%`** en mitad de cuadra; al mismo tiempo, zonas con cero competencia aparente suelen esconder falta de flujo o restricciones de uso de suelo.
- **Filtro legal y físico obligatorio:** El análisis descarta automáticamente predios no comercializables (parques, camellones, vías rápidas, zonas de uso habitacional puro y equipamiento federal), concentrando la búsqueda únicamente en corredores y predios viables.
- **Dinámica horaria:** El comportamiento peatonal y vehicular cambia de forma marcada entre el día laboral y la franja vespertina–nocturna (`18:00–22:00`), lo que redefine qué esquinas captan mayor demanda real.

---

## Ranking de las 7 ubicaciones evaluadas (Escala 100 m)

Comparativa directa de los 7 puntos de referencia visibles en el **Paso 4 (Comparador Hiperlocal)**:

| # | Ubicación de referencia | Score | Lectura territorial CDMX | Perm. 3a | Captura estimada | Oficinas (500 m) | Rivales (250 / 560 m) |
|---:|---|---:|---|---:|---:|---:|---:|
| **1** | **Aurrera Eje 1 Nte (en vacío)** | **70.7** | Top 15% · Alta afinidad territorial | `91.6%` | `1,356` vec. (`0.29%`) | `469` | `1 / 6` |
| **2** | **F1 (1,-3) Polo flujo** | **68.4** | Top 17% · Afinidad media | `95.9%` | `1,255` vec. (`0.26%`) | `269` | `1 / 10` |
| **3** | **OXXO Iztaccíhuatl (en vacío)** | **64.9** | Top 29% · Zona competida | `90.2%` | `2,151` vec. (`0.46%`) | `184` | `3 / 11` |
| **4** | **Neto Moctezuma (en vacío)** | **62.4** | Top 39% · Zona competida | `87.5%` | `992` vec. (`0.21%`) | `290` | `2 / 15` |
| **5** | **Celda 0,2 (#1 malla)** | **61.2** | Top 64% · Afinidad media | `86.6%` | `1,453` vec. (`0.31%`) | `37` | `1 / 6` |
| **6** | **Z1 (-1,2) Vacío** | **60.4** | Top 68% · Vacío comercial | `84.9%` | `1,879` vec. (`0.39%`) | `18` | `0 / 3` |
| **7** | **Z2 (-2,3) 1 oferta** | **59.5** | Top 43% · Afinidad media | `82.9%` | `1,836` vec. (`0.38%`) | `387` | `0 / 3` |

---

## Enfoque analítico y fuentes utilizadas

- **Fuentes públicas integradas:** INEGI (Censo de Población y Vivienda 2020 y padrón longitudinal DENUE `2023→2026`), SEDUVI CDMX (zonificación y uso de suelo), red vial de OpenStreetMap y capas públicas de entorno urbano y movilidad de la Ciudad de México.
- **Métodos aplicados:** estadística espacial, modelado de capacidad sectorial con validación cruzada, asignación gravitacional origen–destino sobre red vial con sentidos de circulación, modelos de captura comercial tipo Huff y cartografía temática en alta resolución.
- **Escalabilidad del enfoque:** aunque esta vitrina ilustra el caso de una tienda de conveniencia en Moctezuma, la metodología está diseñada para adaptarse a otras alcaldías, colonias y giros comerciales de la CDMX.

---

> [!NOTE]
> **Alcance del repositorio y autoría:** Este repositorio contiene exclusivamente la **vitrina pública del caso demostrativo** (tableros compilados y documentación editorial de portafolio). El motor de cálculo, los pipelines de procesamiento y la arquitectura analítica son desarrollo privado del autor y no se distribuyen públicamente.  
> **Nota metodológica:** Los indicadores de flujo y captura son estimaciones territoriales comparativas basadas en fuentes públicas y modelado espacial (sin aforos físicos en campo). No constituyen garantía de ventas ni rentabilidad y no sustituyen la debida diligencia legal, normativa o financiera.
