# Zona Rentable

Análisis territorial e hiperlocal para cualquier giro comercial en la CDMX  
**Caso demostrativo:** tienda de conveniencia en Moctezuma, Venustiano Carranza (corte `2026-12-09`)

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
| Portal / dashboard principal | [Ver portal](https://zona-rentable-demo.web.app/) | Lectura territorial por AGEB (`máx. 68.7`), fichas B2B (`máx. 80.8`), radios y mapa interactivo. |
| Explorador territorial (`60` celdas) | [Ver explorador](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Malla de `60` celdas (`500 m × 500 m`), prioridad exploratoria (`máx. 77.75` en `Celda 0,2`) y `2` zonas con baja oferta. |
| eBook de viabilidad comercial (`8 págs.`) | [Abrir eBook PDF](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) | Síntesis visual ejecutiva con movilidad horaria, `109` reseñas vecinas y Google Trends México. |
| Guía de decisión (`3 págs.`) | [Abrir Guía PDF](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Lectura de saturación (`1.50× Alta`), concentración por sector y pasos de validación en campo. |

### Bloque 2 · Comparador Hiperlocal y Vocación Multi-Giro (`7` locales + `1` sucursal propia)
*Para quien ya tiene esquinas específicas para rentar o un inmueble comercial y quiere saber qué local gana y qué giros faltan en esa calle.*

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Tablero Comparador Hiperlocal | [Abrir comparador](https://zona-rentable-demo.web.app/comparador/) | Mapa interactivo con radios `250 / 560 m`, radar comparativo y matriz completa lado a lado. |
| eBook Vocación y Potencial del Local (`6 págs.`) | [Abrir eBook Bloque 2 PDF](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf) | Dossier claro para inquilinos y corredores: filtro físico del local y diagnóstico de `20` giros cotidianos (qué sobra vs. qué falta). |
| Reporte Comparador Hiperlocal | [Abrir reporte PDF](https://zona-rentable-demo.web.app/comparador/pdf/comparador-hiperlocal.pdf) | Ranking completo con demanda Huff neta, oficinas `SCIAN 52/54/55/93`, anclas y autocanibalización. |
| Guía de decisión del punto ganador (`#1 Z2`) | [Abrir Guía PDF](https://zona-rentable-demo.web.app/comparador/pdf/guia-de-decision.pdf) | Contraste de saturación de la esquina ganadora (`1.10× Equilibrio`) frente al centro (`1.50× Alta`). |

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
| Universo DENUE | `462,729` unidades económicas registradas en la CDMX |
| Censo 2020 (INEGI) | `2,433` AGEB con población, conectividad digital, ocupación y vivienda |
| Anclas OpenStreetMap | `30,558` puntos generadores de flujo en la CDMX ponderados por perfil de giro |
| Movilidad urbana | `6` franjas horarias por celda (corte SEDATU-BID) |
| Demanda digital y voz local | Google Trends México (`90` días) + extracción y clasificación de reseñas escritas en Google Maps |
| Comparación multi-sitio y multi-giro | Modelo gravitacional de Huff, masa laboral de oficinas, autocanibalización y brecha en `20` giros cotidianos (con filtro de planta/tamaño) |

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
| Saturación relativa frente a CDMX | `1.50×` (**Alta** — `1,772` hab/est vs. `2,739` promedio CDMX) |
| Escalas de referencia del Bloque 1 | `80.8` score B2B (*Oxxo, Av. Emilio Carranza*) · `68.7` índice AGEB · `77.75` prioridad en cuadrícula (`Celda 0,2`) |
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

## Bloque 2: Comparador hiperlocal y vocación multi-giro

Al evaluar **7 ubicaciones específicas** (`4` esquinas candidatas y `3` tiendas existentes evaluadas *"en vacío"* excluyendo su propia fachada `< 35 m`) frente a **1 sucursal propia centro** (`19.42779, -99.10364`) y **492 competidores conciliados** (DENUE + `184` fichas Google Maps), la lectura fina sobre raster `100 m` reordena prioridades frente a la malla simple de `500 m`: **`Z2 (-2,3)`** encabeza con **`75.0/100`** mientras **`Celda 0,2` (#1 de la malla)** baja al **puesto #5 (`53.8`)**.

| # | Ubicación | Score | Huff neto (hab) | Canib. propia | Oficinas `500 m` | Rivales `250 / 560 m` | Rival mín. |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **`Z2 (-2,3) 1 oferta`** (`19.44360, -99.11080`) | **75.0** | **3,229** (`1.33%`) | `0.2%` | `387` (`2,563` tot.) | `0 / 3` | `332 m` |
| 2 | `Z1 (-1,2) Vacio` (`19.43909, -99.10603`) | **65.7** | 2,905 (`1.2%`) | `0.4%` | `18` (`1,519` tot.) | `0 / 3` | `379 m` |
| 3 | `F1 (1,-3) Polo flujo` (`19.41650, -99.09649`) | **65.1** | 959 (`0.54%`) | `0.2%` | `269` (`4,960` tot.) | `3 / 12` | `143 m` |
| 4 | `Aurrera Eje 1 Nte (en vacio)` (`19.43304, -99.10421`) | **63.2** | 1,649 (`0.75%`) | `1.2%` | `469` (`3,038` tot.) | `1 / 9` | `137 m` |
| 5 | `Celda 0,2 (#1 malla)` (`19.43909, -99.10127`) | **53.8** | 1,581 (`0.69%`) | `0.3%` | `37` (`3,059` tot.) | `2 / 9` | `159 m` |
| 6 | `OXXO Iztaccihuatl (en vacio)` (`19.42951, -99.10415`) | **50.0** | 1,182 (`0.56%`) | `3.6%` | `184` (`3,323` tot.) | `4 / 12` | `50 m` |
| 7 | `Neto Moctezuma (en vacio)` (`19.43688, -99.09599`) | **47.9** | 994 (`0.48%`) | `0.3%` | `290` (`5,652` tot.) | `2 / 19` | `124 m` |

Además, el **eBook del Bloque 2** evalúa en esa esquina ganadora **`20` giros cotidianos de barrio** contra lo habitual en la CDMX:
- **Mayor brecha detectada:** `Venta de celulares y accesorios` (**`83.4/100`**, solo `1` local en `500 m` frente a `~7.6` habituales).
- **Giro evaluado:** `Tiendas de conveniencia y minisúpers` (**`63.1/100`**, `3` locales en `500 m` frente a `~5.0` habituales = baja competencia local).
- **Giro más saturado:** `Gimnasios, fitness y pilates` (`2.3×` sobre el promedio CDMX; `8` locales frente a `~3.5` habituales).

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
Cruce con DENUE (estratos y oficinas), Censo 2020 (AGEB + raster 100 m), anclas OSM y movilidad SEDATU-BID
  ↓
Bloque 1: Malla 500 m (densidad, flujo y huecos)  |  Bloque 2: Huff neto + autocanibalización + vocación en 20 giros
  ↓
Dashboards HTML interactivos (Leaflet/OSM) + eBooks ejecutivos (PDF) + Guías + Excel + KMZ
  ↓
ENTREGAS_CLIENTE / PARA_ENTREGAR  →  Firebase Hosting (selección pública curada)
```

---

## Estado y alcance

- **Repositorio y demos en línea:** sincronizados tras la limpieza documental y la publicación del [eBook Bloque 2](https://zona-rentable-demo.web.app/comparador/pdf/ebook-bloque2.pdf); para inspección local sin conexión puedes usar [`demo_local/`](demo_local/) (Bloque 1) o [`demo_comparador/`](demo_comparador/) (Bloque 2, incluye `.xlsx` y `.kmz`).
- **Responsabilidad comercial:** herramienta de apoyo basada en datos reales de la zona para disminuir la incertidumbre antes de rentar o abrir; no sustituye el recorrido presencial del local (visibilidad, cruces peatonales y permiso comercial del predio) ni la decisión financiera final.
