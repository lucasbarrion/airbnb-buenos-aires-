# Airbnb en Buenos Aires: precio, calidad y reseñas

**Mapa interactivo:** https://lucasbarrion.github.io/airbnb-buenos-aires-/mapa_3d.html

**Análisis exploratorio de ~22.800 publicaciones activas de Airbnb en la Ciudad de Buenos Aires, con datos abiertos de Inside Airbnb (foto del 23/09/2026).**

`Python` · `pandas` · `Plotly` · `Jupyter` · `Airbnb` · `Análisis exploratorio`

---

## Qué es este proyecto

Este repositorio reúne un caso de estudio sobre la oferta de alojamientos de Airbnb en Buenos Aires, a partir de los datos abiertos publicados por Inside Airbnb. No parte de un cliente ni de hipótesis previas: describe el mercado tal como se ve en la plataforma y deja documentado cada criterio usado.

La intención es doble:

1. Entender cómo se distribuyen los precios según barrio, tamaño del departamento, estadía mínima, puntuación, tipo de anfitrión y servicios.
2. Comunicarlo con visualizaciones claras y con definiciones explícitas, para que cada resultado pueda leerse sin malas interpretaciones.

**Fuente principal:** [Inside Airbnb, Buenos Aires](https://insideairbnb.com/get-the-data/)

## Preguntas que responde el análisis

1. ¿Qué barrios son accesibles en precio y no pierden en calidad?
2. ¿La puntuación de los barrios acompaña al precio?
3. ¿Cuánto cambia el precio según la estadía mínima?
4. ¿Las publicaciones mejor puntuadas cobran más?
5. ¿Cuándo hay más actividad durante el año?
6. ¿Cuánto pesan los anfitriones con muchas propiedades, y cobran distinto?
7. ¿Cuánto más cobra una publicación por tener estacionamiento, pileta, balcón o aire acondicionado?

## Resumen de resultados

- Los precios cambian mucho entre barrios, pero la puntuación casi no: los barrios más baratos no están peor puntuados.
- La estadía mínima es el factor que más separa los precios: las publicaciones que piden estadías largas cobran bastante menos por noche.
- Los anfitriones con varias propiedades tienen mucho peso en las zonas turísticas y cobran más que el resto en el mismo barrio.
- Estacionamiento y pileta se asocian a precios más altos; el aire acondicionado, no.
- La actividad de reseñas se concentra en noviembre y diciembre, y es más baja en enero-febrero y mayo-junio.

Todos son asociaciones sobre precios publicados en una sola foto de datos; no muestran causas.

## Cómo leer los resultados

Para evitar interpretaciones erróneas, la unidad de análisis es cada **anuncio publicado** (listing), no una reserva ni una transacción efectivamente realizada.

- **Precio:** precio publicado por noche, en pesos argentinos. No debe interpretarse como ingreso real ni como tarifa final pagada.
- **Tipo de alojamiento:** departamento entero o habitación privada, según lo publicado en la plataforma.
- **Grupo comparable:** mismo barrio, tipo de alojamiento y cantidad de dormitorios (monoambiente, 1, 2, 3+). Se exigen al menos 30 publicaciones por grupo.
- **Precio de referencia:** la mediana, no el promedio, porque los precios extremos distorsionan el promedio.
- **Precio relativo:** precio de la publicación dividido por la mediana de su grupo comparable.
- **Barrio accesible:** su mediana está en el 25% más barato de los barrios.
- **Publicación accesible:** cobra 30% o más por debajo de la mediana de su grupo.
- **Buena puntuación:** 4,5 o más sobre 5, con al menos 5 reseñas.
- **Estadía mínima:** se agrupa en 1-2, 3-6, 7-29 y 30 o más noches.
- **Anfitrión grande:** 5 o más publicaciones.
- **Correlaciones:** se usa Spearman (sobre rankings), porque los precios no se distribuyen de forma simétrica.

## Limitación clave de estos datos

Este conjunto de datos es una foto de la oferta publicada en una fecha determinada. Por eso el análisis debe leerse como la **estructura del mercado visible en la plataforma**, no como demanda real, ocupación efectiva ni rentabilidad.

Además, las reseñas son una señal de actividad de huéspedes (se escriben después de la estadía), pero no garantizan volumen de reservas ni frecuencia exacta de uso.

## Decisiones metodológicas

**Base analítica:** se parte del archivo detallado de publicaciones (`listings.csv.gz`) y se aplican estos filtros en conjunto:

| Paso | Publicaciones |
|---|---|
| Datos originales | 29.753 |
| Con precio informado | 27.634 |
| Sin precios atípicos (menos de 10.000 o más de 5.000.000 por noche) | 27.540 |
| Solo departamentos enteros y habitaciones privadas | 27.264 |
| Con estadía mínima informada | 27.263 |
| Con al menos una reseña en los últimos 2 años | 22.825 |
| Final, con dormitorios informados | ~22.800 |

- Los precios atípicos se marcan y se excluyen del análisis, pero **no se borran** de los datos originales.
- Se excluyen habitaciones compartidas (165) y de hotel (130) por tener muy pocas publicaciones. El análisis se centra en departamentos enteros (~21.100); las habitaciones privadas son ~1.700.
- El filtro de reseña reciente deja afuera las publicaciones nuevas sin reseñas y las inactivas.
- Las comparaciones por barrio exigen al menos 30 publicaciones por grupo; los barrios con menos quedan afuera de esas comparaciones.
- Se reportan medianas y se prueban cortes alternativos (por ejemplo, distintas definiciones de "anfitrión grande") para comprobar que el resultado no depende de un umbral.
- Las reseñas se analizan solo para 2023-2025, años completos y posteriores a la pandemia.

## Análisis y resultados

### 1. Barrios: precio y calidad
Con departamentos enteros de 1 dormitorio y 28 barrios con muestra suficiente, el precio típico entre barrios es de ~93.200 por noche. Los 7 barrios del 25% más barato son Boedo (74.606), Parque Patricios (76.441), Flores (76.978), San Cristóbal (79.346), Constitución (83.830), Villa del Parque (84.085) y Balvanera (84.925), entre 9% y 20% bajo el barrio típico. En el otro extremo, Palermo (112.623) y Colegiales (113.132) están ~21% arriba, y Puerto Madero (188.439) duplica el precio típico. La puntuación casi no varía entre barrios (4,79 a 4,89). Boedo, Parque Patricios y Villa Devoto tienen pocas publicaciones con 5 reseñas o más, por lo que su calidad se lee con cuidado.

![Precio por barrio](images/01_precio_por_barrio.png)

### 2. Estadía mínima
Precio mediano por noche en departamentos de 1 dormitorio: 107.374 (1-2 noches), 97.077 (3-6, -10%), 76.441 (7-29, -29%) y 57.883 (30 o más, -46%). Dentro de un mismo barrio (11 barrios con muestra suficiente), las estadías de 7 noches o más cobran entre 21% y 39% menos, con 27% como valor típico. El 61% de las publicaciones exige 1 o 2 noches.

![Precio según estadía mínima](images/02_precio_por_estadia.png)

### 3. Puntuación y precio
Las publicaciones con 4,9 a 5 cobran ~14% más que las de menos de 4,5 (106.253 vs. 92.952), pero dentro de cada barrio la relación es débil (correlación mediana de 0,12). El 81% de las publicaciones tiene 4,7 o más, así que la escala discrimina poco.

### 4. Publicaciones accesibles
De 20.430 departamentos analizados, el 14,1% cobra 30% o más por debajo de la mediana de su grupo, y el 11,1% además tiene buena puntuación. Entre las accesibles con 5 reseñas o más, el 91,5% tiene 4,5 o más (en el total, cerca de 94%). El porcentaje por barrio refleja, sobre todo, cuánto varían los precios adentro de cada uno.

### 5. Estacionalidad
Medida con reseñas de 2023 a 2025, noviembre concentra el 12,4% de la actividad anual (49% sobre un mes típico), seguido por diciembre (10,4%), octubre (9,5%) y julio (9,2%). Los meses más flojos son febrero (5,9%), mayo (6,7%), enero y junio (6,8%). El patrón se repite en los tres años y en los 16 barrios analizados, y es más marcado en barrios residenciales (Núñez, Belgrano) que en los turísticos (Palermo, Puerto Madero).

![Estacionalidad](images/03_estacionalidad.png)

### 6. Anfitriones con muchas propiedades
El 41% de los departamentos enteros pertenece a anfitriones con 5 o más publicaciones (47% en Palermo, 46% en Puerto Madero, 44% en Monserrat y Recoleta, 19% en Caballito). Dentro del mismo barrio y tamaño, cobran en promedio ~20% más (entre 11% y 39%, en 18 barrios). El resultado se mantiene entre 17% y 20% con distintos cortes de "anfitrión grande" (2, 5, 10 y 20 propiedades).

![Anfitriones grandes por barrio](images/05_anfitriones.png)

### 7. Servicios
Frecuencia en departamentos enteros: aire acondicionado 70%, ascensor 68%, lavarropas 57%, balcón 53%, pileta 28%, estacionamiento 16%, gimnasio 15%. Comparado con publicaciones similares (mismo barrio y tamaño) sin el servicio: estacionamiento +22%, pileta +18%, balcón +13%, aire acondicionado sin diferencia. Los resultados se mantienen al comparar solo edificios con ascensor.

![Servicios y precio](images/04_servicios.png)

## Qué contiene el repo

### Notebooks
- **`01_exploracion.ipynb`:** revisión de los datos crudos. Tamaño de la base, columnas, valores faltantes, duplicados, distribución del precio, tipos de alojamiento, dormitorios, estadía mínima y años de las primeras reseñas.
- **`02_limpieza.ipynb`:** limpieza documentada paso a paso. Conversión del precio, marcado de atípicos, grupos de dormitorios y de estadía, filtros y tabla de "embudo" con el conteo antes y después de cada paso. Genera los archivos de `data/processed/`.
- **`03_analisis.ipynb`:** las siete preguntas, con tablas, gráficos y un texto de hallazgos después de cada sección. Guarda los gráficos en `images/`.

### Estructura de datos

```
airbnb-buenos-aires/
├── data/
│   ├── raw/          # archivos originales descargados (no se suben a GitHub)
│   └── processed/    # listings_limpio.csv, embudo_limpieza.csv
├── notebooks/
├── images/
└── README.md
```

- **`data/raw/`:** archivos originales sin transformar. El análisis usa `listings.csv.gz`, `reviews.csv.gz` y `neighbourhoods.csv`; `calendar.csv.gz` y `neighbourhoods.geojson` también se descargaron, pero no se usan en este análisis.
- **`data/processed/`:** salidas del notebook de limpieza: `listings_limpio.csv` (publicaciones filtradas, con variables derivadas) y `embudo_limpieza.csv` (conteo por paso).
- Los notebooks asumen rutas relativas a esta estructura de carpetas.

## Cómo ejecutarlo

**Requisitos:** Python 3 (probado con 3.13) y Jupyter Notebook o VS Code.

```
pip install pandas plotly jupyter kaleido
```

1. Descargar `listings.csv.gz`, `reviews.csv.gz` y `neighbourhoods.csv` desde [Inside Airbnb](https://insideairbnb.com/get-the-data/) (Buenos Aires, versiones detalladas) y guardarlos en `data/raw/`. Los datos no se incluyen en el repo por su tamaño.
2. Ejecutar los notebooks en orden: `01`, `02` y `03`.

Los resultados de este repo corresponden a la foto del 23/09/2026; con una foto más reciente, los números cambiarán.

## Otras limitaciones

- No hay serie de precios: una sola foto no permite ajustar por inflación ni ver cómo cambian los precios en el tiempo.
- Los descuentos por estadía o los acuerdos con el anfitrión no están en los datos.
- Las publicaciones dadas de baja no aparecen, y eso subestima el pasado: el crecimiento de reseñas entre años puede estar inflado.
- Todos los resultados son asociaciones, no causas. Los servicios, por ejemplo, suelen venir juntos y reflejan en parte que el edificio es más moderno.
- No se mide seguridad, ubicación exacta dentro del barrio, superficie ni estado del departamento.

## Próximos pasos posibles

- Análisis geoespacial: distancia al centro y precios de vecinos cercanos usando latitud y longitud.
- Verificar si los picos de reseñas en barrios puntuales coinciden con eventos (por ejemplo, recitales en estadios).
- Analizar el texto de las reseñas.

## Créditos

- **Datos:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), datos abiertos. La licencia de uso se consulta en el sitio.
- **Autoría del análisis:** Lucas Barrionuevo, estudiante de Administración de Empresas (UES21, Córdoba), con foco en análisis de datos. Los gráficos, el código y las conclusiones son elaboración propia a partir de datos abiertos.

[LinkedIn](#) · [Portfolio](#)
