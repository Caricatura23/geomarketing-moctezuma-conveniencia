# Zona Rentable

**Inteligencia territorial, rutas estratégicas y evaluación hiperlocal para decisiones comerciales e inmobiliarias en la CDMX**  
*Caso demostrativo integral: polígono Moctezuma (Venustiano Carranza) — Estadística de Situación Territorial (agnóstica al giro) + Estadística de Caso Comercial (tienda de conveniencia)*

> [!IMPORTANT]
> **Demo publicada en Firebase Hosting:** [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/)  
> **Qué ofrece:** Un motor local de análisis territorial en **3 pasos conectados por caso de estudio**: **Paso 1 · Uso de Suelo y Evolución del Caso (`2019–2029`)**, enfocado por defecto en el **Caso Moctezuma (radio `2 km`, `97` cuadrantes AGEB en Venustiano Carranza · Tienda de conveniencia)** —con la base completa de CDMX (`2,431` AGEB en `16` alcaldías) lista en segundo plano para futuros casos—, con interfaz visual limpia para cliente (`4` vistas claras sin jerga satelital) cuyo motor interno cruza **`1,179,923` predios SEDUVI** con **Sentinel-2 multitemporal (`CN` SCS/NRCS `2019–2026` a `~22 m/píxel`, máscara poligonal y filtro anti-sequía)** para **descartar de raíz zonas prohibidas** (como el AICM, parques o equipamiento federal: `5` cuadrantes bloqueados en Moctezuma `2 km` y `153` en toda CDMX), confirmar las **zonas comerciales permitidas (`62` de `97` cuadrantes en Moctezuma `2 km`)**, medir la **competencia real del giro (`123 → 140` unidades, `91.1%` permanencia a 3 años)** y proyectar el **impulso comercial `2026→2029`** (`R² = 0.452` + dinámica real de negocios `2023→2026`); **Paso 2 · Bloque 1 (exploración `2 km`)** con red vial multimodal dinámica por horario (`2,600` tramos activos en 9 cuadrantes, **Araña de flujos Spider** con `48` brazos, `10` cuencas `ZI`, `16` rutas diurnas `RE`, `12` rutas nocturnas iluminadas `RN` ponderadas por Carpetas FGJ y Senderos Seguros, y `20` cruces clave); y **Paso 3 · Bloque 2 (comparador hiperlocal `100 m`)** con evaluación en **7 pilares** (incluyendo **Uso de Suelo SEDUVI**, **Seguridad FGJ/Senderos** y **Grietas SGIRPC**) y **Vocación Multi-Giro (`20` giros)**, separando formalmente **Estadística de Situación Territorial** (agnóstica al giro) y **Estadística de Caso Comercial**.  
> **Alcance de este repositorio:** Vitrina metodológica, entregables interactivos y reportes completos con mapas verificados. No incluye código fuente interno, algoritmos propietarios ni datos de contacto de terceros.

---

## Dos bloques, dos preguntas de negocio (sin solapamiento)

| Enfoque | Bloque 1 · Exploración Territorial y Rutas (2 km) | Bloque 2 · Comparador Hiperlocal Multi-Sitio (100 m) |
|---|---|---|
| **Pregunta central** | *"¿Cómo funciona el territorio en sus 9 cuadrantes, qué cuencas y rutas conectoras estructuran el flujo y dónde conviene buscar?"* | *"Ya tengo 2 a 7 locales o esquinas en cartera: ¿cuál captura más demanda neta y qué giro encaja mejor ahí?"* |
| **Cliente ideal 1: Emprendedor / Marca** | Barrido de zona en malla de 500 m × 500 m, red vial multimodal de 2 km (`ZI-1..ZI-10` + `RE-1..RE-16` + `48` brazos Spider), clústeres territoriales `T1..T4` y auditoría de reseñas. | Ranking de esquinas concretas (o evaluación *"en vacío"* de tiendas/locales existentes) con cálculo de **autocanibalización** contra sucursales propias. |
| **Cliente ideal 2: Inmobiliaria / Propietario** | Argumentario visual (**eBook de Viabilidad** + **Informe Territorial Cartográfico**) para defender el valor estructural de un corredor o colonia. | Análisis de **Vocación Multi-Giro (20 giros + percentil CDMX)** para demostrar con regresión validada qué negocios faltan o están saturados alrededor de un inmueble. |
| **Escala y resolución** | Malla territorial de **60 celdas (500 m)** sobre radio de **2 km**, grafo vial multimodal (`2,600` tramos, Peatón/Bici/Auto y `oneway` OSM) y lecturas de entorno a 250 m, 500 m, 1 km y 2 km. | Raster hiperlocal de **100 m × 100 m**, **Modelo Gravitacional de Huff** (`β = 2.2`, `λ = 450 m`), cruce vial **OSM + Araña Spider + Gravedad INEGI (IDW por AGEB)** y caminata real al Metro. |

---

## Demo en vivo (Firebase Hosting)

Todos los tableros HTML comparten una **barra de navegación unificada en 4 pasos sin solapamiento** (`1. Resumen del Caso` → `2. Radar CDMX` → `3. Explorar Zona 2 km` → `4. Comparar 7 Locales`), **ficha de escala y transparencia** (*orientación basada en datos observados; no garantiza demanda ni ventas*), **buscador interactivo `🔎 Ir a coord. / URL Maps`** (`100 m`), **simbología cartográfica de lectura en 5 segundos** y el desglose estadístico **Situación Territorial vs. Caso Comercial**:

| Paso en barra superior | Tablero en vivo | Rol exclusivo (cero duplicación entre pantallas) |
|---|---|---|
| **1. Resumen del Caso** | [index.html](https://zona-rentable-demo.web.app/) | Resumen ejecutivo del caso comercial, fricción en reseñas de clientes, síntesis vial de `2 km` y puerta de entrada a las 3 escalas. |
| **2. Radar CDMX** | [expansion-cdmx.html](https://zona-rentable-demo.web.app/expansion-cdmx.html#moctezuma) | **Madurez, bajas y vacíos (`Google Maps × DENUE 2023–2026`)** por cuadrante AGEB, **brecha relativa vs. CDMX** (`2,222` AGEB legales) y **corredores alternos fuera de `2 km`** (*Plan B · Escenario `2029*`*). No redibuja las `60` celdas ni los `7` locales. |
| **3. Explorar Zona 2 km** | [dashboard-zonas-candidatas.html](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Selección operativa dentro del radio de `2 km` sobre **malla de `60` celdas (`500 m`)**, calles exactas, rutas `RE/ZI/RN` por horario y planeación de recorrido. |
| **4. Comparar 7 Locales** | [comparador/](https://zona-rentable-demo.web.app/comparador/) | Decisión final inmueble por inmueble (`100 m`): **ranking gravitacional de Huff en 7 pilares**, autocanibalización y **vocación para `20` giros**. |

### Bloque 1 · Exploración Territorial 2 km y Radar CDMX (Moctezuma)

| Recurso | Enlace en vivo | Qué incluye y demuestra |
|---|---|---|
| **Portal / Dashboard principal** | [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/) | Lectura ejecutiva, mapa interactivo con `2,600` tramos viales + **Araña Spider (`48` brazos)** + cuencas `ZI` + rutas `RE`, botones **📍 Ir a Google Maps** y **🔎 Ir a coord. / URL Maps** (para pegar coordenadas o enlaces de Maps y abrir análisis visual a `100 m`), simbología consolidada, sustento estadístico y acceso directo al Radar CDMX (`#moctezuma`). |
| **Radar CDMX: Madurez Maps × DENUE, Brecha y Plan B** | [expansion-cdmx.html](https://zona-rentable-demo.web.app/expansion-cdmx.html#moctezuma) | **Historia real `2023–2026` + contexto metropolitano (`2,431` AGEB CDMX, enfocado en Caso Moctezuma `2 km`):** integra en cada cuadrante AGEB el **padrón longitudinal INEGI DENUE (`2023→2026`)** con las **`134` fichas activas de Google Maps** (`113` únicas conciliadas en B2 y **`22` cotejos espaciales `≤ 50 m`**) en **3 vistas autoexplicativas en 5 segundos** (*1. `¿Qué pasó aquí?` Maps + DENUE `2023–2026`*, *2. `¿Caben más o está saturado?` Brecha relativa vs. CDMX `2026`* y *3. `Alternativas fuera de 2 km` · Plan B en Escenario `2029*`*), con **4 capas de puntos separadas** y filtro vivo por cadena. En los **`97` cuadrantes de Moctezuma** distingue al instante: **`35` maduros estables** (*negocios de `2023` que siguen activos en el mismo giro y cuadrante en `2026` sin bajas*), **`19` con negocios nuevos (`2024–26`) o solo visibles en Maps**, **`18` con bajas del padrón o rotación (`2023→2026`)**, **`20` vacíos sin este giro registrado** y **`5` no comercializables** (*AICM y equipamientos*). En el **radio exacto de `2.0 km`** documenta la evolución por cadena (**OXXO `35→51` [`+16`]**, **3B `2→3`**, **Neto `7→8`**, **7-Eleven `6→4`**, **Chedraui `3→7`**, **Minisúpers `84→100` [`78.6%` permanencia estricta en mismo SCIAN `4621`: `66` siguen, `+26` nuevos, `-18` bajas]**), identifica **`48` cuadrantes con espacio para más tiendas (`≥ +15%` brecha vs. CDMX)** frente a **`27` saturados**, y rankea las **alternativas Plan B fuera de `2 km`** (`R² = 0.452`, `R²_CV = 0.449` en `2,222` AGEB legales). |
| **Explorador territorial (60 celdas)** | [dashboard-zonas-candidatas.html](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Mapa Leaflet con 60 celdas de 500 m, capas activables de red vial 2 km (`2,600` tramos), `48` brazos Spider, `10` polos `ZI`, `16` rutas estratégicas `RE`, `20` cruces clave, botones **📍 Ir a Google Maps** y **🔎 Ir a coord. / URL Maps** (ubica la celda exacta), anclas OSM, glosario estadístico y enlace a `#moctezuma`. |
| **eBook Ejecutivo de Viabilidad (8 págs.)** | [pdf/ebook-viabilidad.pdf](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) | Documento comercial ilustrado con resumen territorial, Top vialidades por cuadrante, simbología y síntesis estadística Situación vs. Caso. |
| **Guía de Decisión (3 págs.)** | [pdf/guia-de-decision.pdf](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Ficha operativa del punto central (radio 1,000 m), guía rápida de simbología, tablas de cuencas `ZI` / rutas `RE` y validación estadística. |
| **Informe Territorial Completo con Mapas (30 págs.)** | [pdf/informe-territorial.pdf](https://zona-rentable-demo.web.app/pdf/informe-territorial.pdf) | **Reporte cartográfico integral:** mapa de entorno OSM a 2 km, mapa de red vial completa + **Araña Spider (`48` brazos)** + cuencas `ZI-1..ZI-10` + rutas `RE-1..RE-16` + **rutas nocturnas iluminadas `RN-1..RN-12`** con **brecha horaria**, tabla `SP-1..SP-10`, lámina doble `Getis-Ord Gi*` y clústeres `T1..T4`, lectura estadística en 3 preguntas, pirámide demográfica, Google Trends y mapas de 60 cuadros. |

### Bloque 2 · Comparador Hiperlocal Multi-Sitio + Vocación 20 Giros

| Recurso | Enlace en vivo | Qué incluye y demuestra |
|---|---|---|
| **Comparador Hiperlocal interactivo** | [comparador/](https://zona-rentable-demo.web.app/comparador/) | Evaluación integrada en **7 pilares** de **7 ubicaciones candidatas + 1 sucursal propia** (con **Normativa SEDUVI, Seguridad FGJ/Senderos, Grietas SGIRPC y Sol de tarde integrados al puntaje**), mapa Leaflet con `2,600` tramos, **Araña Spider (`48` brazos)**, **rutas `RE/ZI/RN`**, tarjetas limpias con alias claros y botones **📍 Ir a Google Maps** y **🔎 Ir a coord. / URL Maps**. |
| **eBook Bloque 2 · Vocación de Local (6 págs.)** | [comparador/pdf/ebook-bloque2.pdf](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf) | Narrativa comercial para locales específicos en español sencillo: por qué gana `#1 F1 (1,-3) Polo flujo` (`72.2/100`), uso comercial SEDUVI, seguridad nocturna, diagnóstico de 20 giros y sustento estadístico. |
| **Ficha Comparativa Ejecutiva (1 pág.)** | [comparador/pdf/comparador-hiperlocal.pdf](https://zona-rentable-demo.web.app/comparador/pdf/comparador-hiperlocal.pdf) | Resumen ejecutivo en una página con ranking completo, gráfica comparativa de pilares, Uso de Suelo SEDUVI, Seguridad FGJ, captura Huff, gravedad vial y autocanibalización. |
| **Guía de Decisión · Entorno ganador (3 págs.)** | [comparador/pdf/guia-de-decision.pdf](https://zona-rentable-demo.web.app/comparador/pdf/guia-de-decision.pdf) | Guía hiperlocal anclada en la ubicación ganadora `#1 F1 (1,-3) Polo flujo` con simbología, rutas `RE` y validación estadística. |
| **Informe Territorial Completo con Mapas (29 págs.)** | [comparador/pdf/informe-territorial.pdf](https://zona-rentable-demo.web.app/comparador/pdf/informe-territorial.pdf) | **Reporte cartográfico integral** alrededor del entorno evaluado, con todos los mapas territoriales, red vial de 2 km (`ZI`/`RE`/`RN` + **Araña Spider** con brecha horaria), lámina `Gi*` + clústeres `T1..T4` y anexo de cuadros de 500 m. |

---

## Sustento estadístico: Estadística de Situación Territorial vs. Estadística de Caso

Para distinguir matemáticamente entre **estructura urbana comprobada** y **azar espacial** —y poder diseñar estrategias territoriales y de rutas **antes de proponer cualquier tipo de negocio**—, el motor separa dos niveles formales:

| Nivel analítico | Naturaleza de los datos | Métodos estadísticos aplicados | Hallazgos verificados en Moctezuma (2 km / CDMX) |
|---|---|---|---|
| **1. Estadística de Situación Territorial** *(100 % agnóstica al giro comercial)* | **Población censal ($N$, error muestral 0 %):** Censo INEGI 2020 (`N = 177,162` hab en 2 km; `2,433` AGEB CDMX) y registro administrativo DENUE total (`N = 10,342` unidades en 2 km; `462,732` en CDMX).<br>**Macrodatos espaciotemporales y capas CDMX:** Matriz SEDATU–BID (`6` franjas horarias), STC Metro, grafo físico OSM multimodal (`2,600` tramos + `48` brazos Spider + `12` rutas nocturnas `RN`), `M_Gravedad` INEGI (`2,271` tramos), Carpetas FGJ 2024 (`714` eventos en 2 km) y Senderos Seguros (`28` senderos, `323` tótems). | • **Autocorrelación global $I$ de Moran** (999 permutaciones) para descartar azar espacial.<br>• **Puntos calientes locales Getis-Ord $G_i^*$** (95 %–99 % de confianza).<br>• **Clústeres multivariados $k$-means ($k = 4$)** validados por **ANOVA $F$ y $\eta^2$**.<br>• **Prueba no paramétrica Mann–Whitney $U$** e índice de reasignación horaria Día ↔ Noche ($L_1$).<br>• **Asociación estructural** ($\rho$ de Spearman y $r$ de Pearson).<br>• **Regresión multivariable OLS/Ridge con validación cruzada 5-Fold** sobre `N = 1,841` AGEB urbanas de CDMX (capacidad comercial total sin giro). | • **No es coincidencia:** concentración espacial real en densidad residente ($I = 0.364, z = +5.65, p < 0.001$), movilidad diaria ($I = 0.234, z = +3.81, p < 0.001$) y anclas urbanas ($I = 0.303, z = +4.82, p < 0.001$); `5` Hot Spots y `4` Cold Spots $G_i^*$.<br>• **4 vocaciones objetivas (`T1..T4`):** separación **ANOVA $F = 17.23, p < 0.0001$**, varianza explicada **$\eta^2 = 48.0\%$**.<br>• **Dinámica horaria y seguridad nocturna:** reasignación espacial Día ↔ Noche de **`40.2%`**; **Mann–Whitney $U$ ($z = +5.33, p < 0.0001$)** demuestra que ejes iluminados/Senderos Seguros (`1,850` tramos) concentran mediana nocturna de `613` vs. `434` en calles interiores (`750` tramos).<br>• **Disociación residencia–flujo y red multimodal:** $\rho = -0.24$ ($p = 0.063$) entre densidad habitacional y tránsito diario, y $\rho = -0.036$ ($p = 0.0869$) entre flujo peatonal OSM y `M_Gravedad` vehicular INEGI (`2,271` tramos).<br>• **Capacidad comercial total CDMX:** $R^2 = 0.563$, **$R^2_{\text{CV}} = 0.554$** ($F = 295.0, p < 0.0001$). |
| **2. Estadística de Caso Comercial** *(aterrizada en un giro o cartera de locales)* | **Subuniverso sectorial longitudinal:** INEGI DENUE `2023 → 2026` para `familia_id = 4621` (conveniencia).<br>**Muestra observacional finita ($n$):** Auditoría digital de campo en Google Maps (`n = 134` fichas; `113` conciliadas en Bloque 2) y `n = 109` reseñas públicas en `26` tiendas. | • **Regresión sectorial Ridge 5-Fold CV** específica del giro en `1,841` AGEB CDMX.<br>• **Interacción gravitacional de Huff** (`β = 2.2`, `λ = 450 m`) sobre malla de `100 m`.<br>• **Supervivencia longitudinal** `2023 → 2026` con suavizado **Empirical Bayes**.<br>• **Inferencia muestral:** **Intervalos de Confianza de Wilson al 95 %** sobre proporciones observadas. | • **Ajuste sectorial CDMX (conveniencia):** $R^2 = 0.545$, **$R^2_{\text{CV}} = 0.540$** ($F = 274.8, p < 0.0001$).<br>• **Supervivencia verificada 3 años:** `90.5%` en el radio de 2 km Bloque 1 (`85.4%` en el corte hiperlocal Bloque 2, con `95.9%` en el entorno del ganador `#1 F1`).<br>• **Inferencia sobre reseñas locales ($n = 109$):** fricción operativa observada en `40.4%` de reseñas, acotada con **IC 95 % de Wilson entre `31.6%` y `49.8%`** (*Atención en cajas* `47` menc., *Surtido* `40`, *Pagos/terminal* `24`). |

### Los 4 clústeres de vocación territorial (`T1..T4`) y estrategia sin proponer giro

| Clúster territorial | Cobertura (60 celdas) | Perfil medio observado | Estrategia territorial y de ruta (antes de elegir negocio) |
|---|---|---|---|
| **T1 · Polo de Alto Flujo y Tránsito Metropolitano** | `6` celdas (`10.0%`) | `10,304 hab/km²` · `67,042 viajes/día` · `420.3` unid. DENUE | Captura de paso rápido, máxima visibilidad frontal sobre ejes primarios y operación ágil en horas pico (`18:00–22:00`). |
| **T2 · Núcleo Residencial Denso Consolidado** | `21` celdas (`35.0%`) | `19,496 hab/km²` · `19,188 viajes/día` · `257.7` unid. DENUE | Proximidad vecinal, abasto recurrente de hogar, fidelización barrial y origen de rutas alimentadoras. |
| **T3 · Corredor Conector Mixto (Barrio ↔ Transporte)** | `25` celdas (`41.7%`) | `15,098 hab/km²` · `41,776 viajes/día` · `155.1` unid. DENUE | Intercepción sobre rutas estratégicas (`RE-1..RE-16`) y brazos Spider que canalizan residentes `T2` hacia estaciones Metro y polos `ZI`. |
| **T4 · Zona Interior de Estancia Calmada / Reserva** | `8` celdas (`13.3%`) | `3,611 hab/km²` · `21,297 viajes/día` · `54.4` unid. DENUE | Servicios de destino programado, estancia sin fricción vehicular o base logística/operativa con menor presión de renta. |

---

## Red vial multimodal (2 km), Araña de Flujos (Spider), Cuencas (`ZI`) y Rutas (`RE`)

El grafo físico integra **`2,600` tramos viales activos estratificados en los 9 cuadrantes** del radio de 2 km (`Centro`, `Norte`, `Nor-Oriente`, `Oriente`, `Sur-Oriente`, `Sur`, `Sur-Poniente`, `Poniente` y `Nor-Poniente`), con desglose modal **Peatón / Bici / Auto** del Censo INEGI 2020 y sentidos de circulación `oneway` de OSM, identificando:

- **`48` Brazos de Araña de Flujos (`SP-1..SP-48`):** Flujos origen–destino bidireccionales modelados por probabilidad gravitacional (Logit/Huff) desde estaciones de Metro/transporte hacia polos de empleo y anclas urbanas reales, cuantificando cuántos viajeros se canalizan por cada corredor y dirección.
- **`10` Polos y Cuencas de Influencia (`ZI-1..ZI-10`):** `ZI-1` *Archivo General de la Nación* (Nor-Poniente, radio `796 m`, `10,352` hab.), `ZI-2` *Centro de Salud T-III Beatriz Velasco de Alemán* (Nor-Poniente, `727 m`, `9,234` hab.), `ZI-3` *Metro Gómez Farías* (Sur-Oriente, `741 m`, `6,680` hab.), `ZI-4` *Metro Romero Rubio* (Nor-Oriente, `740 m`, `4,226` hab.), `ZI-5` *Metro Candelaria L4* (Poniente, `827 m`, `4,176` hab.), `ZI-6` *Metro Morelos* (Nor-Poniente, `824 m`, `3,974` hab.), `ZI-7` *Metro Moctezuma* (Poniente, `726 m`, `3,399` hab.), `ZI-8` *Metro San Lázaro* (Poniente, `852 m`, `3,246` hab.), `ZI-9` *Metro Ricardo Flores Magón* (Norte, `621 m`, `3,023` hab.) y `ZI-10` *Metro Hangares* (Oriente, `732 m`, `3,708` hab.).
- **`16` Rutas Estratégicas Conectoras (`RE-1..RE-16`) y `20` Cruces Clave:** Caminos continuos de mínima impedancia gravitacional que articulan los núcleos habitacionales con estaciones y equipamientos mayores en todo el polígono de 2 km.

---

## Resultados verificados del caso comercial (Tienda de conveniencia)

### 1. Ranking hiperlocal de Bloque 2 (7 candidatas + 1 sucursal propia)

Sobre **`113` fichas conciliadas** de Google Maps + DENUE (`453` competidores en el universo ampliado) con la red vial completa de 2 km:

| # | Ubicación evaluada | Score | Benchmark CDMX | Perm. 3a | Captura Huff | Empleos oficina (500 m) | Flujo OSM / Gravedad INEGI / Metro | Rivales (250 / 560 m) | AutoCanib. |
|---:|---|---:|---|---:|---|---:|---|---:|---:|
| **1** | **F1 (1,-3) Polo flujo** | **72.2** | Top 17% (`~5.57` vs `6`) · Viable | `95.9%` | `950` hab (`0.54%`) | `269` (`4,960` tot.) | `51.1%` peat. · Grav. `316` (*Estancia*) · `393 m` Metro · `100%` mixto · `6` Send. | `1 / 10` (mín `143 m`) | `0.2%` |
| **2** | **Aurrera Eje 1 Nte (en vacío)** | **70.8** | Top 22% (`~5.02` vs `2`) · Alta viabilidad | `91.6%` | `1,303` hab (`0.59%`) | `469` (`3,038` tot.) | `29.8%` peat. · Grav. `569` (*Estancia*) · `675 m` Metro · `98.6%` mixto | `1 / 9` (mín `137 m`) | `0.9%` |
| **3** | **Z2 (-2,3) 1 oferta** | **69.0** | Top 43% (`~3.59` vs `3`) · Viable | `82.9%` | `2,783` hab (`1.15%`) | `387` (`2,563` tot.) | `0.0%` peat. · Calle vecinal · `1,106 m` Metro · `99.5%` mixto · `norm. 100/100` | `0 / 3` (mín `332 m`) | `0.1%` |
| **4** | **Z1 (-1,2) Vacío** | **64.2** | Top 68% (`~2.22` vs `2`) · Demanda débil | `84.9%` | `2,343` hab (`0.97%`) | `18` (`1,519` tot.) | `55.0%` peat. · Grav. `289` · `663 m` Metro · `100%` mixto | `0 / 3` (mín `379 m`) | `0.3%` |
| **5** | **OXXO Iztaccíhuatl (en vacío)** | **60.4** | Top 29% (`~4.45` vs `9`) · Zona saturada | `90.2%` | `935` hab (`0.44%`) | `184` (`3,323` tot.) | `57.9%` peat. · Grav. `621` · `648 m` Metro · `98.3%` mixto · `9` Send. | `4 / 12` (mín `50 m`) | `2.9%` |
| **6** | **Neto Moctezuma (en vacío)** | **57.5** | Top 39% (`~3.86` vs `7`) · Zona saturada | `87.5%` | `802` hab (`0.39%`) | `290` (`5,652` tot.) | `53.0%` peat. · Grav. `2,755` · `662 m` Metro · `96.0%` mixto | `2 / 19` (mín `124 m`) | `0.2%` |
| **7** | **Celda 0,2 (#1 malla)** | **53.0** | Top 64% (`~2.44` vs `3`) · Demanda débil | `86.6%` | `1,198` hab (`0.52%`) | `37` (`3,059` tot.) | `10.8%` peat. · Grav. `446` (*Paso rápido*) · `558 m` Metro · `100%` mixto | `2 / 9` (mín `159 m`) | `0.2%` |

### 2. Top 6 vialidades con mayor potencial comercial por cuadrante (OSM + Araña Spider + Gravedad INEGI)

1. **Avenida Albañiles** (`95.6/100` · Sector Poniente/Nor-Poniente · `97.4%` peat. · *Paso rápido / tránsito* · Grav. `1,954.4` Flujo Estable, Dos sentidos · pico `18:00–22:00`)
2. **Calzada General Ignacio Zaragoza** (`94.5/100` · Sector Sur-Oriente/Sur-Poniente · `99.7%` peat. · *Paso rápido / tránsito* · Grav. `830.6` Flujo Libre, Dos sentidos · pico `18:00–22:00`)
3. **Avenida Oceanía** (`93.4/100` · Sector Nor-Oriente · `98.4%` peat. · *Paso rápido / tránsito* · Grav. `2,755.0` Flujo Estable, Dos sentidos · pico `18:00–22:00`)
4. **Avenida Congreso de la Unión** (`92.7/100` · Sector Poniente · `99.5%` peat. · *Paso rápido / tránsito* · Grav. `779.5` Flujo Libre, Un sentido · pico `10:00–14:00`)
5. **Avenida Río Consulado** (`91.5/100` · Sector Nor-Oriente · `98.9%` peat. · *Paso rápido / tránsito* · Grav. `725.6` Flujo Libre, Dos sentidos · pico `18:00–22:00`)
6. **Avenida del Taller** (`89.1/100` · Sector Sur-Poniente · `96.7%` peat. · *Paso rápido / tránsito* · Grav. `546.2` Flujo Libre, Un sentido · pico `18:00–22:00`)

### 3. Vocación multi-giro del punto ganador (`#1 F1 Polo flujo`)

- **Giros con oportunidad complementaria (faltantes / baja saturación):** *Academias de idiomas y capacitación* (`62/100`, `0/0.7`, Top `24%` CDMX, `51%` perm. 3a), *Consultorios médicos y dentales* (`35/100`, `17/15.9`, Top `31%` CDMX, `77%` perm. 3a), *Reparación de celulares y cómputo* (`34/100`, `2/2.7`, Top `37%` CDMX, `60%` perm. 3a), *Estacionamientos y pensiones* (`34/100`, `4/3.1`, Top `14%` CDMX, `76%` perm. 3a).
- **Giros saturados en el entorno inmediato:** *Venta de celulares y accesorios* (`9.2×`, `35` vs `~3.8`), *Guarderías y estancias infantiles* (`3.4×`, `2` vs `~0.6`), *Talleres mecánicos y servicio automotriz* (`2.5×`, `33` vs `~13.1`), *Comida preparada y cafeterías* (`2.2×`, `184` vs `~84.4`).

---

## Cobertura general del motor en CDMX

| Dimensión | Cobertura verificada |
|---|---|
| **Territorio y colonias** | Toda la CDMX (`3,318` colonias catalogadas) |
| **Catálogo comercial** | `279` familias comerciales curadas y clasificación SCIAN4 |
| **Universo DENUE longitudinal** | `462,732` registros georreferenciados (`2023 → 2026`) |
| **Base censal** | `2,433` AGEB totales (`1,841` AGEB urbanas en modelo de regresión validada) — Censo INEGI 2020 |
| **Equipamiento y red vial OSM** | `30,558` anclas urbanas + grafo vial completo de `2 km` en 9 cuadrantes (`esquina` vs `media cuadra`, cuencas `ZI` y rutas `RE`) |
| **Movilidad urbana** | `6` bandas horarias origen-destino (SEDATU–BID) + capa vial `M_Gravedad` INEGI interpolada por **IDW** |
| **Monitor satelital SEDUVI × Número de Curva (CN)** | Imágenes **Sentinel-2 L2A (`2019–2026`, escena `14QMG`, `~22 m/píxel` + máscara poligonal)** con **Número de Curva SCS/NRCS multitemporal (`CN 50–96`, `ρ = +0.5314` vs `neg/ha`, `p < 0.0001`)** + **`1,179,923` predios SEDUVI** (`2,278` AGEB legales comercializables, `153` excluidos por uso federal/aeropuerto/parque/conservación, `165` frentes de obra activa con filtro anti-sequía, `113` con potencial vertical `≥4` niveles y `420` macro-lotes verificados) + **`1,397,285` registros DENUE (`2023 → 2026`, infraestructura de servicios, 100% redes en cadenas + `proyección 2029` con `R² = 0.452`)** |

---

## Estructura de este repositorio

- [`PORTAFOLIO_COMPARATIVA_METODOS.md`](PORTAFOLIO_COMPARATIVA_METODOS.md) — Tabla comparativa detallada entre Bloque 1 y Bloque 2 con métricas exactas por candidata.
- `demo_local/` — Paquete portable del **Bloque 1 (Moctezuma 2 km)** y **Paso 1 · Uso de Suelo y Evolución del Caso**: [`DASHBOARD_ELEGIR.html`](demo_local/DASHBOARD_ELEGIR.html), [`dashboard_zonas_candidatas.html`](demo_local/02_RADAR_COMERCIAL/_analisis_territorial/dashboard_zonas_candidatas.html) (explorador de 60 celdas), [`expansion-cdmx.html`](demo_local/expansion-cdmx.html) (Uso de Suelo y Evolución Comercial por Caso de Estudio `2019–2029`, con motor CDMX completo), [`EBOOK_VIABILIDAD_moctezuma.pdf`](demo_local/EBOOK_VIABILIDAD_moctezuma.pdf), [`02_RADAR_COMERCIAL/GUIA_DE_DECISION.pdf`](demo_local/02_RADAR_COMERCIAL/GUIA_DE_DECISION.pdf) y [`02_RADAR_COMERCIAL/INFORME_TERRITORIAL_moctezuma.pdf`](demo_local/02_RADAR_COMERCIAL/INFORME_TERRITORIAL_moctezuma.pdf).
- `demo_comparador/` — Paquete portable del **Bloque 2 (Comparador Hiperlocal)**: [`COMPARADOR_HIPERLOCAL.html`](demo_comparador/COMPARADOR_HIPERLOCAL.html), [`EBOOK_BLOQUE2.pdf`](demo_comparador/EBOOK_BLOQUE2.pdf), [`COMPARADOR_HIPERLOCAL.pdf`](demo_comparador/COMPARADOR_HIPERLOCAL.pdf), [`GUIA_DE_DECISION.pdf`](demo_comparador/GUIA_DE_DECISION.pdf), [`INFORME_TERRITORIAL_19_4330_99_1042.pdf`](demo_comparador/INFORME_TERRITORIAL_19_4330_99_1042.pdf), [`00_comparador_locales_y_radios.kmz`](demo_comparador/00_comparador_locales_y_radios.kmz), [`comparacion_hiperlocal.xlsx`](demo_comparador/comparacion_hiperlocal.xlsx) y [`VOCACION_MULTIGIRO.json`](demo_comparador/VOCACION_MULTIGIRO.json).

> [!NOTE]
> Este estudio es una herramienta de análisis territorial y estadístico basada en datos censales públicos, macrodatos de movilidad y modelado espacial que disminuye la incertidumbre comercial y orienta decisiones de ubicación, rutas o comercialización inmobiliaria; apoya el criterio técnico de inversión o renta, sin sustituir la debida diligencia legal, normativa ni financiera de cada contrato o proyecto.
> 
