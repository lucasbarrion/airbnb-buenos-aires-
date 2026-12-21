# Diccionario de variables

Columnas de `data/processed/listings_limpio.csv` (22.825 anuncios, 96 columnas). Las 91 primeras vienen de Inside Airbnb (`listings.csv.gz`, foto del 23/09/2026) y se conservan como llegan. Las marcadas como **derivada** se crean en los notebooks.

Tipos: entero, decimal, texto, fecha, booleano (verdadero/falso), URL.

## Columnas derivadas (creadas en el proyecto)

| Columna | Tipo | Dónde | Significado |
|---|---|---|---|
| `price_num` | decimal | notebook 02 | **Derivada.** Precio por noche en pesos, convertido a número desde `price` (texto "$186,530.00"). |
| `precio_atipico` | booleano | notebook 02 | **Derivada.** Verdadero si el precio es menor a 10.000 o mayor a 5.000.000. En la base limpia siempre es falso (esos anuncios se descartan). |
| `dormitorios_grupo` | texto | notebook 02 | **Derivada.** Tamaño según `bedrooms`: Monoambiente (0), 1, 2 o 3+. Vacío en 8 anuncios sin dato de dormitorios. |
| `estadia_grupo` | texto | notebook 02 | **Derivada.** Estadía mínima según `minimum_nights`: 1-2, 3-6, 7-29 o 30+ noches. |
| `anfitrion_grande` | booleano | notebook 02 | **Derivada.** Verdadero si el anfitrión tiene 5 o más anuncios (`calculated_host_listings_count`). |
| `nivel_precio` | texto | notebook 03 (no se guarda en el CSV) | **Derivada.** Solo departamentos enteros. Barato (precio ≤ P25 de su tamaño), Estable o Caro (≥ P75 de su tamaño), con percentiles de toda la ciudad. Vacío en habitaciones privadas y en los 8 anuncios sin dato de dormitorios. |
| `caro_relativo` | entero (1/0) | notebook 03 (no se guarda en el CSV) | **Derivada.** 1 si el precio es ≥ P75 de su tipo + tamaño en toda la ciudad. Es la columna `caro` del mapa (`docs/datos_mapa.json`). 0 en los 8 anuncios sin dato de dormitorios. |
| `tiene_pileta`, `tiene_aire`, `tiene_estacionamiento`, `tiene_balcon`, `tiene_ascensor` | booleano | notebook 03 (no se guarda en el CSV) | **Derivadas.** Si `amenities` incluye cada servicio (reglas en la celda 15c). `tiene_ascensor` se usa para la comparación de la celda 17. |

## Columnas de Inside Airbnb

### Anuncio
| Columna | Tipo | Significado |
|---|---|---|
| `id` | entero | Identificador del anuncio. |
| `listing_url` | URL | Página del anuncio. |
| `scrape_id` | entero | Identificador de la descarga de Inside Airbnb. |
| `last_scraped` | fecha | Día en que se descargó el anuncio. |
| `source` | texto | Cómo encontró Inside Airbnb el anuncio. Vacía en el 98%; el resto dice "previous scrape". |
| `name` | texto | Título del anuncio. |
| `description` | texto | Descripción del anuncio. |
| `neighborhood_overview` | texto | Descripción del barrio escrita por el anfitrión. |
| `picture_url` | URL | Foto principal. |
| `license` | texto | Número de habilitación, si lo informa (vacía en el 98%). |
| `instant_bookable` | booleano | Si se puede reservar sin aprobación del anfitrión. Vacía en esta foto. |

### Anfitrión
| Columna | Tipo | Significado |
|---|---|---|
| `host_id` | entero | Identificador del anfitrión. |
| `host_url`, `host_profile_url` | URL | Perfil del anfitrión. |
| `host_profile_id` | entero | Identificador del perfil. |
| `host_name` | texto | Nombre del anfitrión. |
| `host_since` | fecha | Fecha de alta como anfitrión. |
| `hosts_time_as_user_years`, `hosts_time_as_user_months` | entero | Antigüedad como usuario de Airbnb. |
| `hosts_time_as_host_years`, `hosts_time_as_host_months` | entero | Antigüedad como anfitrión. |
| `host_location` | texto | Dónde dice vivir el anfitrión. |
| `host_about` | texto | Presentación del anfitrión. |
| `host_response_time` | texto | Tiempo típico de respuesta. |
| `host_response_rate`, `host_acceptance_rate` | decimal | % de mensajes respondidos y de reservas aceptadas. |
| `host_is_superhost` | booleano | Si es Superanfitrión. |
| `host_thumbnail_url`, `host_picture_url` | URL | Foto del anfitrión. |
| `host_neighbourhood` | texto | Barrio del anfitrión. |
| `host_listings_count`, `host_total_listings_count` | entero | Anuncios del anfitrión según Airbnb (incluye otras ciudades). |
| `host_verifications` | texto | Medios de verificación. |
| `host_has_profile_pic`, `host_identity_verified` | booleano | Si tiene foto y si verificó su identidad. |
| `calculated_host_listings_count` | entero | Anuncios del anfitrión en esta foto de Buenos Aires. **Es la que usa el proyecto.** |
| `calculated_host_listings_count_entire_homes`, `_private_rooms`, `_shared_rooms` | entero | Lo mismo, por tipo de alojamiento. |

### Ubicación
| Columna | Tipo | Significado |
|---|---|---|
| `neighbourhood` | texto | Barrio escrito por el anfitrión. Vacía en esta foto. |
| `neighbourhood_cleansed` | texto | Barrio asignado por Inside Airbnb según las coordenadas. **Es el barrio que usa el proyecto.** |
| `neighbourhood_group_cleansed` | texto | Agrupación de barrios. Vacía en esta foto. |
| `latitude`, `longitude` | decimal | Coordenadas aproximadas: Inside Airbnb las corre hasta 150 m por privacidad. |

### Alojamiento
| Columna | Tipo | Significado |
|---|---|---|
| `property_type` | texto | Tipo de propiedad según el anfitrión (departamento, loft, etc.). |
| `room_type` | texto | Entire home/apt (departamento entero) o Private room (habitación privada). |
| `accommodates` | entero | Cantidad de huéspedes. |
| `bathrooms`, `bathrooms_text` | decimal / texto | Baños. |
| `bedrooms` | decimal | Dormitorios (0 = monoambiente). |
| `beds` | decimal | Camas. |
| `amenities` | texto | Lista de servicios. |

### Precio y estadía
| Columna | Tipo | Significado |
|---|---|---|
| `price` | texto | Precio publicado por noche, en pesos, como texto. Se usa `price_num`. |
| `price_quote_checkin_date`, `price_quote_checkout_date` | fecha | Fechas de la cotización de ejemplo. |
| `price_quote_total_price`, `price_quote_price_per_night` | decimal | Precio total y por noche de esa cotización. |
| `price_quote_raw` | texto | Cotización completa, sin procesar. |
| `minimum_nights`, `maximum_nights` | entero | Estadía mínima y máxima. |
| `minimum_minimum_nights`, `maximum_minimum_nights`, `minimum_maximum_nights`, `maximum_maximum_nights` | entero | Variaciones de esas reglas en el calendario. |
| `minimum_nights_avg_ntm`, `maximum_nights_avg_ntm` | decimal | Promedio de esas reglas en los próximos meses. |

### Disponibilidad
| Columna | Tipo | Significado |
|---|---|---|
| `calendar_updated` | texto | Última actualización del calendario. Vacía en esta foto. |
| `has_availability` | booleano | Si tiene fechas disponibles. |
| `availability_30`, `_60`, `_90`, `_365` | entero | Noches disponibles en los próximos 30, 60, 90 y 365 días. |
| `availability_eoy` | entero | Noches disponibles hasta fin de año. |
| `calendar_last_scraped` | fecha | Día en que se descargó el calendario. |
| `estimated_occupancy_l365d` | entero | Noches ocupadas estimadas por Inside Airbnb en el último año. No se usa: es una estimación. |
| `estimated_revenue_l365d` | decimal | Ingreso estimado en el último año. No se usa, por el mismo motivo. |

### Reseñas
| Columna | Tipo | Significado |
|---|---|---|
| `number_of_reviews` | entero | Reseñas totales. |
| `number_of_reviews_ltm`, `number_of_reviews_l30d`, `number_of_reviews_ly` | entero | Reseñas de los últimos 12 meses, de los últimos 30 días y del año anterior. |
| `first_review`, `last_review` | fecha | Primera y última reseña. `last_review` define si el anuncio está activo. |
| `review_scores_rating` | decimal | Puntuación general (0 a 5). |
| `review_scores_accuracy`, `_cleanliness`, `_checkin`, `_communication`, `_location`, `_value` | decimal | Puntuaciones por aspecto (0 a 5). |
| `reviews_per_month` | decimal | Reseñas por mes desde la primera. |
