# Airbnb en Buenos Aires: alojamiento, precios y patrones territoriales (sept. 2026)

<p>
  <a href="https://lucasbarrion.github.io/airbnb-buenos-aires-/mapa_3d.html"><img alt="Mapa interactivo" src="https://img.shields.io/badge/MAPA-interactivo-FF6070?style=flat-square"></a>
  <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf"><img alt="Informe PDF" src="https://img.shields.io/badge/INFORME-PDF-1f6feb?style=flat-square"></a>
  <a href="docs/metodologia.md"><img alt="Metodología" src="https://img.shields.io/badge/METODOLOG%C3%8DA-limpieza%20y%20decisiones-3fb950?style=flat-square"></a>
  <a href="https://insideairbnb.com/get-the-data/"><img alt="Datos" src="https://img.shields.io/badge/DATOS-Inside%20Airbnb-8b949e?style=flat-square"></a>
</p>

> Análisis exploratorio de la Ciudad de Buenos Aires (CABA) con datos abiertos de [Inside Airbnb](https://insideairbnb.com/get-the-data/), corte del 23/09/2026. No incluye el Gran Buenos Aires ni el resto del AMBA. No hay cliente ni caso inventado: quise mirar el mercado como es, quién publica, qué tipo de alojamiento hay, dónde está y cuánto cuesta, sin afirmar nada que los datos no permitan afirmar.

## Proyectos publicados

Tres miradas sobre la misma base de **22.825 anuncios** de **11.356 anfitriones**. Cada tarjeta lleva a su sección del informe.

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf"><img src="images/30_portada_alojamiento.png" alt="Análisis del alojamiento en Buenos Aires"></a>
      <br>
      <b>01 · Análisis del alojamiento Airbnb en Buenos Aires</b>
      <br><br>
      <img alt="Estado: publicado" src="https://img.shields.io/badge/Estado-publicado-3fb950?style=flat-square">
      <img alt="Datos: 2026" src="https://img.shields.io/badge/Datos-2026-8957e5?style=flat-square">
      <br><br>
      Quién publica, qué tipos hay, cuánto cuestan y cómo se reparte la oferta por barrio y por estadía mínima.
      <br><br>
      <img alt="Python" src="https://img.shields.io/badge/Python-30363d?style=flat-square">
      <img alt="pandas" src="https://img.shields.io/badge/pandas-30363d?style=flat-square">
      <img alt="Plotly" src="https://img.shields.io/badge/Plotly-30363d?style=flat-square">
      <br><br>
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf#page=7">Ver sección → (ver sección 3)</a>
    </td>
    <td width="33%" valign="top">
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf"><img src="images/31_portada_caro_barato.png" alt="Caro, barato y estable en Buenos Aires"></a>
      <br>
      <b>02 · Caro, barato y estable en Buenos Aires</b>
      <br><br>
      <img alt="Estado: publicado" src="https://img.shields.io/badge/Estado-publicado-3fb950?style=flat-square">
      <img alt="Datos: 2026" src="https://img.shields.io/badge/Datos-2026-8957e5?style=flat-square">
      <br><br>
      Cada departamento comparado con los de su mismo tamaño en toda la ciudad, para ver qué barrios se apartan del reparto 25 / 50 / 25.
      <br><br>
      <img alt="Percentiles" src="https://img.shields.io/badge/Percentiles-30363d?style=flat-square">
      <img alt="pandas" src="https://img.shields.io/badge/pandas-30363d?style=flat-square">
      <img alt="Plotly" src="https://img.shields.io/badge/Plotly-30363d?style=flat-square">
      <br><br>
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf#page=17">Ver sección → (ver sección 7)</a>
    </td>
    <td width="33%" valign="top">
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf"><img src="images/28_portada_mirada_geografica.png" alt="Mirada geográfica de Buenos Aires"></a>
      <br>
      <b>03 · Mirada geográfica de Buenos Aires</b>
      <br><br>
      <img alt="Estado: publicado" src="https://img.shields.io/badge/Estado-publicado-3fb950?style=flat-square">
      <img alt="Datos: 2026" src="https://img.shields.io/badge/Datos-2026-8957e5?style=flat-square">
      <br><br>
      Dónde se concentra la oferta y el precio, si los caros se juntan y cuánto explica el barrio. Incluye el mapa interactivo.
      <br><br>
      <img alt="Geoespacial" src="https://img.shields.io/badge/Geoespacial-30363d?style=flat-square">
      <img alt="Vecinos cercanos" src="https://img.shields.io/badge/Vecinos%20cercanos-30363d?style=flat-square">
      <img alt="deck.gl" src="https://img.shields.io/badge/deck.gl-30363d?style=flat-square">
      <br><br>
      <a href="docs/Informe_Airbnb_Buenos_Aires_A4.pdf#page=22">Ver sección → (ver sección 11)</a>
    </td>
  </tr>
</table>

<p align="center"><a href="https://lucasbarrion.github.io/airbnb-buenos-aires-/mapa_3d.html"><b>▶ Probá el mapa interactivo</b></a></p>

## Lo que encontré, en breve

- Casi tres de cada cuatro anfitriones tienen un solo anuncio, pero el 2,4% que tiene 10 o más maneja el 27% de la oferta.
- Más del 92% son departamentos enteros. Una habitación privada cuesta, en mediana, menos de la mitad.
- Palermo reúne el 35% de los departamentos enteros. **Puerto Madero** es el único barrio que se despega en precio: casi duplica la mediana de la ciudad.
- Los departamentos caros se juntan: un departamento caro tiene en promedio 38% de vecinos caros, contra 21% de uno que no lo es.
- El barrio explica solo el 7% de las diferencias de precio entre departamentos. El resto depende de tamaño, edificio y otros factores que estos datos no miden.

Todo son **asociaciones sobre una sola foto**, con precios publicados (no pagados) y ubicaciones corridas hasta 150 m por privacidad. En el informe, la sección "Lo que no se puede concluir" lo detalla.

## Mapa interactivo

[Abrir el mapa](https://lucasbarrion.github.io/airbnb-buenos-aires-/mapa_3d.html): se puede filtrar por tipo, dormitorios, barrio y precio, ver cada anuncio o zonas de unos 400 metros, y cambiar el fondo (calles, edificios 3D, satélite).

## Cómo está organizado

| Carpeta | Contenido |
|---|---|
| `notebooks/` | 01 exploración, 02 limpieza, 03 análisis |
| `docs/` | informe, metodología, diccionario de variables y mapa |
| `images/` | gráficos e imágenes del informe |

## Cómo reproducirlo

1. Descargá `listings.csv.gz` y `reviews.csv.gz` de Buenos Aires (snapshot del 23/09/2026) desde [Inside Airbnb](https://insideairbnb.com/get-the-data/) y guardalos en `data/raw/`. Los datos crudos no están en el repositorio.
2. Instalá las dependencias con `pip install -r requirements.txt`.
3. Ejecutá los notebooks en orden: `01`, `02` y `03`.

## Herramientas

Python (pandas, Plotly), Jupyter, deck.gl y MapLibre para el mapa.

## Fuente y licencia de los datos

Datos de [Inside Airbnb](https://insideairbnb.com), licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Inside Airbnb es un proyecto independiente y no está afiliado a Airbnb. Los mapas de fondo son © OpenStreetMap, © CARTO y OpenFreeMap.

---

**Lucas Barrionuevo** · estudiante de Administración de Empresas (UES21), Córdoba, Argentina · en búsqueda de una pasantía como analista de datos.
