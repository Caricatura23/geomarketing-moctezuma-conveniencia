# Zona Rentable

**Inteligencia territorial e hiperlocal para decisiones comerciales e inmobiliarias en la CDMX**  
*Caso demostrativo integral: tienda de conveniencia en Moctezuma, Venustiano Carranza*

> [!IMPORTANT]
> **Demo publicada en Firebase Hosting:** [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/)  
> **Qué ofrece:** Un motor local de análisis territorial, vial e hiperlocal para cualquier colonia y giro de la CDMX, estructurado en dos bloques complementarios para cubrir desde la exploración de toda una zona hasta la comparación esquina por esquina de locales reales.  
> **Alcance de este repositorio:** Vitrina metodológica, entregables interactivos y reporte de resultados verificados. No incluye código fuente completo, algoritmos propietarios ni datos de contacto de terceros.

---

## Dos bloques, dos preguntas de negocio (sin solapamiento)

| Enfoque | Bloque 1 · Exploración Territorial (2 km) | Bloque 2 · Comparador Hiperlocal (100 m) |
|---|---|---|
| **Pregunta central** | *"¿Dónde conviene buscar dentro de toda la colonia y qué corredores tienen mejor dinámica?"* | *"Ya tengo 2 a 7 locales o esquinas en cartera: ¿cuál captura más demanda neta y qué giro encaja mejor ahí?"* |
| **Cliente ideal 1: Emprendedor / Marca** | Barrido de zona en malla de 500 m × 500 m para detectar huecos de oportunidad, reseñas de clientes y vías principales. | Ranking de esquinas concretas (o evaluación *"en vacío"* de tiendas/locales existentes) con cálculo de **autocanibalización** contra sucursales propias. |
| **Cliente ideal 2: Inmobiliaria / Propietario** | Argumentario visual (**eBook de Viabilidad**) para defender el valor comercial de un corredor o colonia ante prospectos. | Análisis de **Vocación Multi-Giro (20 giros + percentil CDMX)** para identificar qué negocios faltan o están saturados alrededor de un local en renta. |
| **Escala y resolución** | Malla territorial de **60 celdas (500 m)** sobre radio de **2 km** y lecturas de entorno a 250 m, 500 m y 1,000 m. | Raster hiperlocal de **100 m × 100 m**, **Modelo Gravitacional de Huff** (`β = 2.2`, `λ = 450 m`), cruce vial **OSM + Gravedad INEGI (IDW por AGEB)** y caminata real al Metro. |

---

## Demo en vivo (Firebase Hosting)

Los entregables publicados están separados por bloque para que el cliente recorra el flujo de forma limpia y sin duplicidades:

### Bloque 1 · Exploración Territorial 2 km (Moctezuma)

| Recurso | Enlace en vivo | Qué demuestra |
|---|---|---|
| **Portal / Dashboard principal** | [zona-rentable-demo.web.app](https://zona-rentable-demo.web.app/) | Lectura ejecutiva, perfiles de comprador, vialidades destacadas OSM + Gravedad INEGI y criterios de decisión. |
| **Explorador territorial (60 celdas)** | [dashboard-zonas-candidatas.html](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Mapa interactivo con 60 celdas de 500 m, zonas candidatas, anclas OpenStreetMap y capas territoriales. |
| **eBook Ejecutivo de Viabilidad (8 págs.)** | [pdf/ebook-viabilidad.pdf](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) | Documento comercial ilustrado con resumen de zona, Top 4 vialidades con potencial comercial y posicionamiento Bloque 1 vs. Bloque 2. |
| **Guía de Decisión (3 págs.)** | [pdf/guia-de-decision.pdf](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Lectura operativa del punto central (radio 1,000 m), cruce Maps–INEGI, gravedad vial y ruta de cierre. |
| **Informe Territorial Completo (26 págs.)** | [pdf/informe-territorial.pdf](https://zona-rentable-demo.web.app/pdf/informe-territorial.pdf) | Reporte extenso con desglose demográfico, competencia, anclas y sensibilidad de entorno. |

### Bloque 2 · Comparador Hiperlocal Multi-Sitio + Vocación 20 Giros

| Recurso | Enlace en vivo | Qué demuestra |
|---|---|---|
| **Comparador Hiperlocal interactivo** | [comparador/](https://zona-rentable-demo.web.app/comparador/) | Evaluación lado a lado de **7 ubicaciones candidatas + 1 sucursal propia**, mapa Leaflet, matriz de 5 pilares y Top 6 vialidades potenciales. |
| **eBook Bloque 2 · Vocación de Local (6 págs.)** | [comparador/pdf/ebook-bloque2.pdf](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf) | Narrativa comercial para locales específicos: por qué gana `#1 F1 (1,-3) Polo flujo`, Top CDMX por giro y diagnóstico de 20 giros complementarios/saturados. |
| **Ficha Comparativa Ejecutiva (1 pág.)** | [comparador/pdf/comparador-hiperlocal.pdf](https://zona-rentable-demo.web.app/comparador/pdf/comparador-hiperlocal.pdf) | Resumen ejecutivo de una página con ranking completo, captura Huff, gravedad vial y autocanibalización. |
| **Guía de Decisión · Entorno ganador (3 págs.)** | [comparador/pdf/guia-de-decision.pdf](https://zona-rentable-demo.web.app/comparador/pdf/guia-de-decision.pdf) | Guía hiperlocal anclada en la ubicación ganadora `#1 F1 (1,-3) Polo flujo`. |
| **Informe Territorial del entorno ganador (25 págs.)** | [comparador/pdf/informe-territorial.pdf](https://zona-rentable-demo.web.app/comparador/pdf/informe-territorial.pdf) | Contexto territorial de apoyo alrededor del punto ganador. |

---

## Cobertura del motor en CDMX

| Dimensión | Cobertura verificada |
|---|---|
| **Territorio** | Toda la Ciudad de México (CDMX) |
| **Colonias catalogadas** | `3,318` colonias de CDMX |
| **Catálogo comercial** | `279` familias comerciales curadas y clasificación SCIAN4 |
| **Universo DENUE integrado** | `462,732` registros georreferenciados (corte longitudinal `2023 → 2026`) |
| **Base censal** | `2,433` AGEB de la CDMX (Censo INEGI 2020 + atributos de movilidad por hogar) |
| **Anclas OpenStreetMap (OSM)** | `30,558` registros en CDMX + red vial (`esquina` vs `media cuadra`, jerarquía y sentidos) |
| **Movilidad urbana** | `6` bandas horarias origen-destino (SEDATU–BID) + capa vial `M_Gravedad` INEGI interpolada por **IDW** |

---

## Resultados verificados del caso demostrativo (Moctezuma)

### 1. Hallazgos territoriales de Bloque 1 (Radio 2 km y punto de estudio 1 km)

- **Escala de mercado (2 km):** `177,162` habitantes (`3,805` a 250 m; `14,965` a 500 m; `52,487` a 1 km), `10,342` unidades económicas DENUE y `724` anclas OSM (`Estacionamiento 267 · Parque / área verde 181 · Restaurante 72 · Escuela 69`).
- **Saturación y dinámica comercial (INEGI DENUE 2023 → 2026):** Permanencia a 3 años de **`90.5%`** en la zona de 2 km (frente a `87.4%` en Venustiano Carranza y `89.8%` en CDMX). En el punto central de la Guía (`1,000 m`): saturación de `2.04×` (`Alta`, `1,346` vs `2,739` hab/est en CDMX), `93.3%` de permanencia, `12` aperturas recientes (`+30.0%`), cruce longitudinal **Maps–INEGI** de `39 de 134` confirmados y gravedad vial de `569 (Flujo Libre)` en *Calle Oriente 140 A* (~`819 m` caminando al Metro Moctezuma).
- **Horarios y fricción en servicio:** Pico horario de **`18:00 – 22:00`** (`27.9%` del movimiento diario; corredor top de `99,043` viajes/día). En auditoría de `109` reseñas locales sobre `26` tiendas, `44` fueron negativas (`40%`), concentradas en *Atención en cajas y trato* (`47` menc.), *Surtido y disponibilidad* (`40` menc.), *Pagos, recargas y terminal* (`24` menc.) y *Precios y cobros* (`22` menc.).
- **Top 4 vialidades con mayor potencial comercial (eBook Bloque 1):**
  1. **Avenida Ingeniero Eduardo Molina** (`86/100`, paso rápido / tránsito, grav. `1,954`)
  2. **Avenida Albañiles** (`85/100`, paso rápido / tránsito, grav. `1,091`)
  3. **Calzada General Ignacio Zaragoza** (`84/100`, paso rápido / tránsito, grav. `831`)
  4. **Avenida Oceanía** (`84/100`, paso rápido / tránsito, grav. `2,755`)

### 2. Ranking hiperlocal de Bloque 2 (7 candidatas + 1 sucursal propia)

Sobre **113 fichas conciliadas** de Google Maps + DENUE (`101` en DENUE, `12` solo en Maps, `4` reemplazos identificados) y análisis longitudinal 2023–2026 (`85.4%` permanencia en zona 2 km, `70/82` activos y `+28` aperturas 24–26):

| # | Ubicación evaluada | Score | Benchmark CDMX | Perm. 3a | Captura Huff | Empleos oficina (500 m) | Flujo / Gravedad INEGI | Rivales (250 / 560 m) | AutoCanib. |
|---:|---|---:|---|---:|---|---:|---|---:|---:|
| **1** | **F1 (1,-3) Polo flujo** | **74.8** | Top 17% (`~5.6` vs `6`) · Viable | `95.9%` | `950` hab (`0.54%`) | `269` (`4,960` tot.) | `40%` peat. / Grav. `316` (*Estancia / compra calmada*) · `393 m` a *Blvd. Puerto Aéreo* · `75,485` lleg./día | `1 / 10` (mín `143 m`) | `0.2%` |
| **2** | **Aurrera Eje 1 Nte (en vacío)** | **73.8** | Top 22% (`~5.0` vs `2`) · Alta viabilidad | `91.6%` | `1,303` hab (`0.59%`) | `469` (`3,038` tot.) | `54%` peat. / Grav. `569` (*Estancia / compra calmada*) · `16,963` lleg./día | `1 / 9` (mín `137 m`) | `0.9%` |
| **3** | **Z2 (-2,3) 1 oferta** | **66.8** | Top 43% (`~3.6` vs `3`) · Viable | `82.9%` | `2,783` hab (`1.15%`) | `387` (`2,563` tot.) | `0%` peat. · `1,106 m` Metro · `6,922` lleg./día | `0 / 3` (mín `332 m`) | `0.1%` |
| **4** | **Z1 (-1,2) Vacío** | **62.6** | Top 68% (`~2.2` vs `2`) · Demanda débil | `84.9%` | `2,343` hab (`0.97%`) | `18` (`1,519` tot.) | `32%` peat. / Grav. `289` (*Paso rápido / tránsito*) · `21,998` lleg./día | `0 / 3` (mín `379 m`) | `0.3%` |
| **5** | **Neto Moctezuma (en vacío)** | **56.5** | Top 39% (`~3.9` vs `7`) · Zona saturada | `87.5%` | `802` hab (`0.39%`) | `290` (`5,652` tot.) | `73%` peat. / Grav. `2,755` (*Paso rápido / tránsito*) · `18,625` lleg./día | `2 / 19` (mín `124 m`) | `0.2%` |
| **6** | **OXXO Iztaccíhuatl (en vacío)** | **56.5** | Top 29% (`~4.5` vs `9`) · Zona saturada | `90.2%` | `935` hab (`0.44%`) | `184` (`3,323` tot.) | `52%` peat. / Grav. `621` (*Estancia / compra calmada*) · `17,372` lleg./día | `4 / 12` (mín `50 m`) | `2.9%` |
| **7** | **Celda 0,2 (#1 malla)** | **51.7** | Top 64% (`~2.4` vs `3`) · Demanda débil | `86.6%` | `1,198` hab (`0.52%`) | `37` (`3,059` tot.) | `43%` peat. / Grav. `446` (*Paso rápido / tránsito*) · `43,897` lleg./día | `2 / 9` (mín `159 m`) | `0.2%` |

### 3. Top 6 vialidades potenciales (OSM + Gravedad INEGI, Bloque 2)

1. **Avenida Ingeniero Eduardo Molina** (`86.4` · `99.6%` peat. · *Paso rápido / tránsito* · Grav. `1,954.4` Flujo Estable, Dos sentidos · pico `18:00–22:00`)
2. **Francisco del Paso y Troncoso** (`86.3` · `99.4%` peat. · *Paso rápido / tránsito* · Grav. `2,500.0` Flujo Estable, Dos sentidos)
3. **Avenida Oceanía** (`85.3` · `98.8%` peat. · *Paso rápido / tránsito* · Grav. `2,755.0` Flujo Estable, Dos sentidos)
4. **Avenida Albañiles** (`85.0` · `99.4%` peat. · *Paso rápido / tránsito* · Grav. `1,090.6` Flujo Estable, Dos sentidos)
5. **Avenida Morelos** (`84.8` · `98.0%` peat. · *Paso rápido / tránsito* · Grav. `2,500.0` Flujo Estable, Un sentido)
6. **Calzada General Ignacio Zaragoza** (`84.3` · `99.3%` peat. · *Paso rápido / tránsito* · Grav. `830.6` Flujo Libre, Dos sentidos)

### 4. Vocación multi-giro del punto ganador (`#1 F1 Polo flujo`)

- **Giros con oportunidad complementaria (faltantes / baja saturación):** *Academias de idiomas y capacitación* (`62/100`, `0/0.7`, Top `24%` CDMX, `51%` perm. 3a), *Consultorios médicos y dentales* (`35/100`, `17/15.9`, Top `31%` CDMX, `77%` perm. 3a), *Reparación de celulares y cómputo* (`34/100`, `2/2.7`, Top `37%` CDMX, `60%` perm. 3a), *Estacionamientos y pensiones* (`34/100`, `4/3.1`, Top `14%` CDMX, `76%` perm. 3a).
- **Giros saturados en el entorno inmediato:** *Venta de celulares y accesorios* (`9.2×`, `35` vs `~3.8`), *Guarderías y estancias infantiles* (`3.4×`, `2` vs `~0.6`), *Talleres mecánicos y servicio automotriz* (`2.5×`, `33` vs `~13.1`), *Comida preparada y cafeterías* (`2.2×`, `184` vs `~84.4`).

---

## Metodología y sustento técnico-académico

| Componente del motor | Qué resuelve en el análisis | Sustento metodológico y fuentes |
|---|---|---|
| **Modelo Gravitacional de Huff** (`β = 2.2`, `λ = 450 m`) | Estima captura neta de demanda y autocanibalización entre tienda nueva y red propia sin asumir radios cerrados artificiales. | Huff, D. L. (1963/1964), *A Probabilistic Analysis of Shopping Center Trade Areas*; raster continuo `100 m × 100 m` calibrado por formato. |
| **Gravedad Vial INEGI + IDW AGEB + Red OSM** | Distingue calles de *paso rápido / tránsito* frente a calles de *estancia / compra calmada*, posición (*esquina* vs *media cuadra*) y accesibilidad al Metro. | Capa vial INEGI (`M_Gravedad`, `Magnitud`, `SENTIDO`), interpolación espacial **Inverse Distance Weighting (IDW)** desde centroides AGEB (Censo INEGI 2020: hogares sin auto, etc.) y topología vial OpenStreetMap. |
| **Aglomeración, Anclas y Movilidad Horaria** | Evalúa población flotante diurna (`SCIAN 52/54/55/93`), llegadas vs. salidas y compatibilidad de anclas por giro. | Teoría del Lugar Central (Christaller, 1933), diferenciación espacial y anclas (Hotelling, 1929; Reilly, 1931), DENUE + `30,558` anclas OSM + matrices SEDATU–BID (`6` franjas). |
| **Dinámica Longitudinal y Confianza Estadística** | Mide permanencia real de negocios en el tiempo, apertura reciente, reemplazos en sitio y estabilidad del muestreo. | Cruce espacial longitudinal **INEGI DENUE 2023 → 2026** + **Google Maps** (conciliación georreferenciada) e **Intervalo de Confianza de Wilson (1927)** para proporciones. |

---

## Estructura de este repositorio

- [`PORTAFOLIO_COMPARATIVA_METODOS.md`](PORTAFOLIO_COMPARATIVA_METODOS.md) — Tabla comparativa detallada entre Bloque 1 y Bloque 2 con métricas exactas por candidata.
- `demo_local/` — Paquete portable del **Bloque 1 (Moctezuma 2 km)**: [`DASHBOARD_ELEGIR.html`](demo_local/DASHBOARD_ELEGIR.html), [`EBOOK_VIABILIDAD_moctezuma.pdf`](demo_local/EBOOK_VIABILIDAD_moctezuma.pdf), explorador de 60 celdas y Guía de Decisión.
- `demo_comparador/` — Paquete portable del **Bloque 2 (Comparador Hiperlocal)**: [`COMPARADOR_HIPERLOCAL.html`](demo_comparador/COMPARADOR_HIPERLOCAL.html), [`EBOOK_BLOQUE2.pdf`](demo_comparador/EBOOK_BLOQUE2.pdf), [`COMPARADOR_HIPERLOCAL.pdf`](demo_comparador/COMPARADOR_HIPERLOCAL.pdf), [`GUIA_DE_DECISION.pdf`](demo_comparador/GUIA_DE_DECISION.pdf), [`00_comparador_locales_y_radios.kmz`](demo_comparador/00_comparador_locales_y_radios.kmz), [`comparacion_hiperlocal.xlsx`](demo_comparador/comparacion_hiperlocal.xlsx) y [`VOCACION_MULTIGIRO.json`](demo_comparador/VOCACION_MULTIGIRO.json).

> [!NOTE]
> Este estudio es una herramienta de análisis territorial basada en datos públicos y modelado espacial que disminuye la incertidumbre comercial y orienta la toma de decisiones de ubicación o comercialización inmobiliaria; apoya el criterio de inversión o renta, sin sustituir la debida diligencia técnica, legal ni financiera de cada contrato o proyecto.
