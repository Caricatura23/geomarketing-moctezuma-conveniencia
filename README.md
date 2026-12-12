# Zona Rentable

Análisis territorial e hiperlocal para cualquier giro comercial en la CDMX  
**Caso demostrativo:** tienda de conveniencia en Moctezuma, Venustiano Carranza (Bloque 1 corte `2026-12-09` · Bloque 2 con red vial OSM corte `2026-12-10`)

> [!IMPORTANT]
> **Demos publicadas:** [Exploración Territorial 2 km](https://zona-rentable-demo.web.app/) · [Comparador Hiperlocal Multi-Sitio](https://zona-rentable-demo.web.app/comparador/) · [eBook Bloque 1 (PDF)](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) · [eBook Bloque 2 (PDF)](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf)  
> **Qué ofrezco:** Un motor local de inteligencia territorial e hiperlocal para la CDMX capaz de diagnosticar zonas completas a `2 km`, comparar esquinas puntuales con modelo gravitacional de Huff y autocanibalización, y detectar qué negocios faltan vs. cuáles ya están saturados en una calle.  
> **Estado:** **Bloque 1** (Exploración Territorial `2 km`) y **Bloque 2** (Comparador Hiperlocal Multi-Sitio + Vocación Multi-Giro `20` giros) actualizados, sincronizados y publicados.  
> **Alcance de este repositorio:** Vitrina metodológica y portafolio comercial. No publica el código fuente completo del motor, bases crudas ni archivos con datos de contacto de terceros (`prospectos*`).

## Índice

- [Cómo leer este README](#cómo-leer-este-readme)
- [Demo: qué puedes verificar](#demo-qué-puedes-verificar)
- [Qué cubre el motor](#qué-cubre-el-motor)
- [Bloque 1: Caso Moctezuma (2 km)](#bloque-1-caso-moctezuma-2-km)
- [Bloque 2: Comparador hiperlocal y vocación multi-giro](#bloque-2-comparador-hiperlocal-y-vocación-multi-giro)
- [Cómo funciona](#cómo-funciona)
- [Estado y alcance](#estado-y-alcance)

---

## Cómo leer este README

- Si quieres ver la demo interactiva en vivo y los documentos ejecutivos listos para cliente, empieza por [Demo: qué puedes verificar](#demo-qué-puedes-verificar).
- Si buscas evaluar cómo se analiza una colonia completa a `2 km` (flujo, demografía, reseñas y tendencias), revisa [Bloque 1: Caso Moctezuma (2 km)](#bloque-1-caso-moctezuma-2-km).
- Si buscas comparar locales puntuales sobre la mesa o saber qué giros convienen más en una esquina específica, ve a [Bloque 2: Comparador hiperlocal y vocación multi-giro](#bloque-2-comparador-hiperlocal-y-vocación-multi-giro).

---

## Demo: qué puedes verificar

La demo presenta el caso **Moctezuma (`2 km`, corte `2026-12-09`)** en dos bloques complementarios: primero **exploración territorial de toda la zona** (Bloque 1) y después **evaluación puntual multi-sitio + vocación comercial por calle** (Bloque 2).

### Bloque 1 · Exploración Territorial Amplia (`2 km`)
*Para quien evalúa una colonia completa o busca dónde empezar a prospectar locales.*

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Portal / dashboard principal | [Ver portal](https://zona-rentable-demo.web.app/) | Lectura territorial por AGEB (`máx. 68.7`), calificación de negocios existentes (`máx. 80.8`), radios y mapa interactivo. |
| Explorador territorial (`60` celdas) | [Ver explorador](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Malla de `60` celdas (`500 m × 500 m`), prioridad exploratoria (`máx. 77.75` en `Celda 0,2`) y `2` zonas con baja oferta. |
| eBook de viabilidad comercial (`8 págs.`) | [Abrir eBook PDF](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) | Síntesis visual ejecutiva con movilidad horaria, permanencia 3 años INEGI (`90.5%`), lectura vial OSM, `109` reseñas vecinas y Google Trends México. |
| Guía de decisión (`3 págs.`) | [Abrir Guía PDF](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Lectura de saturación (`1.44× Equilibrio` en pin evaluado), ubicación en calle OSM, permanencia INEGI `2023–2026` y pasos de validación en campo. |
| Informe territorial integral (PDF) | [Abrir Informe PDF](https://zona-rentable-demo.web.app/pdf/informe-territorial.pdf) | Anexo técnico completo por anillos, estructura demográfica, sectores DENUE y tablas AGEB. |

### Bloque 2 · Comparador Hiperlocal y Vocación Multi-Giro (`7` locales + `1` sucursal propia)
*Para quien ya tiene esquinas específicas para rentar o un inmueble comercial y quiere saber qué local gana y qué giros faltan en esa calle.*

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Tablero Comparador Hiperlocal | [Abrir comparador](https://zona-rentable-demo.web.app/comparador/) | Mapa interactivo con red vial y corredores peatonales OSM, radios `250 / 560 m`, respaldo CDMX (`Top 22%`), permanencia 3 años (`91.6%` en #1), radar `6` pilares y matriz lado a lado. |
| eBook Vocación y Potencial del Local (`6 págs.`) | [Abrir eBook Bloque 2 PDF](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf) | Dossier claro para inquilinos y corredores: viabilidad CDMX (`74.6/100`, `Alta viabilidad`), permanencia histórica INEGI `2023→2026`, cruce OSM y ecosistema de `20` giros vecinos. |
| Reporte Comparador Hiperlocal | [Abrir reporte PDF](https://zona-rentable-demo.web.app/comparador/pdf/comparador-hiperlocal.pdf) | Ficha ejecutiva de `1` página con demanda Huff, oficinas `SCIAN 52/54/55/93`, dinámica INEGI CDMX → Alcaldía → Zona (`2023→2026`), join Google Maps sin duplicados y autocanibalización. |
| Guía de decisión del punto ganador (`#1 Aurrera Eje 1 Nte`) | [Abrir Guía PDF](https://zona-rentable-demo.web.app/comparador/pdf/guia-de-decision.pdf) | Lectura del radio `2 km` centrado en el ganador (`1.44× Equilibrio`, frente a `1.55× Alta` en el centro de Moctezuma), con lectura vial OSM y permanencia INEGI. |
| Informe territorial integral Bloque 2 (PDF) | [Abrir Informe PDF](https://zona-rentable-demo.web.app/comparador/pdf/informe-territorial.pdf) | Anexo técnico por anillos, pirámide poblacional y tablas censales de la zona ganadora. |

**Ruta sugerida:** [Portal 2 km](https://zona-rentable-demo.web.app/) → [eBook Viabilidad](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) → [Comparador Hiperlocal](https://zona-rentable-demo.web.app/comparador/) → [eBook Vocación Multi-Giro](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf).

---

## Qué cubre el motor

Zona Rentable es un motor local replicable para cualquier colonia y giro comercial dentro de la CDMX.

| Dimensión | Cobertura |
|---|---|
| Territorio | Todas las `16` alcaldías de la CDMX (`3,318` colonias) |
| Entrada de ubicación | Colonia, coordenadas (`lat/lng`), enlace de Google Maps o lista de locales candidatos |
| Entrada de giro | Texto libre: “tienda de conveniencia”, “spa”, “veterinaria”, “cafetería”, etc. |
| Familias comerciales | `279` familias curadas vinculadas a códigos SCIAN |
| Radio de análisis | `0.25` a `2.0 km` alrededor del punto |
| Unidades de análisis | Radios concéntricos, cuadrícula de `500 m`, polígonos AGEB y raster continuo de `100 m` (Bloque 2) |
| Universo DENUE histórico y actual | `3` cortes oficiales INEGI CDMX (`2023-11`: `475,331`, `2024-11`: `458,228` y `2026-11`: `463,740` registros) con trazabilidad longitudinal a `3` años y control de reclasificación `4621↔461110` |
| Cruce espacial DENUE ↔ Google Maps | Join bidireccional sin duplicados (`ID / CLEE / ≤35–90 m + similitud de nombre`) para distinguir negocios vigentes, aperturas recientes en Maps y cierres/reemplazos reales |
| Censo 2020 (INEGI) | `2,433` AGEB con población, conectividad digital, ocupación y vivienda |
| Anclas OpenStreetMap | `30,558` puntos generadores de flujo en la CDMX ponderados por perfil de giro |
| Movilidad urbana | `6` franjas horarias por celda (corte SEDATU-BID) |
| Demanda digital y voz local | Google Trends México (`90` días) + extracción y clasificación de reseñas escritas en Google Maps |
| Red vial y flujo peatonal OSM | Detección topológica de esquina vs. media cuadra, jerarquía vial, distancia caminando al Metro y modelado de corredores peatonales hacia anclas |
| Comparación multi-sitio y multi-giro | Modelo empírico multivariable CDMX (`1,841` AGEB), modelo gravitacional de Huff, masa laboral de oficinas, autocanibalización y ecosistema de `20` giros cotidianos (con sensibilidad a paso peatonal OSM) |

> [!NOTE]
> **Alcance demostrativo:** El motor resuelve `279` familias comerciales en CDMX; el caso auditado y validado extremo a extremo en esta vitrina corresponde a **tienda de conveniencia en Moctezuma (corte `2026-12-09`)**.

---

## Bloque 1: Caso Moctezuma (2 km)

### Resultados principales

| Indicador | Resultado (`2 km`, corte `2026-12-09`) |
|---|---|
| Fichas únicas levantadas (Google Maps en `2 km`) | `134` |
| Reseñas locales escritas analizadas | `109` reseñas en `26` tiendas (`44` negativas = `40%`) |
| Principales fricciones en reseñas vecinas | Atención en cajas (`47`), surtido (`40`), pagos/terminal (`24`), precios (`22`) |
| Google Trends México (`90` días) | `OXXO` (`58`, alza), `Bodega Aurrera` (`26`, alza), `cerveza` (`26`, estable), `Tiendas 3B` (`3`, baja) |
| Celdas de la malla (`500 m × 500 m`) | `60` totales (`52` con población publicable) |
| Zonas destacadas por baja oferta directa | `2` microzonas (`~8,215` habitantes estimados en conjunto) |
| Saturación relativa frente a CDMX | `1.55×` (**Alta** — `1,772` hab/est en centro Moctezuma vs. `2,739` promedio CDMX) · `1.44×` (**Equilibrio** en pin de Guía) |
| Permanencia histórica INEGI (`2023–2026`, `2 km`) | `90.5%` de permanencia a 3 años (`+19.0%` variación neta) vs. `87.4%` en Venustiano Carranza y `89.8%` en CDMX |
| Escalas de referencia del Bloque 1 | `80.8` score negocio líder (*Oxxo, Av. Emilio Carranza*) · `68.7` índice AGEB · `77.75` prioridad en cuadrícula (`Celda 0,2`) |
| Población estimada a `2 km` | `177,162` habitantes |
| Unidades DENUE a `2 km` | `10,342` |
| Anclas OSM a `2 km` (sin estacionamientos) | `724` |

### Lectura por radio (Centro Moctezuma · `19.42779, -99.10364`)

| Radio | Población estimada | Unidades DENUE | Anclas OSM |
|---|---:|---:|---:|
| `250 m` | `3,805` | `190` | `14` |
| `500 m` | `14,965` | `777` | `46` |
| `1,000 m` | `52,487` | `2,742` | `158` |
| `2,000 m` | `177,162` | `10,342` | `724` |

---

## Bloque 2: Comparador hiperlocal, dinámica longitudinal y vocación multi-giro

Al evaluar **7 ubicaciones específicas** (`4` esquinas candidatas y `3` tiendas existentes evaluadas *"en vacío"* excluyendo su propia fachada `< 35 m`) frente a **1 sucursal propia centro** (`19.42779, -99.10364`), **492 competidores conciliados** (DENUE + `184` fichas Google Maps), la **red peatonal real de OpenStreetMap (OSM)**, el **modelo empírico multivariable calibrado con `1,841` AGEB reales de la CDMX** (`R² = 0.545` en conveniencia `SCIAN 4621`) y la **permanencia histórica oficial INEGI DENUE a 3 años (`2023-11 → 2026-11`)**, **`Aurrera Eje 1 Nte (en vacio)`** lidera con **`74.6/100`** (`Alta viabilidad · +22.5 pts vs. #7`), ubicándose en el **Top 22% de CDMX** (`P78`, capacidad estimada `~5.0` tiendas en `500 m` frente a `2` vigentes y **`91.6%` de permanencia a 3 años** en su microzona), sobre avenida principal (*Av. Norte 17 × Ote. 140 A*, **`69%` corredor peatonal**, `469` empleos de oficina). **`F1 (1,-3)`** queda **#2 (`71.1`, `95.9%` perm. 3a)**, **`Z2 (-2,3)`** baja al **#3 (`66.6`, `82.9%` perm. 3a)** por ubicarse a media cuadra residencial (`0%` corredor, `1,106 m` al Metro) y **`Celda 0,2` (#1 de la malla)** cae al **#7 (`52.1`, `Demanda débil en CDMX`)**.

### Dinámica real de supervivencia y rotación (`INEGI DENUE 2023-11 → 2026-11` + Join Google Maps)

| Escala territorial (`SCIAN 4621` / equivalencia) | Unidades `2023` → `2026` | Permanencia `3` años (`activos / base 2023`) | Bajas del padrón | Cambio de giro | Aperturas recientes (`2024–2026`) |
|---|---:|---:|---:|---:|---:|
| **CDMX (`16` alcaldías)** | `3,496` → `3,380` (`-3.3%` neto) | **`89.8%`** (`3,140 / 3,496`) | `7.6%` (`266`) | `2.6%` (`90`) | `+800` |
| **Venustiano Carranza (`017`)** | `198` → `217` (`+9.6%` neto) | **`87.4%`** (`173 / 198`) | `8.1%` (`16`) | `4.5%` (`9`) | `+69` |
| **Área de estudio Moctezuma (`2 km` centro)** | `84` → `100` (`+19.0%` neto) | **`90.5%`** (`76 / 84`) | `6.0%` (`5`) | `3.6%` (`3`) | `+26` |
| **Entorno del comparador (`2 km` multipunto)** | `82` → `94` (`+14.6%` neto) | **`85.4%`** (`70 / 82`) | `11.0%` (`9`) | `3.7%` (`3`) | `+28` |

- **Join espacial sin duplicados (`DENUE ↔ Google Maps`, `174` fichas deduplicadas):** en centro Moctezuma (`2 km`) se concilian **`131/174` (`75.3%`)** en registro oficial DENUE (`99` mismo giro/abarrotes + `32` otro giro), **`15` (`8.6%`)** aparecen solo en Google Maps (aperturas recientes o sin alta DENUE), `50` existen solo en DENUE (`universo único: 115`) y se documentan **`3` reemplazos físicos en `≤ 35 m`** (como *7 Eleven Marruecos* → comida en `8.2 m`).

| # | Ubicación | Calle y posición OSM | Score híbrido (`vs. #7`) | Dictamen / Respaldo CDMX (`500 m`) | Perm. `3a` | Huff neto (hab) | Paso OSM / Metro | Canib. propia | Oficinas / Rivales `250/560` |
|---:|---|---|---:|---|---:|---:|---|---:|---:|
| 1 | **`Aurrera Eje 1 Nte (en vacio)`** (`19.43304, -99.10421`) | *Av. Norte 17 × Ote. 140 A* (Esquina av. principal) | **74.6** (`+22.5 pts`) | **Alta viabilidad** · `Top 22% CDMX` · `~5.0` vs `2` | **`91.6%`** | `1,649` (`0.75%`) | `69%` / `675 m` | `1.2%` | `469` · `1 / 9` (`137 m`) |
| 2 | `F1 (1,-3) Polo flujo` (`19.41650, -99.09649`) | *Av. Fco. Morazán × Calle 5* (Esquina av. principal) | **71.1** (`+19.0 pts`) | `Viable · Comp. media` · `Top 17% CDMX` · `~5.6` vs `6` | **`95.9%`** | `959` (`0.54%`) | `40%` / `393 m` | `0.2%` | `269` · `3 / 12` (`143 m`) |
| 3 | `Z2 (-2,3) 1 oferta` (`19.44360, -99.11080`) | *Calle Sericulturas* (Media cuadra residencial) | **66.6** (`+14.5 pts`) | `Viable · Comp. media` · `Top 43% CDMX` · `~3.6` vs `3` | **`82.9%`** | `3,229` (`1.33%`) | `0%` / `1,106 m` | `0.2%` | `387` · `0 / 3` (`332 m`) |
| 4 | `Z1 (-1,2) Vacio` (`19.43909, -99.10603`) | *Andador peatonal* (Esquina calle vecinal) | **60.6** (`+8.5 pts`) | `Demanda débil CDMX` · `Top 68% CDMX` · `~2.2` vs `2` | **`84.9%`** | `2,905` (`1.2%`) | `30%` / `663 m` | `0.4%` | `18` · `0 / 3` (`379 m`) |
| 5 | `OXXO Iztaccihuatl (en vacio)` (`19.42951, -99.10415`) | *Av. Iztaccíhuatl × M. Jacintez* (Esquina av. sec.) | **57.7** (`+5.6 pts`) | `Demanda alta · Saturada` · `Top 29% CDMX` · `~4.5` vs `9` | **`90.2%`** | `1,182` (`0.56%`) | `70%` / `648 m` | `3.6%` | `184` · `4 / 12` (`50 m`) |
| 6 | `Neto Moctezuma (en vacio)` (`19.43688, -99.09599`) | *Calle Nte. 33 × Ote. 158* (Esquina calle vecinal) | **53.7** (`+1.6 pts`) | `Demanda alta · Saturada` · `Top 39% CDMX` · `~3.9` vs `7` | **`87.5%`** | `994` (`0.48%`) | `73%` / `662 m` | `0.3%` | `290` · `2 / 19` (`124 m`) |
| 7 | `Celda 0,2 (#1 malla)` (`19.43909, -99.10127`) | *Calle Corea* (Media cuadra residencial) | **52.1** (base) | `Demanda débil CDMX` · `Top 64% CDMX` · `~2.4` vs `3` | **`86.6%`** | `1,581` (`0.69%`) | `40%` / `558 m` | `0.3%` | `37` · `2 / 9` (`159 m`) |

Además, el **eBook del Bloque 2** evalúa en esa esquina ganadora el **ecosistema de `20` giros cotidianos de barrio** combinando el modelo empírico CDMX (`1,841` AGEB) con la permanencia histórica de cada giro (`2023→2026`):
- **Giro evaluado en esa esquina:** `Tiendas de conveniencia y minisúpers` (**`P78 CDMX`**, `2` locales en `500 m` frente a `~4.7` sostenibles en CDMX = baja competencia local; sitio `#1` en el comparador con **`74.6/100`** y `91.6%` de permanencia a `3` años).
- **Servicios complementarios con mayor escasez alrededor (oportunidad para corredores en locales contiguos):** `Venta de celulares y accesorios` (**`77/100`**, `Top 16% CDMX`, `71%` perm. 3a, `1` local vs. `~4.3` sostenibles), `Comida preparada y cafeterías` (**`67/100`**, `Top 17% CDMX`, `74%` perm. 3a, `47` vs. `~100.4`), `Laboratorios y análisis clínicos` (**`67/100`**, `Top 25% CDMX`, `74%` perm. 3a, `0` vs. `~1.0`) y `Papelerías, copias y paquetería` (**`62/100`**, `Top 16% CDMX`, `71%` perm. 3a, `16` vs. `~24.7`).
- **Giros con mayor saturación en esa calle:** `Talleres mecánicos y servicio automotriz` (`2.7×` saturación, `46` locales vs. `~17.1` sostenibles) y `Lavanderías y tintorerías` (`1.6×`, `13` vs. `~8.1`).

La ficha comparativa metodológica completa está en [PORTAFOLIO_COMPARATIVA_METODOS.md](PORTAFOLIO_COMPARATIVA_METODOS.md).

---

## Cómo funciona

```text
Giro + ubicación + radio  (o lista de esquinas candidatas + sucursales propias + características del local)
  ↓
Resolución de giro a familia comercial SCIAN + perfil hiperlocal
  ↓
Levantamiento Google Maps (fichas + reseñas locales) + Google Trends México (90 días)
  ↓
Cruce con DENUE (estratos y oficinas), Censo 2020 (AGEB + raster 100 m), red vial y corredores OSM, y movilidad SEDATU-BID
  ↓
Bloque 1: Malla 500 m (densidad, flujo y huecos)  |  Bloque 2: Huff neto + OSM peatonales + autocanibalización + 20 giros
  ↓
Dashboards HTML interactivos (Leaflet/OSM) + eBooks ejecutivos (PDF) + Guías + Excel + KMZ
  ↓
ENTREGAS_CLIENTE / PARA_ENTREGAR  →  Firebase Hosting (selección pública curada)
```

---

## Estado y alcance

- **Repositorio y demos en línea:** sincronizados tras la limpieza documental y la publicación del [eBook Bloque 2](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf); para inspección local sin conexión puedes usar [`demo_local/`](demo_local/) (Bloque 1) o [`demo_comparador/`](demo_comparador/) (Bloque 2, incluye `.xlsx` y `.kmz`).
- **Responsabilidad comercial:** herramienta de apoyo basada en datos reales de la zona para disminuir la incertidumbre antes de rentar o abrir; no sustituye el recorrido presencial del local (visibilidad, cruces peatonales y permiso comercial del predio) ni la decisión financiera final.
