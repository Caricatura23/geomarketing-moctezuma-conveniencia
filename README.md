# Zona Rentable (V2)

**Inteligencia territorial, asignación gravitacional de flujos y evaluación hiperlocal para decisiones comerciales e inmobiliarias en la CDMX**  
*Caso demostrativo integral: polígono Moctezuma (Venustiano Carranza) — Tienda de Conveniencia (`SCIAN 4621`)*

> [!IMPORTANT]
> **Demo publicada en Firebase Hosting:** [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/)  
> **Qué ofrece:** Una suite ejecutiva de análisis territorial en **4 pasos conectados de extremo a extremo** (sin duplicación visual entre pantallas, diseñada para funcionar en cualquiera de las **16 alcaldías** y **279 familias SCIAN** de CDMX):
> 1. **Resumen del Caso** (`index.html`): lectura ejecutiva en 2 pantallas con los hallazgos clave del giro, enlace directo a las 3 escalas y biblioteca editorial consolidada en **2 PDFs Typst**.
> 2. **Radar CDMX · Madurez y Plan B** (`expansion-cdmx.html#moctezuma`): cruza **`1,179,923` predios SEDUVI**, padrón longitudinal **INEGI DENUE (`2023→2026`)**, **Google Maps conciliado sin duplicados (`≤ 50 m`)** y el **Modelo Empírico V2 (`R²_CV = 0.718`, `MAE = 1.50`, `VIF = 3.17`, `n = 1,841` AGEB)** para descartar zonas prohibidas (*AICM, parques, equipamiento federal*), separar retención por formato (*Cadenas `94.2%` vs. Independientes `31.8%`*) y medir espacio disponible por cuadrante.
> 3. **Explorar Zona 2 km · 60 Celdas y Calles** (`dashboard-zonas-candidatas.html`): malla de `500 × 500 m`, **Modelo Gravitacional Origen–Destino (`AGEB → Metro/Empleo` con sentidos `oneway`)** validado a ciegas ($\rho = +0.295$ vs. DENUE 2026; `2.72×` mejor detección de OXXO/7-Eleven), **esquinas estratégicas validadas con frente comercial real (`≥ 3` locales DENUE en 80 m, `0` vías rápidas)**, **clientes potenciales captables por horario (Huff)** y envío en 1 clic (`+ Comparar`) al Paso 4.
> 4. **Comparar Locales · Escala 100 m** (`comparador/`): **Mesa de Trabajo compacta** (checkboxes por local, siempre ordenada por Score, catálogo de las **25 mejores esquinas del Paso 3**, evaluación en vivo pegando cualquier URL de Google Maps de campo y marca persistente `👁 Visto`), motor **Huff unión + rodeo OSM + normalización fija CDMX** y verificación **⭐ En esquina (`100%` retención 3a)** vs. mitad de cuadra.  
> **Alcance de este repositorio:** Vitrina metodológica, tableros interactivos y biblioteca documental verificada. No incluye datos de contacto de terceros ni promesas de ventas.

---

## Dos escalas, dos decisiones de negocio (conectadas en vivo)

| Enfoque | Bloque 1 · Exploración Territorial y Calles (2 km) | Bloque 2 · Comparador Hiperlocal y Mesa de Trabajo (100 m) |
|---|---|---|
| **Pregunta central** | *"¿En qué cuadrantes y esquinas concretas conviene salir a buscar un local en renta y por qué calles pasa la gente en cada horario?"* | *"Ya tengo varios locales en renta o esquinas elegidas: ¿cuál tiene mayor afinidad territorial, mejor captura Huff y menor competencia?"* |
| **Cliente ideal 1: Emprendedor / Marca** | Barrido en **60 celdas (`500 m`)**, flujo **O-D gravitacional** con sentidos `oneway`, puntos estratégicos numerados (`1..4`) por cuadrante con frente comercial comprobado y envío directo `+ Comparar`. | **Mesa de Trabajo** con checkboxes para comparar sus locales de campo contra las esquinas del Paso 3 o los puntos de referencia, con detección de esquina y autocanibalización. |
| **Cliente ideal 2: Inmobiliaria / Propietario** | Argumentario visual (**eBook** + **Guía de Decisión** + **Informe Cartográfico 30 págs.**) para respaldar el potencial estructural de un corredor o colonia. | **Vocación Multi-Giro (`20` giros + percentil CDMX)** para demostrar con regresión validada (`R²_CV = 0.718`) qué negocios faltan o están saturados alrededor de un inmueble. |
| **Escala y resolución** | Malla de **60 celdas (`500 m`, `57` comercializables)**, grafo OSM (`2,600` tramos, `48` brazos Spider, `10` polos `ZI`, `16` rutas `RE`, `12` rutas nocturnas `RN`). | Malla hiperlocal de **`100 m`**, **Huff unión con rodeo real OSM** (`β = 2.2`, `λ = 450 m`), **normativa SEDUVI**, **seguridad FGJ/Senderos**, **grietas SGIRPC** y **evaluador en vivo** de coordenadas. |

---

## Suite interactiva en vivo (Firebase Hosting)

Los 4 tableros comparten **encabezado ejecutivo azul marino centrado**, navegación unificada en 4 pasos, buscador **`🔎 Ir a coord. / URL Maps`** y declaración visible de alcance (*orientación territorial basada en datos observados; no constituye garantía de demanda, rentabilidad o ventas*):

| Paso | Tablero en vivo | Rol exclusivo |
|---|---|---|
| **1. Resumen del Caso** | [index.html](https://zona-rentable-demo.web.app/) | Briefing ejecutivo en 2 pantallas: 4 KPIs del caso, acceso a las 3 escalas y biblioteca consolidada de 2 PDFs Typst. |
| **2. Radar CDMX** | [expansion-cdmx.html](https://zona-rentable-demo.web.app/expansion-cdmx.html#moctezuma) | Salud comercial `2023→2026` en 7 colores distintos, desglose por formato (*Cadenas vs. Independientes*), capacidad esperada **V2 (`R²_CV = 0.718`)**, deduplicación estricta `≤ 50 m` DENUE ↔ Maps y exclusión legal SEDUVI. |
| **3. Explorar Zona 2 km** | [dashboard-zonas-candidatas.html](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Panel lateral ejecutivo con anillo de Score, **puntos estratégicos `1..4` automáticos por cuadrante** (puntaje gravitacional `0–100` con decaimiento $e^{-d/350\text{ m}}$ a transporte/anclas), **flujo O-D en calles**, **clientes captables por horario (Huff)** y botón **`+ Comparar`** hacia el Paso 4. |
| **4. Comparar Locales** | [comparador/](https://zona-rentable-demo.web.app/comparador/) | **Mesa de Trabajo compacta** (pestañas *En mapa / Esquinas Paso 3 / Mis locales / Todos*, checkboxes, orden por Score, marca `👁 Visto`), **evaluador en vivo** de URLs de Google Maps y ranking oficial V2 en 7 pilares. |

### Biblioteca documental consolidada (2 PDFs · Maquetación tipográfica Typst)

| Volumen | Contenido exclusivo (sin redundancia) | Enlace en vivo |
|---|---|---|
| **1. Dossier Ejecutivo (8 págs.)** | **Enfoque 100% cliente-decisor (cero jerga matemática):** portada formal, índice ejecutivo, diagnóstico de equilibrio (*Holgura Selectiva*), supervivencia real `2023→2026`, Top 5 esquinas validadas, comparación de los 7 locales (`#1 Aurrera 70.7`), perfil vecinal + vocación de 20 giros, uso de suelo SEDUVI y los 4 filtros obligatorios antes de firmar renta. | [pdf/dossier-ejecutivo.pdf](https://zona-rentable-demo.web.app/pdf/dossier-ejecutivo.pdf) |
| **2. Informe Técnico Completo (12 págs.)** | **Expediente metodológico y cartográfico:** ecuaciones reales (*Ridge + Rezago Espacial* `R²_CV = 0.718`, *Modelo O–D `oneway`* `ρ = +0.295`, *Huff Unión + rodeo OSM* e invariancia IIA), matriz técnica completa y **Atlas GIS en 300 DPI nativos con mapa base real de OpenStreetMap** (malla 500 m, red vial O–D, zoom hiperlocal y 97 polígonos AGEB). | [pdf/informe-tecnico.pdf](https://zona-rentable-demo.web.app/pdf/informe-tecnico.pdf) |

---

## Arquitectura comercial modular (3 Servicios + Paquete Integral)

El motor interno opera de forma unificada, pero se entrega modularmente según la etapa del cliente:
1. **Servicio 1 · Inteligencia de Zona y Calles (2 km):** malla `500 m`, uso de suelo SEDUVI, flujo O–D, Top 5 esquinas validadas, KMZ y Excel territorial.
2. **Servicio 2 · Comparador de Locales en Renta (100 m):** evaluación esquina por esquina, autocanibalización, vocación 20 giros, *Mesa de Trabajo* en vivo, KMZ y Excel comparativo.
3. **Servicio 3 · Demanda Digital, SEO y Tendencias:** análisis separado en bloques semánticos (competidores/reseñas, productos estrella, ocasiones/nichos, intención de búsqueda local y productos en marketplaces).
4. **Paquete Integral (3 en 1 + Visibilidad Maps):** integra los 3 servicios y se complementa con auditoría GeoGrid de Google Maps (*Local Falcon*) para dominar tanto el paso físico como las búsquedas *"cerca de mí"*.

## Auditoría integral automatizada (`cerebro/auditar_todo.py` · `6/6` VERDE · `11/11` tests)
- **Etapa 1 (Código y Seguridad):** `Ruff` (Rust) + Grafo AST (`0` bugs críticos, `0` secretos, `0` rutas locales acopladas).
- **Etapa 2 (Estadística y Contratos):** *Spatial Block CV*, `999` permutaciones Monte Carlo de Moran $I$ (`0.043`), `VIF máx = 3.17`, sensibilidad Monte Carlo Bloque 2 (`1,000` sims `±25%` → **`100%` estabilidad del ganador**).
- **Etapa 3 (GIS y Resolución):** `2,600/2,600` tramos OSM válidos, `60/60` celdas y `10/10` figuras editoriales a `300 DPI` nativos.
- **Etapa 4 (Visual Web y PDF):** `4/4` tableros en paleta V2 (`0` enlaces rotos) y `2/2` PDFs Typst (`0` páginas huérfanas, `0` glifos rotos).

---

## Rigor estadístico y validaciones ciegas (V2)

| Componente analítico | Método y universo | Evidencia verificada en Moctezuma / CDMX |
|---|---|---|
| **Modelo Empírico Sectorial V2** *(Capacidad del giro `4621`)* | Regresión **Ridge con rezago espacial** y validación cruzada **5-Fold** sobre `1,841` AGEB urbanas de CDMX (`modelo_empirico_cdmx.py`). | **$R^2_{\text{CV}} = 0.718$** *(vs. `0.540` en V1)* · `MAE_CV = 1.50` · `VIF máx = 3.17` *(cero multicolinealidad)* · `Moran residuos = 0.055`. |
| **Asignación Gravitacional O–D sobre grafo OSM** | Modelo de Ortúzar & Willumsen: `89` orígenes AGEB (`212,869` hab., reparto modal real `vph_atm` INEGI 2020) → `562` destinos independientes (*Transporte + Escuelas/Salud/Oficinas*, **0% comercios en entradas**), peatonal bidireccional + vehicular respetando `oneway`. | **Validación ciega sobre `1,618` tramos urbanos:** Spearman **$\rho = +0.295$** ($p < 10^{-28}$) contra comercios reales DENUE 2026 en 50 m *(vs. `-0.105` en flujo simple V1)*; **`66.7%` de los `51` OXXO/7-Eleven reales** caen arriba de la mediana y **`37.3%` en el cuartil superior** (`2.72×` mejor que V1). |
| **Esquinas comerciales validadas** | Filtro físico-comercial estricto: `≥ 3` locales DENUE `46*/72*` en 80 m, `0` rampas `*_link`, `0` vías rápidas/AICM, exclusión de `Rojo × Rojo` primario y deduplicación `≤ 35 m`. | **`1,587` cruces falsos descartados**; `44` de `57` cuadrantes con puntos estratégicos reales; **`100%` retención a 3 años (`5/5`)** en `Rojo/Amarillo × Verde` vs. `75%` en `Rojo × Rojo`; **`100%` retención (`17/17`)** en esquinas vs. `92.1%` en mitad de cuadra (`OR = 3.47×`, $p = 0.012$). |
| **Evolución comercial `2023→2026` por formato** | Seguimiento longitudinal por ID DENUE (`4621`) en radio exacto de `2.0 km` + conciliación `≤ 50 m` con Google Maps (`134` fichas). | **Cadenas de conveniencia:** `52 → 81` (**`94.2%` retención**, OXXO `35/35 = 100%` + `16` nuevas) vs. **Tiendas independientes:** `22 → 15` (**`31.8%` retención**). |
| **Estadística de Situación Territorial** *(agnóstica al giro)* | Moran $I$, Getis-Ord $G_i^*$, clústeres $k$-means (`T1..T4`), Mann–Whitney $U$ Día↔Noche y backtest macro CDMX (`2,222` AGEB legales). | Concentración espacial real ($I = 0.364, p < 0.001$); `4` vocaciones `T1..T4` (ANOVA $F = 17.23, \eta^2 = 48.0\%$); reasignación Día↔Noche `40.2%`; Senderos iluminados concentran mayor flujo nocturno ($z = +5.33, p < 0.0001$); backtest macro `R² = 0.452` (`R²_CV = 0.449`). |

---

## Ranking V2 del Caso Comercial (Bloque 2 · 7 ubicaciones de referencia)

Evaluado con **Huff unión exacta + rodeo real OSM + normalización fija CDMX** (`0%` rank-reversal):

| # | Ubicación de referencia | Score V2 | Afinidad CDMX | Perm. 3a | Captura Huff | Oficinas (500 m) | Rivales (250 / 560 m) |
|---:|---|---:|---|---:|---:|---:|---:|
| **1** | **Aurrera Eje 1 Nte (en vacío)** | **70.7** | Top 15% · Alta afinidad territorial (`~6.5` vs `2`) | `91.6%` | `1,356` vec. (`0.29%`) | `469` | `1 / 6` |
| **2** | **F1 (1,-3) Polo flujo** | **68.4** | Top 17% · Afinidad media | `95.9%` | `1,255` vec. (`0.26%`) | `269` | `1 / 10` |
| **3** | **OXXO Iztaccíhuatl (en vacío)** | **64.9** | Top 29% · Zona competida | `90.2%` | `2,151` vec. (`0.46%`) | `184` | `3 / 11` |
| **4** | **Neto Moctezuma (en vacío)** | **62.4** | Top 39% · Zona competida | `87.5%` | `992` vec. (`0.21%`) | `290` | `2 / 15` |
| **5** | **Celda 0,2 (#1 malla)** | **61.2** | Top 64% · Afinidad media | `86.6%` | `1,453` vec. (`0.31%`) | `37` | `1 / 6` |
| **6** | **Z1 (-1,2) Vacío** | **60.4** | Top 68% · Vacío comercial | `84.9%` | `1,879` vec. (`0.39%`) | `18` | `0 / 3` |
| **7** | **Z2 (-2,3) 1 oferta** | **59.5** | Top 43% · Afinidad media | `82.9%` | `1,836` vec. (`0.38%`) | `387` | `0 / 3` |

---

## Cobertura del motor en CDMX y control de calidad

- **Territorio:** `16` alcaldías, `3,318` colonias, `2,433` AGEB censales (`1,841` urbanas en Ridge V2) y `1,179,923` predios SEDUVI.
- **Universo comercial:** `279` familias SCIAN y `462,732` registros DENUE longitudinales (`2023→2026`).
- **Verificación automatizada:** suite de **`11/11` pruebas unitarias** (`tests/test_contratos_y_formulas.py`) + auditoría integral de **4 etapas** (`cerebro/auditar_todo.py` · `6/6` VERDE) verificando `7/7` pares de paridad MD5 Firebase ↔ Repo, `0` errores JS, filtro legal estricto SEDUVI (`ajustar_punto_a_predio_seduvi`, descarta camellones/parques y zonas Habitacional puro `H`), invariancia IIA en Huff y `0` hardcoding de colonia.

---

> [!NOTE]
> **Alcance metodológico:** Orientación territorial basada en datos censales públicos, padrones oficiales y modelado espacial. El flujo vial y la base de clientes captables por horario son estimaciones teóricas comparativas (sin aforos físicos en campo); no constituyen garantía de demanda, tickets, rentabilidad ni ventas, y no sustituyen la debida diligencia legal, normativa ni financiera.
