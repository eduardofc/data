# data

Colección de datasets públicos para prácticas de análisis de datos y machine learning.
La mayoría han sido **modificados con fines didácticos** respecto al original (traducción de
columnas, selección de filas o columnas, limpieza, introducción de valores, etc.), por lo que
no deben considerarse una copia fiel de los datos originales. Cada fichero indica su fuente
original, su licencia y, cuando procede, los principales cambios realizados. Los derechos
sobre los datos originales pertenecen a sus autores.

> ⚠️ = información pendiente de completar o verificar.

## Datasets

- **`AF-SL-TablasGarantiasHogar-Completo-Modalidad14-v11-CAS.pdf`**,
  **`AF-SL-TablasGarantiasHogar-Eficaz-Modalidad13-v5-CAS.pdf`**,
  **`AF-SL-TablasGarantiasHogar-Premium-Modalidad15-v13-CAS.pdf`**
  - Fuente: documentos públicos descargados en 2024 de la web oficial de Santalucía Seguros (https://www.santalucia.es).
  - Uso: exclusivamente educativo y de demostración (ejemplos de extracción de información de documentos). No se utilizan con fines comerciales ni representan a Santalucía Seguros; todos los derechos pertenecen a su titular.
  - Cambios: ninguno.

- **`IMDB_Dataset1.csv`**, **`IMDB_Dataset2.csv`**, **`IMDB_Dataset3.csv`**
  - Fuente: *Large Movie Review Dataset* — Maas, A. et al. (2011). *Learning Word Vectors for Sentiment Analysis*. ACL. https://ai.stanford.edu/~amaas/data/sentiment/ (versión "IMDB Dataset of 50K Movie Reviews" de Kaggle).
  - Licencia: ⚠️ sin licencia explícita; se distribuye para investigación citando el artículo.
  - Cambios: el dataset de 50.000 reseñas dividido en tres ficheros.

- **`MtWashingtonDailyTemps.csv`**
  - Fuente: ⚠️ pendiente (datos diarios de temperatura y viento del Mount Washington, dic. 2014 – dic. 2018).
  - Licencia: ⚠️ pendiente.

- **`airbnb_2019.csv`**, **`airbnb_2019_2.csv`**
  - Fuente: Inside Airbnb — New York City, 2019. http://insideairbnb.com (versión "New York City Airbnb Open Data" de Kaggle).
  - Licencia: CC BY 4.0.
  - Cambios: `airbnb_2019_2.csv` elimina las columnas de identificación (`id`, `name`, `host_id`, `host_name`).

- **`airline-passengers.csv`**
  - Fuente: Box, G. E. P., Jenkins, G. M. y Reinsel, G. C. (1976). *Time Series Analysis, Forecasting and Control*. Serie mensual de pasajeros de aerolíneas internacionales, 1949–1960 (dataset `AirPassengers` de R).
  - Licencia: dominio público / uso libre con cita.

- **`amazon_electronics.csv`**, **`amazon_home.csv`**, **`amazon_sports.csv`**
  - Fuente: *The Multilingual Amazon Reviews Corpus* — Keung, P. et al. (2020). EMNLP. Reseñas en español.
  - Licencia: ⚠️ términos propios de Amazon, solo para investigación no comercial. Verificar si permite la redistribución.
  - Cambios: filtrado por categoría de producto y selección de columnas.

- **`boston.csv`**
  - Fuente: `sklearn.datasets.load_boston` de scikit-learn 1.1.3.

- **`breast_cancer_data.csv`**
  - Fuente: *Breast Cancer Wisconsin (Diagnostic)* — Wolberg, W., Mangasarian, O., Street, N. y Street, W. (1993). UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
  - Licencia: CC BY 4.0.

- **`diabetes.csv`**
  - Fuente: *Pima Indians Diabetes Database* — National Institute of Diabetes and Digestive and Kidney Diseases. Smith, J. W. et al. (1988).
  - Licencia: ⚠️ verificar (CC0 en Kaggle).
  - Cambios: subconjunto de filas de `pima-indians-diabetes.csv` (551 de 768) modificado con fines didácticos.

- **`diabetes_reg.csv`**
  - Fuente: `sklearn.datasets.load_diabetes` de scikit-learn — Efron, B. et al. (2004). *Least Angle Regression*. Annals of Statistics.
  - Licencia: BSD-3-Clause (scikit-learn).

- **`drivers.csv`**, **`drivers2.csv`**
  - Fuente: dataset `Seatbelts` / `UKDriverDeaths` de R — Harvey, A. C. y Durbin, J. (1986). *Journal of the Royal Statistical Society*, Series A, 149, 187–227.
  - Licencia: uso libre con cita (paquete `datasets` de R).
  - Cambios: selección de columnas; `drivers2.csv` renombra `Date` a `date`.

- **`es_en.csv`**
  - Fuente: Tatoeba Project (https://tatoeba.org), vía ManyThings.org (https://www.manythings.org/anki/).
  - Licencia: CC BY 2.0 FR.
  - Cambios: muestra de 10.000 pares de frases inglés–español.

- **`flights.csv`**
  - Fuente: paquete de R `pnwflights14` (vuelos desde Portland y Seattle, 2014), de Chester Ismay y Hadley Wickham. https://github.com/ismayc/pnwflights14
  - Licencia: CC0 1.0.

- **`horse.csv`**, **`horse2.csv`**
  - Fuente: *Horse Colic* — McLeish, M. y Cecile, M. UCI Machine Learning Repository. https://doi.org/10.24432/C58W2F
  - Licencia: CC BY 4.0.
  - Cambios: `horse2.csv` selecciona columnas y elimina filas.

- **`house_pricing_79.csv`**, **`house_princing_79_description.txt`**
  - Fuente: De Cock, D. (2011). *Ames, Iowa: Alternative to the Boston Housing Data*. Journal of Statistics Education, 19(3). Versión de la competición de Kaggle "House Prices: Advanced Regression Techniques".
  - Licencia: ⚠️ verificar reglas de la competición de Kaggle.

- **`imdb_comments.csv`**
  - Fuente: *Large Movie Review Dataset* — Maas, A. et al. (2011). ACL. https://ai.stanford.edu/~amaas/data/sentiment/
  - Licencia: ⚠️ sin licencia explícita; se distribuye para investigación citando el artículo.
  - Cambios: subconjunto de reseñas.

- **`impago_tarjetas.csv`**
  - Fuente: *Default of Credit Card Clients* — Yeh, I-C. (2009). UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H
  - Licencia: CC BY 4.0.
  - Cambios: columnas traducidas al español y renombradas.

- **`iris.csv`**
  - Fuente: Fisher, R. A. (1936). *Iris*. UCI Machine Learning Repository. https://doi.org/10.24432/C56C76
  - Licencia: CC BY 4.0.

- **`kddcup99.csv`**
  - Fuente: *KDD Cup 1999 Data*. UCI Machine Learning Repository, obtenido con `sklearn.datasets.fetch_kddcup99`. https://doi.org/10.24432/C51C7N
  - Licencia: CC BY 4.0.
  - Cambios: muestra de filas y selección de columnas.

- **`melb_data.csv`**
  - Fuente: *Melbourne Housing Snapshot* (Kaggle, Dans Becker), basado en *Melbourne Housing Market* de Tony Pino.
  - Licencia: CC BY-NC-SA 4.0. ⚠️ Verificar; si se confirma, este fichero se redistribuye bajo la misma licencia y sin fines comerciales.

- **`opl_programming_language.csv`**, **`opl_programming_language_2.csv`**
  - Fuente: ⚠️ pendiente (preguntas y respuestas sobre el lenguaje OPL de Psion; ¿elaboración propia?).
  - Cambios: `opl_programming_language.csv` usa formato de prompt `[INST]`; `_2` usa columnas `question`/`response`.

- **`pima-indians-diabetes.csv`**
  - Fuente: *Pima Indians Diabetes Database* — National Institute of Diabetes and Digestive and Kidney Diseases. Smith, J. W. et al. (1988).
  - Licencia: ⚠️ verificar (CC0 en Kaggle).
  - Cambios: columnas renombradas.

- **`reservas_hotel.csv`**, **`reservas_hotel2.csv`**, **`reservas_hotel_2.csv`**
  - Fuente: Antonio, N., de Almeida, A. y Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
  - Licencia: CC BY 4.0.
  - Cambios: columnas traducidas al español; selección de columnas y, en `reservas_hotel_2.csv`, eliminación de filas.

- **`state_x77.csv`**
  - Fuente: dataset `state.x77` de R — U.S. Department of Commerce, Bureau of the Census (1977). *Statistical Abstract of the United States*.
  - Licencia: dominio público.

- **`titanic-2.csv`**
  - Fuente: competición de Kaggle "Titanic – Machine Learning from Disaster" (`train.csv`).
  - Licencia: ⚠️ verificar reglas de la competición de Kaggle.
  - Cambios: añadida la columna `Title` extraída del nombre.

- **`weather_usa.csv`**
  - Fuente: ⚠️ pendiente (precipitación, temperatura y horas de sol por estado de EE. UU.).
  - Licencia: ⚠️ pendiente.
