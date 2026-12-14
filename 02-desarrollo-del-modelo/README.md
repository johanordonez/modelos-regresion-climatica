# Reconstrucción de temperatura del mar mediante regresión

Proyecto final del curso de Fundamentos de Regresión, Maestría en Ingeniería Electrónica, Universidad de Nariño.

**Autor:** Johan David Ordoñez Castro

## Actividad

El ejercicio consistía en proponer un modelo que mejorara las referencias de la nota de clase para estimar la temperatura superficial del mar (SST) en un sensor central. Se simuló la falla del sensor ocultando su lectura durante la prueba. Los modelos reconstruyen esa lectura con la información de cuatro sensores vecinos que siguen registrando.

El archivo `clima.csv` contiene 802 registros mensuales, de enero de 1950 a octubre de 2016. Aunque su extensión es `.csv`, su formato interno es MATLAB y el cuaderno lo lee con `scipy.io.loadmat`.

## Modelos y evaluación

La regresión base combina las lecturas vecinas del mes actual, su historial y la posición del mes en el ciclo anual. El ajuste da más peso a los meses recientes y usa regularización L2. Los modelos con corrección suman a la estimación base un ajuste aprendido de errores históricos en condiciones parecidas.

| Modelo | Historial de los vecinos | Corrección |
| --- | --- | --- |
| 1 | Seis meses | Regresión base |
| 2 | Seis meses | Corrige al Modelo 1 |
| 3 | Doce meses | Regresión base |
| 4 | Doce meses | Corrige al Modelo 3 |

La validación usa cuatro bloques cronológicos, con 288 estimaciones en total. Para la prueba principal se ajustaron los modelos con datos de 1951 a 2003 y se reservaron los 154 meses de enero de 2004 a octubre de 2016.

## Resultados

| Modelo | R² en validación | R² en prueba | RMSE en prueba (°C) | MAE en prueba (°C) | MAPE en prueba (%) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 0,95613 | 0,97030 | 0,22415 | 0,17588 | 0,68481 |
| 2 | **0,95648** | 0,97008 | 0,22498 | 0,17538 | 0,68299 |
| 3 | 0,95417 | 0,97250 | 0,21566 | 0,16866 | 0,65729 |
| 4 | 0,95460 | **0,97253** | **0,21554** | **0,16818** | **0,65534** |

El **Modelo 2** obtuvo el mayor R² en validación y es el que se elegiría con ese criterio. El **Modelo 4** obtuvo el mayor R² observado en la prueba principal, prácticamente igual al del Modelo 3. Su error absoluto medio fue de aproximadamente **0,17 °C**.

El R² de prueba del Modelo 4 quedó por encima del **0,9692** publicado para el mejor modelo de la nota de clase. La nota no especifica los meses exactos sobre los que calculó esa cifra. Para confirmar la mejora en igualdad de condiciones habría que evaluar ambos modelos sobre los mismos meses y con la misma información disponible.

## Archivos y ejecución

- [Cuaderno de Python](modelos-regresion-climatica.ipynb). Incluye el código, las gráficas y las métricas.
- [Presentación de resultados](diapositivas.pdf).
- [Datos del taller](clima.csv). Archivo suministrado para la actividad.

En **Google Colab**, abre el cuaderno, guarda `clima.csv` en Google Drive y ajusta `folder_path` en la primera celda de código. Autoriza la conexión a Drive y ejecuta las celdas en orden. También puedes ejecutarlo en **Jupyter** con `clima.csv` en el directorio de trabajo. El cuaderno utiliza NumPy, pandas, SciPy, Matplotlib e IPython.
