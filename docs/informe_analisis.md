# Airbnb en Buenos Aires: análisis del alojamiento, precios y patrones territoriales (sept. 2026)

![Buenos Aires](../images/00_banner_buenos_aires.png)

En este proyecto trabajé con datos abiertos de [Inside Airbnb](https://insideairbnb.com/) para entender cómo se arma la oferta de alquileres temporarios en la Ciudad de Buenos Aires, con el corte del 23 de septiembre de 2026.

No hay cliente ni caso inventado. Lo que quise fue mirar el mercado como es: qué tipo de alojamientos hay, quién los publica, dónde están y cuánto cuestan. Traté de no afirmar nada que los datos no permitan afirmar. El código está en los [notebooks](../notebooks/) y las decisiones de limpieza, en la [metodología](metodologia.md).

---

## Lo que encontré, en breve

- La base limpia tiene **22.825 anuncios** de **11.356 anfitriones**, con un precio mediano de **107.018 pesos por noche** (departamentos enteros y habitaciones privadas).
- Casi tres de cada cuatro anfitriones tienen **un solo anuncio**. Pero el 2,4% que tiene 10 o más maneja el **27% de la oferta**.
- Más del **92%** son departamentos enteros. Una habitación privada cuesta, en mediana, menos de la mitad.
- El **64%** de los anuncios pide solo 1 o 2 noches de estadía mínima. Y a más noches mínimas, menor el precio por noche.
- **Palermo** reúne el 35% de los departamentos enteros, y entre los tres primeros barrios llegan al 58%.
- **Puerto Madero** es el único barrio que se despega en precio: casi duplica a la mediana de los departamentos enteros de la ciudad. Los demás barrios caros están apenas entre 5% y 9% por encima.
- La puntuación casi no distingue unos barrios de otros (va de 4,79 a 4,89). Los barrios baratos no están peor puntuados.
- **Noviembre** es el mes de más actividad y **febrero** el de menos.

---

## Sobre los datos

Inside Airbnb publica, para cada ciudad, una foto de todos los anuncios activos en un momento dado. La de Buenos Aires trae **29.753 anuncios** y 90 columnas.

Para poder comparar precios armé una base más prolija. Me quedé con los anuncios que:

1. tienen precio publicado,
2. tienen un precio razonable (saqué 94 anuncios con menos de 10.000 o más de 5.000.000 de pesos por noche, casi siempre errores de carga),
3. son departamentos enteros o habitaciones privadas (las compartidas y las de hotel son muy pocas para comparar),
4. informan una estadía mínima,
5. recibieron al menos una reseña en los últimos dos años, para quedarme con la oferta que está activa.

Quedaron **22.825 anuncios**.

Hay cuatro cosas que conviene tener presentes al leer todo lo que sigue. Primero, uso la **mediana** y no el promedio: hay precios extremos (el máximo pasa los 160 millones de pesos por noche, un error evidente) que inflan el promedio, y la mediana es simplemente el valor del medio, la mitad cuesta menos y la otra mitad más. Segundo, los precios son **los publicados**, en pesos por noche. No sabemos cuánto se pagó realmente. Tercero, la ubicación es aproximada: Inside Airbnb corre las coordenadas de cada anuncio hasta 150 metros por privacidad. Por eso las conclusiones valen a nivel de barrio o de zona de varios cientos de metros, no de cuadra. Cuarto, en grupos con pocos anuncios los porcentajes se mueven mucho. Por ejemplo, entre las 45 habitaciones privadas monoambiente, un solo anuncio cambia el porcentaje de "caros" en más de 2 puntos. Los rankings por barrio del informe incluyen solo barrios con 100 anuncios o más; el asistente del mapa usa 30 o más.

El detalle está en la [metodología](metodologia.md) y en el [diccionario de variables](diccionario_variables.md).

---

## 1. Indicadores generales del mercado

![Indicadores clave](../images/20_indicadores_clave.png)

La base final reúne 22.825 anuncios publicados por 11.356 anfitriones, o sea unos 2,01 anuncios por anfitrión. Ya ahí se ve que el mercado no es solo gente con una propiedad suelta.

Los dos números que mejor resumen la base son:

- **Precio mediano: 107.018 pesos por noche** (todos los anuncios de la base)
- **Estadía mínima mediana: 2 noches**

Una estadía mínima de 2 noches habla de una oferta pensada para turismo urbano y escapadas, con mucha rotación.

---

## 2. Quién publica: la estructura de anfitriones

![Quién publica](../images/21_tarjeta_anfitriones.png)

![Anfitriones según cantidad de anuncios](../images/07_anfitriones_por_anuncios.png)

Una de las primeras cosas que miré fue cuántos anuncios tiene cada anfitrión (llamo así a quien publica la propiedad, sea el dueño o quien la administra). En total hay 11.356 anfitriones distintos.

La base del mercado son los que tienen un solo anuncio: 8.380, el 73,8%. Después vienen los que tienen 2 (1.503 anfitriones, 13,2%) y 3 (488, 4,3%). Los de 4 o más suman 985, el 8,7% del total.

| Anuncios por anfitrión | Anfitriones | % de anfitriones | Anuncios | % de anuncios |
|---|---|---|---|---|
| 1 | 8.380 | 73,8% | 8.380 | 36,7% |
| 2 | 1.503 | 13,2% | 3.006 | 13,2% |
| 3 | 488 | 4,3% | 1.464 | 6,4% |
| 4 a 9 | 709 | 6,2% | 3.837 | 16,8% |
| 10 o más | 276 | 2,4% | 6.138 | 26,9% |

Lo que más me llamó la atención aparece cuando se mira la oferta en vez de las personas. Los anfitriones con un solo anuncio son casi tres de cada cuatro, pero ofrecen apenas el 37% de los anuncios. En cambio, el 8,7% que tiene 4 o más maneja cerca del 44%. Conviven una base enorme de anfitriones chicos con un grupo reducido de operadores con muchas propiedades.

### Dónde pesan más los anfitriones con muchas propiedades

Si me quedo solo con los departamentos enteros, los anfitriones con 5 o más publicaciones concentran el 41% de la oferta (y los que tienen 2 o más, el 65%). Pesan más en las zonas centrales y turísticas: Palermo 47%, Puerto Madero 46%, Monserrat 44%, Recoleta 44% y Retiro 43%. En barrios más residenciales pesan menos, como Caballito (19%) o Villa Urquiza (23%).

![Peso de los anfitriones grandes por barrio](../images/05_anfitriones.png)

Me pregunté si cobran distinto. Comparando dentro del mismo barrio y con el mismo tamaño (1 dormitorio), los anfitriones con varias propiedades cobran un 20% más (mediana de los 18 barrios que se pueden comparar; según el barrio, la diferencia va del 11% al 39%). Y se mantiene entre 17% y 20% aunque cambie la línea de lo que llamo "anfitrión grande" (2, 5, 10 o 20 propiedades).

Ojo con cómo leer esto: es una asociación. No sé si cobran más porque son profesionales o porque sus departamentos son mejores, tienen más servicios o están mejor ubicados dentro del barrio. Con estos datos no se puede separar una explicación de la otra.

---

## 3. Tipos de alojamiento

![Precio mediano por tipo](../images/22_tarjeta_tipos.png)

![Mediana de precio por tipo de alojamiento](../images/08_precio_por_tipo.png)

El siguiente paso fue separar el mercado por tipo de alojamiento. Las medianas por noche muestran diferencias grandes:

- Departamento entero: 110.075 pesos
- Habitación de hotel: 87.794 pesos
- Habitación privada: 53.509 pesos
- Habitación compartida: 29.048 pesos

| Tipo | Anuncios | Mínimo | Q1 | Mediana | Q3 | Máximo | Promedio |
|---|---|---|---|---|---|---|---|
| Departamento entero | 21.142 | 23.250 | 86.378 | 110.075 | 149.824 | 4.742.942 | 140.826 |
| Habitación de hotel | 22 | 18.298 | 68.797 | 87.794 | 171.457 | 527.875 | 130.182 |
| Habitación privada | 1.683 | 12.112 | 38.221 | 53.509 | 77.970 | 1.528.815 | 73.340 |
| Habitación compartida | 97 | 14.933 | 24.492 | 29.048 | 39.000 | 105.489 | 33.167 |

![Distribución de precio por tipo de alojamiento](../images/14_distribucion_por_tipo.png)

El mercado lo dominan los departamentos enteros, con más del 92% de los anuncios. Su mediana es más del doble que la de una habitación privada y casi cuatro veces la de una compartida.

En todos los tipos el promedio queda por encima de la mediana (140.826 contra 110.075 en departamentos, por ejemplo). Eso indica que hay una cola de precios altos, y es otra razón para trabajar con medianas.

Los departamentos tienen además la cola más larga: el 1% más caro supera los 645.000 pesos por noche (el gráfico lo recorta para que se pueda leer). En términos relativos, donde más se dispersan los precios es en las habitaciones de hotel, donde la mitad central va de 68.797 a 171.457.

Ojo con la muestra: hay solo 22 habitaciones de hotel y 97 compartidas. Con tan pocos anuncios sus medianas son inestables, así que las tomo como orientativas y no las uso en el resto del análisis. Por eso esta tabla suma 22.944 anuncios y la base del análisis, 22.825: esa incluye solo departamentos enteros y habitaciones privadas.

---

## 4. Distribución de precios

![Distribución de precios por noche](../images/09_distribucion_precios.png)

Al mirar todos los precios juntos, el mercado se concentra en los tramos intermedios y después va cayendo de a poco a medida que sube el precio.

El tramo con más anuncios es el de 80.000 a 99.999 pesos por noche: 4.532 anuncios, casi el 20% del total. También hay mucho volumen entre 100.000 y 119.999 (3.924), entre 60.000 y 79.999 (3.226) y entre 120.000 y 139.999 (2.656). Entre los cuatro reúnen el 62,8% de la oferta, es decir que el grueso del mercado está entre los 60.000 y los 140.000 pesos por noche.

Para simplificar, agrupé los precios en cuatro tramos (los cortes los puse yo, es una decisión de presentación):

| Tramo | Precio por noche | Anuncios | % |
|---|---|---|---|
| Bajo | menos de 70.000 | 3.429 | 15,0% |
| Medio | 70.000 a 149.999 | 14.019 | 61,4% |
| Alto | 150.000 a 299.999 | 4.323 | 18,9% |
| Premium | 300.000 o más | 1.054 | 4,6% |

Después del pico la cantidad de anuncios baja de forma sostenida, pero sigue habiendo presencia incluso en precios altos: hay 562 anuncios (2,5%) de 400.000 pesos o más por noche, que se juntan en la última barra del gráfico. Es la cola larga que ya veíamos al comparar promedio y mediana.

Este gráfico muestra cuántos anuncios hay en cada rango de precio, o sea cómo está armada la oferta. No dice cuántas veces se reservó cada uno.

---

## 5. Precio por ubicación

![Precio por ubicación](../images/13b_mapa_precios_puntos.png)

Uno de los resultados más claros del proyecto está en este mapa. Cada punto es un anuncio, coloreado según su precio por noche: de verde (más barato) a rojo (más caro). Dejé afuera el 1% más caro y usé escala logarítmica para que los extremos no tapen al resto.

Las zonas más cálidas se concentran en el corredor que va de Palermo a Recoleta y Retiro, y siguen hacia Belgrano y Núñez en el norte. Puerto Madero se ve como una franja roja sobre el río. En cambio, hacia el sur y el sureste (San Telmo, Constitución, San Cristóbal, Balvanera) predominan los verdes y amarillos, y hacia el oeste la oferta es mucho más escasa.

También se ve que el precio no baja parejo del centro hacia afuera: en una misma zona conviven anuncios baratos y caros. La ubicación pesa, pero también el tamaño, el edificio y otras cosas que el mapa no muestra. Los números por barrio vienen en la sección siguiente.

Un aviso: el color del mapa refleja precio, no demanda. Y como en el centro hay muchísimos puntos juntos, a simple vista las diferencias parecen un poco más grandes de lo que son, por eso conviene leerlo junto con las medianas por barrio.

---

## 6. Barrios: dónde está la oferta y dónde están los precios más altos

![Barrios en números](../images/23_tarjeta_barrios.png)

Para ordenar el análisis por barrio armé dos rankings distintos: uno por volumen de oferta (cuántos anuncios tiene cada barrio) y otro por precio mediano. En los dos uso solo departamentos enteros.

### 6.1 Volumen de oferta

![Cantidad de departamentos enteros por barrio](../images/17_ranking_volumen.png)

La oferta está muy concentrada. Palermo lidera con 7.443 anuncios, el 35,2% del total, y deja bastante atrás a los demás:

| Barrio | Anuncios | % de la oferta |
|---|---|---|
| Palermo | 7.443 | 35,2% |
| Recoleta | 3.004 | 14,2% |
| San Nicolás | 1.755 | 8,3% |
| Retiro | 1.037 | 4,9% |
| Belgrano | 1.034 | 4,9% |
| Monserrat | 979 | 4,6% |

Los tres primeros barrios reúnen el 57,7% de los departamentos enteros, los cinco primeros el 67,5% y los diez primeros el 84,6%. El resto se reparte apenas el 15% que queda.

### 6.2 Precio mediano

![Precio mediano por barrio](../images/18_ranking_precio.png)

Al ordenar por precio mediano el panorama cambia. La mediana de los departamentos enteros de toda la ciudad es de 110.075 pesos por noche, y:

- Puerto Madero es el único que se despega con claridad: 204.861, un 86% por encima de la ciudad.
- Le siguen Palermo (120.152), Colegiales (118.484), Belgrano (117.655), Núñez (115.819) y Recoleta (115.680), todos entre 5% y 9% por encima.
- Los más accesibles son San Cristóbal (83.750), Constitución (89.818), Caballito (90.201), Balvanera (92.280) y Almagro (94.914), entre 14% y 24% por debajo.

### 6.3 Qué pasa al juntar los dos rankings

Los barrios con más oferta no son necesariamente los más caros. Palermo combina el mayor volumen con un precio algo por encima de la ciudad, y Recoleta va en el mismo sentido (+5%). Pero San Nicolás y Monserrat, que también están entre los de más oferta, quedan un 10% por debajo. Y Puerto Madero, el más caro por lejos, tiene solo 280 anuncios, el 1,3% del total.

Para no sacar conclusiones apuradas: el ranking de precios incluye solo barrios con 100 anuncios o más, así que La Boca (78), Villa del Parque (76) o Villa Devoto (60) quedan afuera por muestra chica. Barrios con pocos anuncios, como Barracas (140) o San Cristóbal (109), tienen medianas más inestables. Palermo es muy grande y junta varias zonas, y su mediana esconde diferencias internas. Y la comparación mezcla tamaños de departamento, que es justo lo que corrijo a continuación.

### Precio y calidad por barrio (1 dormitorio)

![Precio mediano por barrio, departamentos de 1 dormitorio](../images/01_precio_por_barrio.png)

Para comparar barrios sin mezclar tamaños repetí el análisis con un solo grupo: departamentos enteros de 1 dormitorio, que es el más grande y el que tiene más barrios con muestra suficiente (28). Tomé como referencia al "barrio típico", con una mediana de alrededor de 93.000 pesos por noche.

- **Más baratos.** Siete barrios quedan dentro del 25% más barato: Boedo, Parque Patricios, Flores, San Cristóbal, Constitución, Villa del Parque y Balvanera. Están entre un 9% y un 20% por debajo del barrio típico. Boedo, el más barato, tiene una mediana de 74.606 pesos.
- **Más caros.** Palermo (112.623) y Colegiales (113.132) están por encima del resto. Puerto Madero, con 188.439, duplica el precio del barrio típico.
- **Calidad.** La puntuación casi no cambia entre barrios: va de 4,79 a 4,89 sobre 5. Los barrios más baratos no son los peor puntuados.
- **Precio y calidad.** A nivel de barrio la relación es débil (correlaciones de entre 0,2 y 0,4 en valor absoluto).

Boedo, Parque Patricios y Villa Devoto tienen menos de 30 publicaciones con 5 reseñas o más. Además, el corte del 25% lo definí yo y es arbitrario, así que los barrios que quedan cerca del límite hay que leerlos como "cerca del límite" y no como una clasificación firme.

---

## 7. Caros, baratos y estables

Para afinar el análisis por barrio armé una clasificación relativa del precio de los **departamentos enteros**, dentro de cada tamaño (monoambiente, 1, 2 y 3 o más dormitorios). Los percentiles 25 y 75 se calculan para cada tamaño sobre los 21.136 departamentos enteros de toda la ciudad. Quedan afuera las habitaciones privadas y los 8 anuncios sin dato de dormitorios (6 son departamentos):

- **Barato:** precio menor o igual al percentil 25 de su tamaño
- **Estable:** entre el percentil 25 y el 75
- **Caro:** precio mayor o igual al percentil 75 de su tamaño

Clasificar dentro de cada tamaño evita un sesgo: si compararan todos los departamentos juntos, los barrios con departamentos más grandes parecerían caros solo por eso. En toda la ciudad el reparto es de alrededor de 25% baratos, 50% estables y 25% caros, así que lo interesante es ver qué barrios se apartan de ese reparto.

![Composición por barrio según categoría de precio](../images/19_caros_baratos_estables.png)

| Barrio | Barato | Estable | Caro |
|---|---|---|---|
| Puerto Madero | 0% | 21% | 79% |
| Palermo | 15% | 52% | 33% |
| Colegiales | 20% | 47% | 33% |
| Belgrano | 20% | 50% | 30% |
| Núñez | 19% | 52% | 29% |
| Recoleta | 20% | 54% | 25% |
| San Nicolás | 35% | 53% | 12% |
| Balvanera | 45% | 44% | 11% |
| Constitución | 47% | 44% | 9% |
| San Cristóbal | 53% | 43% | 4% |

Lo más claro:

- Puerto Madero concentra la oferta cara: casi 8 de cada 10 de sus departamentos están en el cuarto más caro de su tamaño.
- Palermo, Colegiales, Belgrano y Núñez tienen entre 29% y 33% de oferta cara, por encima del 25% de referencia, y relativamente poca oferta barata.
- Recoleta está justo en el reparto de referencia (25% caro).
- En el otro extremo, San Cristóbal, Constitución y Balvanera tienen la mayor proporción de oferta barata (entre 45% y 53%) y muy poca cara (entre 4% y 11%). San Nicolás, con mucha oferta, también se inclina a lo barato: 35% barato y solo 12% caro.

El orden de los barrios coincide en líneas generales con el del ranking de precio mediano de la sección 6, y eso me da confianza de que el resultado no depende de cómo lo medí.

Aclaro que "caro" acá significa estar en el 25% más caro de su tamaño, no que esté mal valuado. La clasificación no tiene en cuenta ni la calidad ni los servicios, entran solo barrios con 100 anuncios o más y los porcentajes están redondeados.

---

## 8. Estadía mínima y precio

![Anuncios según la estadía mínima](../images/10_estadia_minima.png)

| Estadía mínima | Anuncios | % |
|---|---|---|
| 1 a 2 noches | 14.638 | 64,1% |
| 3 a 6 noches | 6.400 | 28,0% |
| 7 a 29 noches | 1.543 | 6,8% |
| 30 o más noches | 244 | 1,1% |

Casi dos de cada tres anuncios piden solo 1 o 2 noches. Es un mercado de turismo y escapadas, y las estadías largas son muy pocas.

![Precio por noche según estadía mínima](../images/02_precio_por_estadia.png)

A mayor estadía mínima, menor precio por noche. En departamentos de 1 dormitorio, comparado con las estadías de 1 a 2 noches, el precio es 10% menor en las de 3 a 6 noches, 29% menor en las de 7 a 29 y 46% menor en las de 30 o más.

Me quedé con la duda de si esto pasaba porque las estadías largas están en barrios más baratos. Lo revisé: dentro de cada barrio (11 barrios con muestra suficiente) las estadías de 7 noches o más cobran entre 21% y 39% menos, con una diferencia típica del 27%. El patrón se sostiene.

Ojo: es el precio publicado por noche, no lo efectivamente pagado, y no es una garantía de descuento, es lo que se ve en promedio. Los monoambientes y los de 3 o más dormitorios con 30 noches o más tienen menos de 30 publicaciones, así que no sirven para concluir nada.

---

## 9. Servicios y precio

![Diferencia de precio según servicios](../images/04_servicios.png)

Comparé el precio de cada publicación con la mediana de su grupo, según tenga o no cada servicio:

| Servicio | Diferencia de precio |
|---|---|
| Estacionamiento en el edificio | +22% |
| Pileta | +18% |
| Balcón | +13% |
| Aire acondicionado | sin diferencia (lo tiene el 70%) |

Las diferencias se mantienen si comparo solo edificios con ascensor (estacionamiento +23%, pileta +17%, balcón +13%). El aire acondicionado parece un estándar: lo tiene la mayoría y no se asocia a un precio mayor.

De nuevo, es una asociación. Los servicios del edificio suelen venir juntos y en parte reflejan que el edificio es más moderno o de mayor categoría. Tampoco controlo la superficie ni la ubicación exacta dentro del barrio.

---

## 10. Estacionalidad

![Actividad de reseñas por mes](../images/03_estacionalidad.png)

Para ver cuándo hay más movimiento usé la actividad de reseñas de 2023, 2024 y 2025 (años completos y posteriores a la pandemia). Una reseña indica cuándo hubo una estadía, no cuándo se reservó.

- Noviembre es el mes más fuerte: concentra el 12,4% de las reseñas del año, un 49% más que un mes típico. Le siguen diciembre (10,4%), octubre (9,5%) y julio (9,2%).
- Los meses más flojos son febrero (5,9%), mayo (6,7%), enero y junio (6,8%).
- Noviembre es el mes más fuerte en 2023, en 2025 y en los 16 barrios analizados; en 2024 empata con diciembre (24.165 contra 24.255 reseñas). Febrero es el mes más bajo en todos los barrios.
- La intensidad varía: en Palermo, Puerto Madero y Monserrat el mes pico tiene entre 1,7 y 1,9 veces la actividad del mes más bajo. En Núñez, Belgrano, Caballito y Balvanera, entre 2,6 y 3,2 veces.

Hay que tomarlo con cuidado: las reseñas crecieron cerca de un 30% por año, lo que puede inflar los últimos meses de cada año. Además solo están las publicaciones que siguen activas hoy, así que el pasado se ve más chico de lo que fue. Núñez y Caballito tienen muestras más chicas.

---

## 11. Conclusión

Después de todo el recorrido, me quedo con cuatro ideas sobre Airbnb en Buenos Aires.

**1. No es un mercado uniforme.** El precio cambia mucho según el tipo de alojamiento (una habitación cuesta menos de la mitad que un departamento), según el barrio (en departamentos enteros, de unos 84.000 en San Cristóbal a más de 200.000 en Puerto Madero) y según las condiciones de la estadía (pedir 7 noches o más se asocia con un precio por noche 27% menor, dentro de un mismo barrio).

**2. La oferta está concentrada.** Palermo reúne más de un tercio de los departamentos enteros, y tres barrios, casi el 58%. Y aunque la mayoría de los anfitriones tiene un solo anuncio, un grupo chico con muchas propiedades maneja una parte muy grande de la oferta y cobra, en promedio, más.

**3. Solo Puerto Madero se despega en precio.** Los barrios caros del norte (Palermo, Colegiales, Belgrano, Núñez, Recoleta) están apenas entre 5% y 9% por encima de la mediana de departamentos enteros de la ciudad. Y la puntuación, alta y pareja en todos los barrios, casi no ordena el mercado: se puede encontrar buena puntuación en zonas baratas.

**4. Hay una temporada clara.** Noviembre es el mes de mayor actividad y febrero el de menor, en todos los barrios analizados.

### Lo que no se puede concluir

- **Causas.** Todo lo anterior son asociaciones. Que una publicación con estacionamiento cueste más no significa que el estacionamiento sea la causa.
- **Precios pagados ni ocupación.** Analicé precios publicados y reseñas, no reservas.
- **Evolución en el tiempo.** Es una sola foto del 23/09/2026: no hay serie de precios y no se puede ajustar por inflación.
- **La oferta nueva.** Quedan afuera los anuncios sin reseñas recientes.

---

Proyecto completo (código, notebooks y metodología): [repositorio en GitHub](../README.md)

Fuente de los datos: [Inside Airbnb](https://insideairbnb.com/get-the-data/).
