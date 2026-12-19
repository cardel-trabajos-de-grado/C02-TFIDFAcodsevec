# TFIDFAcodsevec

Variante de Acodsevec que clasifica enfermedades caninas con pesos TF-IDF en lugar de conteos de síntomas.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Análisis comparativo de dos sistemas expertos para el apoyo diagnóstico veterinario en los caninos (ACODSEVEC) |
| Autores | Carlos Andrés Cabrera Matabajoy, Christian David Noreña Valencia |
| Director | Joshua David Triana Madrid |
| Codirector | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2016 |
| Repositorios del trabajo | [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec): clasificador en Java con conteo de síntomas<br>[C02-TFIDFAcodsevec](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevec): variante con pesos TF-IDF<br>[C02-TFIDFAcodsevecGUI](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevecGUI): variante TF-IDF con pantalla de diagnóstico<br>[C02-RLMacodsevec](https://github.com/cardel-trabajos-de-grado/C02-RLMacodsevec): prototipo en Python con regresión lineal múltiple |
| Repositorio original | [Christian1994/TFIDFAcodsevec](https://github.com/Christian1994/TFIDFAcodsevec) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C02-acodsevec-web/ |

## De qué trata

El trabajo compara una red neuronal y un clasificador de documentos para apoyar el diagnóstico veterinario en perros. La descripción general, con las enfermedades, los datos y los resultados, está en [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec).

Esta es la segunda de las tres aplicaciones en Java. Conserva la ventana y las 463 historias clínicas de la primera, y cambia la forma de ponderar los síntomas.

## Cómo funciona

Durante el entrenamiento, el programa calcula tres matrices:

- **TF:** número de historias de una enfermedad que tienen el síntoma.
- **IDF:** logaritmo natural del total de historias de entrenamiento dividido entre uno más las historias que tienen el síntoma.
- **TF-IDF:** producto de las dos anteriores. Un síntoma que aparece en casi todas las historias pierde peso.

Cada fila se divide por su norma vectorial. El diagnóstico es la enfermedad con el mayor producto punto frente a los síntomas del caso. El entrenamiento usa el 80 % de las historias, escogidas al azar, y la prueba usa las demás.

La ventana ofrece `Entrenar`, `Probar`, `Estadísticas` y `Pruebas cíclicas`, que repite el proceso 100 veces.

## Tecnologías

Java 8, Swing, NetBeans con Ant y el generador aleatorio `MersenneTwisterFast`, de terceros.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `src/logica/DatasetLogica.java` | Matrices TF, IDF y TF-IDF, similitud y pruebas |
| `src/modelo/` | Historias clínicas y su clase |
| `src/vista/` | Ventana principal |
| `src/mersennetwister/` | Generador aleatorio |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

Se abre la carpeta en NetBeans, con Java 8 o superior, y se ejecuta `vista.DatasetVista`, o se usa Ant:

```bash
ant run
```

## Resultados

El documento del trabajo (capítulo 6) compara esta variante con la de conteos, ambas entrenadas con el 80 % de las historias:

| Variante | Aciertos en promedio | Tiempo |
|---|---|---|
| Conteos con normalización | 64,1 % | 52 ms |
| TF-IDF con normalización | 76,64 % | 128 ms |

Por esa diferencia en aciertos, los autores la consideran la más apropiada de las técnicas que probaron, incluida la red neuronal.

## Limitaciones

- Las historias clínicas están escritas en el código.
- El repositorio no guarda los reportes de las pruebas.
- No hay pruebas automáticas.

## Licencia

El repositorio no declara licencia.
