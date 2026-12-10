# Zona Rentable

Análisis territorial e hiperlocal para cualquier giro comercial en la CDMX  
**Caso demostrativo:** tienda de conveniencia en Moctezuma, Venustiano Carranza (corte `2026-12-09`)

> [!IMPORTANT]
> **Demos publicadas:** [Exploración Territorial 2 km](https://zona-rentable-demo.web.app/) · [Comparador Hiperlocal Multi-Sitio](https://zona-rentable-demo.web.app/comparador/)  
> **Qué ofrezco:** Un motor local de análisis territorial e hiperlocal para la CDMX capaz de diagnosticar zonas completas a `2 km` y comparar esquinas puntuales con modelo gravitacional de Huff y autocanibalización, demostrado en un caso real de tienda de conveniencia en Moctezuma.  
> **Estado:** **Bloque 1** (Exploración Territorial `2 km`, corte `2026-12-09`) y **Bloque 2** (Comparador Hiperlocal Multi-Sitio con raster `100 m` y Huff) validados y publicados.  
> **Alcance de este repositorio:** Vitrina metodológica y técnica. No publica el código fuente completo del motor, las bases crudas ni archivos con datos de contacto de terceros (`prospectos*`).

## Índice

- [Cómo leer este README](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#c%C3%B3mo-leer-este-readme)
- [Demo: qué puedes verificar](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#demo-qu%C3%A9-puedes-verificar)
- [Qué cubre el motor](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#qu%C3%A9-cubre-el-motor)
- [Caso demostrativo: Moctezuma](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#caso-demostrativo-moctezuma)
- [Comparador hiperlocal multi-sitio](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#comparador-hiperlocal-multi-sitio)
- [Cómo funciona](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#c%C3%B3mo-funciona)
- [Estado y alcance](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#estado-y-alcance)

---

## Cómo leer este README

- Si vienes a ver la demo en vivo (ambas etapas), empieza por [Demo: qué puedes verificar](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#demo-qu%C3%A9-puedes-verificar).
- Si vienes a evaluar la cobertura de fuentes y el caso base a `2 km`, revisa [Qué cubre el motor](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#qu%C3%A9-cubre-el-motor) y [Caso demostrativo: Moctezuma](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#caso-demostrativo-moctezuma).
- Si vienes a ver cómo cambia la decisión cuando ya tienes locales concretos sobre la mesa, ve al [Comparador hiperlocal multi-sitio](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#comparador-hiperlocal-multi-sitio).
- Si vienes a revisar cómo opera el flujo de extremo a extremo, consulta [Cómo funciona](https://github.com/Caricatura23/geomarketing-moctezuma-conveniencia#c%C3%B3mo-funciona).

---

## Demo: qué puedes verificar

La demo muestra el caso **Moctezuma (`2 km`, corte `2026-12-09`)** en dos etapas complementarias (primero diagnóstico de territorio completo y después selección puntual de esquina). La demo es pública en Firebase Hosting; tener el repositorio privado no oculta los enlaces compartidos.

### Bloque 1 · Exploración Territorial Amplia (`2 km`)
*Pregunta que responde: ¿dónde conviene buscar oportunidad dentro de Moctezuma?*

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Portal / dashboard principal | [Ver portal](https://zona-rentable-demo.web.app/) | Lectura ejecutiva, score por ficha B2B (`máx. 80.8`), compuesto AGEB (`máx. 68.7`), reseñas y criterios de decisión. |
| Dashboard de zonas candidatas | [Ver dashboard](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) | Malla de `60` celdas (`500 m × 500 m`), prioridad exploratoria por percentiles (`máx. 77.75` en `Celda 0,2`) y mapa OpenStreetMap. |
| eBook de viabilidad comercial | [Abrir eBook PDF](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) | Síntesis visual de 8 páginas con movilidad horaria, `109` reseñas locales y Google Trends MX. |
| Guía de decisión | [Abrir PDF](https://zona-rentable-demo.web.app/pdf/guia-de-decision.pdf) | Criterios de saturación relativa (`1.50× Alta`), distribución y límites del estudio. |

### Bloque 2 · Comparador Hiperlocal Multi-Sitio (`7` locales + `1` sucursal propia)
*Pregunta que responde: ya tengo esquinas específicas y una sucursal propia; ¿cuál captura más demanda neta sin canibalizarse?*

| Recurso | Enlace | Qué demuestra |
|---|---|---|
| Tablero Comparador Hiperlocal | [Abrir comparador](https://zona-rentable-demo.web.app/comparador/) | Mapa Leaflet interactivo, radios `250 / 560 m`, gráfica de 5 pilares y matriz comparativa. |
| Reporte Comparador Hiperlocal | [Abrir PDF](https://zona-rentable-demo.web.app/comparador/pdf/comparador-hiperlocal.pdf) | Ranking completo con Huff neto, oficinas `SCIAN 52/54/55/93`, anclas y autocanibalización. |
| Guía de decisión del ganador (`#1 Z2`) | [Abrir PDF](https://zona-rentable-demo.web.app/comparador/pdf/guia-de-decision.pdf) | Contraste de saturación del punto ganador (`1.10× Equilibrio`) frente al centro (`1.50× Alta`). |

**Ruta sugerida:** [Portal 2 km](https://zona-rentable-demo.web.app/) → [60 celdas](https://zona-rentable-demo.web.app/dashboard-zonas-candidatas.html) → [eBook 8 págs](https://zona-rentable-demo.web.app/pdf/ebook-viabilidad.pdf) → [Comparador Hiperlocal](https://zona-rentable-demo.web.app/comparador/).

---

## Qué cubre el motor

Zona Rentable no es un análisis único para Moctezuma: es un motor local que ejecuta el mismo flujo para otra colonia y otro giro comercial en la CDMX.

| Dimensión | Cobertura |
|---|---|
| Territorio | Toda la CDMX |
| Entrada de ubicación | Colonia, `lat/lng`, enlace de Google Maps o lista de candidatos (`Opción 11`) |
| Colonias disponibles | `3,318` colonias de CDMX |
| Entrada de giro | Texto libre: “spa”, “pizzería”, “consultorio”, “tienda de conveniencia”, etc. |
| Familias comerciales | `279` familias curadas y SCIAN4 |
| Radio de análisis | `0.25` a `2.0 km` alrededor del punto |
| Unidad de análisis | Radios concéntricos, celdas de `500 m`, AGEB y raster continuo de `100 m` (comparador) |
| Universo DENUE | `462,729` registros de la CDMX |
| Censo por AGEB | `2,433` AGEB de la CDMX |
| Anclas OpenStreetMap | `30,558` registros de la CDMX (ponderación diferenciada por perfil de giro) |
| Movilidad | `6` bandas horarias, celdas CDMX (corte Q1 2021 SEDATU-BID) |
| Tendencias y voz local | Google Trends México (`90` días) + extracción de reseñas escritas en Google Maps |
| Comparación multi-sitio | Modelo de Huff (`beta` calibrado por giro), oficinas `SCIAN 52/54/55/93` y autocanibalización |

> [!NOTE]
> **Nota de alcance:** Aunque el flujo acepta texto libre y resuelve entre `279` familias comerciales, no todos los giros cuentan con validación en campo equivalente; el caso validado a fondo en esta vitrina es **tienda de conveniencia en Moctezuma (`2 km`, corte `2026-12-09`)**.

---

## Caso demostrativo: Moctezuma

*Bloque 1 · Exploración territorial amplia (`2 km`)*

### Resultados principales

| Indicador | Resultado (`2 km`, corte `2026-12-09`) |
|---|---|
| Fichas únicas levantadas (Google Maps en `2 km`) | `134` |
| Reseñas locales escritas analizadas | `109` reseñas en `26` tiendas (`44` negativas = `40%`) |
| Principales quejas en reseñas vecinas | Atención en cajas (`47`), surtido (`40`), pagos/terminal (`24`), precios (`22`) |
| Google Trends México (`90` días, corte `2026-12-09`) | `OXXO` (`58`, creciente), `Bodega Aurrera` (`26`, creciente), `cerveza` (`26`, estable), `Tiendas 3B` (`3`, decreciente) |
| Celdas de la malla (`500 m × 500 m`) | `60` totales (`52` con población publicable) |
| Celdas con alta densidad y baja oferta del giro | `2` celdas (`~8,215` habitantes estimados en esas celdas) |
| Saturación relativa frente a CDMX | `1.50×` (**Alta** — `1,772` hab/est vs. `2,739` ref. CDMX) |
| Escalas de puntaje del estudio (no comparables entre sí) | `80.8` score ficha B2B (*Oxxo, Av. Emilio Carranza*) · `68.7` compuesto AGEB (`0901700010441`) · `77.75` prioridad exploratoria en cuadrícula (`Celda 0,2`) |
| Población estimada a `2 km` | `177,162` habitantes |
| Unidades DENUE a `2 km` | `10,342` |
| Anclas OSM a `2 km` | `724` |

### Lectura por radio (Centro Moctezuma · `19.42779, -99.10364`)

| Radio | Población estimada | Unidades DENUE | Anclas OSM (sin estacionamientos) |
|---|---:|---:|---:|
| `250 m` | `3,805` | `190` | `14` |
| `500 m` | `14,965` | `777` | `46` |
| `1,000 m` | `52,487` | `2,742` | `158` |
| `2,000 m` | `177,162` | `10,342` | `724` |

*Los radios son círculos de referencia, no áreas de influencia ni isócronas. La población se estima mediante prorrateo espacial desde AGEB y raster `100 m`; las anclas OSM y viajes SEDATU-BID son indicadores territoriales relativos, no mediciones directas de ventas o peatones únicos. Los distintos puntajes del Bloque 1 (`80.8` a nivel ficha comercial B2B, `68.7` compuesto AGEB y `77.75` en celda `500 m` por percentiles `40%` población / `35%` movilidad / `25%` menor oferta) miden unidades diferentes y no deben compararse como un mismo índice.*

---

## Comparador hiperlocal multi-sitio

*Bloque 2 · `7` esquinas candidatas + `1` sucursal propia*

Al evaluar **7 ubicaciones específicas** (4 esquinas vacías/candidatas + 3 tiendas existentes evaluadas *"en vacío"* excluyendo su propia fachada `< 35 m`) junto con **1 sucursal propia centro** (`19.42779, -99.10364`) y **492 competidores conciliados** (DENUE + `184` fichas de Google Maps), el ranking cambia frente a una malla simple de `500 m`: **`Celda 0,2` (#1 en malla simple)** baja al **puesto #5 (`53.8`)**, mientras **`Z2 (-2,3)`** sube al **#1 (`75.0`)**.

| # | Ubicación | Score | Huff neto (hab) | Canib. propia | Oficinas `500 m` | Rivales `250 / 560 m` | Rival mín. |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **`Z2 (-2,3) 1 oferta`** (`19.44360, -99.11080`) | **75.0** | **3,229** (`1.33%`) | `0.2%` | `387` (`2,563` tot.) | `0 / 3` | `332 m` |
| 2 | `Z1 (-1,2) Vacio` (`19.43909, -99.10603`) | **65.7** | 2,905 (`1.2%`) | `0.4%` | `18` (`1,519` tot.) | `0 / 3` | `379 m` |
| 3 | `F1 (1,-3) Polo flujo` (`19.41650, -99.09649`) | **65.1** | 959 (`0.54%`) | `0.2%` | `269` (`4,960` tot.) | `3 / 12` | `143 m` |
| 4 | `Aurrera Eje 1 Nte (en vacio)` (`19.43304, -99.10421`) | **63.2** | 1,649 (`0.75%`) | `1.2%` | `469` (`3,038` tot.) | `1 / 9` | `137 m` |
| 5 | `Celda 0,2 (#1 malla)` (`19.43909, -99.10127`) | **53.8** | 1,581 (`0.69%`) | `0.3%` | `37` (`3,059` tot.) | `2 / 9` | `159 m` |
| 6 | `OXXO Iztaccihuatl (en vacio)` (`19.42951, -99.10415`) | **50.0** | 1,182 (`0.56%`) | `3.6%` | `184` (`3,323` tot.) | `4 / 12` | `50 m` |
| 7 | `Neto Moctezuma (en vacio)` (`19.43688, -99.09599`) | **47.9** | 994 (`0.48%`) | `0.3%` | `290` (`5,652` tot.) | `2 / 19` | `124 m` |

La ficha completa de comparación metodológica está en [PORTAFOLIO_COMPARATIVA_METODOS.md](PORTAFOLIO_COMPARATIVA_METODOS.md).

---

## Cómo funciona

```text
Giro + ubicación + radio (o lista de sitios candidatos + red propia)
  ↓
Resolución de giro a familia comercial / SCIAN4 + perfil hiperlocal
  ↓
Levantamiento Google Maps (fichas + reseñas locales) + Google Trends México (90 días)
  ↓
Cruce con DENUE (estratos SCIAN), Censo 2020 (AGEB + raster 100 m), anclas OSM y movilidad SEDATU-BID
  ↓
Fase 1: Malla 500 m (densidad, flujo, huecos)  |  Fase 2: Huff neto + oficinas + autocanibalización
  ↓
Dashboards HTML (Leaflet/OSM) + eBook + PDFs + Excel + CSV + KMZ
  ↓
ENTREGAS_CLIENTE / PARA_ENTREGAR  →  Firebase Hosting (selección pública curada)
```

---

## Estado y alcance

- **Repositorio y demos:** sincronizados con corte `2026-12-09`; para ejecutar en local puedes usar [`demo_local/`](demo_local/) (Bloque 1) o [`demo_comparador/`](demo_comparador/) (Bloque 2, incluye `.xlsx` y `.kmz`).
- **Límites del alcance:** las distancias del modelo hiperlocal son lineales (Haversine); antes de firmar contrato de renta conviene validar en sitio cruces peatonales, frente comercial y renta por m².
