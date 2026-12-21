# Metodología

## Fuente
[Inside Airbnb](https://insideairbnb.com/get-the-data/), Buenos Aires, foto del 23/09/2026: `listings.csv.gz` (29.753 anuncios, 90 columnas) y `reviews.csv.gz` (fechas de reseñas, para la estacionalidad). Una foto muestra los anuncios publicados ese día: no es una serie de tiempo.

## Base limpia (notebook 02)
Se conservan los anuncios que cumplen, en este orden:

| Paso | Quedan | Se descartan | Por qué |
|---|---|---|---|
| Datos crudos | 29.753 | | |
| Con precio informado | 27.634 | 2.119 | Sin precio no se puede comparar. Casi siempre son anuncios bloqueados o inactivos. |
| Precio entre 10.000 y 5.000.000 por noche | 27.540 | 94 | Fuera de ese rango son errores de carga (el máximo pasaba los 160 millones). Se marcan en `precio_atipico`, no se borran de los datos crudos. |
| Departamentos enteros y habitaciones privadas | 27.264 | 276 | Habitaciones de hotel y compartidas son menos del 1% y no alcanzan para comparar. |
| Con estadía mínima informada | 27.263 | 1 | Hace falta para agrupar por estadía. |
| Con reseña en los últimos 2 años (desde el 23/09/2024) | 22.825 | 4.438 | Se toma como señal de que el anuncio está activo. Deja afuera los anuncios nuevos sin reseñas. |

Resultado: `data/processed/listings_limpio.csv`, con 22.825 anuncios (21.142 departamentos enteros y 1.683 habitaciones privadas). El embudo está en `data/processed/embudo_limpieza.csv`.

## Grupos de comparación
- **Tamaño** (`dormitorios_grupo`): monoambiente, 1, 2 o 3+ dormitorios. Hay 8 anuncios sin dato de dormitorios.
- **Estadía mínima** (`estadia_grupo`): 1-2, 3-6, 7-29 o 30+ noches.
- **Muestra mínima:** 30 anuncios por grupo para comparar medianas. Los rankings por barrio del informe usan barrios con 100 anuncios o más.

## Medianas, no promedios
Todos los precios se resumen con la mediana, porque hay una cola de precios muy altos que infla el promedio (en departamentos: promedio 140.826 contra mediana 110.075). Los precios son los **publicados** por noche, en pesos. No se sabe cuánto se pagó realmente, ni hay datos de reservas.

## Qué es "caro"
Hay dos clasificaciones con nombres distintos:

- **`nivel_precio`** (Barato / Estable / Caro): solo departamentos enteros. Se compara cada precio con los percentiles 25 y 75 de su tamaño, en toda la ciudad. Barato: ≤ P25. Caro: ≥ P75. Estable: el resto. Da 25,07% / 49,90% / 25,03%. Es la base de la sección 7 del informe.
- **`caro_relativo`** (1/0): precio ≥ P75 de su tipo + tamaño, en toda la ciudad. Incluye las habitaciones privadas con sus propios cortes. Es la columna `caro` del mapa 3D: el 25,06% de los anuncios.

Para departamentos enteros, las dos coinciden. Los 8 anuncios sin dato de dormitorios no se clasifican (`caro_relativo` = 0). "Caro" quiere decir estar en el cuarto más caro de su grupo, no estar mal valuado.

## Ubicación aproximada
Inside Airbnb corre las coordenadas de cada anuncio hasta 150 metros por privacidad. Las conclusiones valen a nivel de barrio o de zona de varios cientos de metros, no de cuadra.

## Límites del análisis
- **Asociaciones, no causas.** Por ejemplo, el plus de precio de los servicios o de los anfitriones grandes puede deberse a otras cosas (edificio, ubicación exacta, superficie).
- **Una sola foto.** No hay evolución de precios ni ajuste por inflación.
- **Precios publicados.** No hay precios pagados ni ocupación real.
- **Oferta nueva.** Quedan afuera los anuncios sin reseñas en los últimos 2 años.
- **Estacionalidad.** Se mide con reseñas, que crecieron cerca de 30% por año, y solo de anuncios que siguen activos.
- **Grupos chicos.** Con pocos anuncios, medianas y porcentajes se mueven mucho. Por ejemplo, en las 45 habitaciones privadas monoambiente, un anuncio cambia el % de caros en más de 2 puntos.
