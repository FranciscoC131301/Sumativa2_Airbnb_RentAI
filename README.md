# RentAI Profesional – Sumativa 2

## Información del proyecto

- Autor: Francisco Javier Carvajal Leiva.
- Universidad: Universidad Andrés Bello (UNAB).
- Carrera: Ingeniería Civil Informática Advance.
- Asignatura: Aprendizaje de Máquina.
- Código: ACIF104.
- Evaluación: Sumativa 2 – Fase 3.
- Fecha: 05/12/2026.

## 1. Descripción del proyecto

RentAI Profesional es un sistema predictivo basado en Machine Learning, desarrollado para estimar el precio por noche de alojamientos Airbnb en Santiago de Chile.

El proyecto busca apoyar la toma de decisiones de propietarios y administradores inmobiliarios mediante técnicas de aprendizaje automático, análisis de datos, optimización de modelos y herramientas de inteligencia artificial explicable mediante SHAP.

La solución integra un modelo Random Forest optimizado con una aplicación web que incorpora autenticación, seguridad, historial de predicciones y monitoreo operacional.

## 2. Objetivos del proyecto

- Estimar precios de alojamientos en pesos chilenos.
- Mejorar la calidad de los datos.
- Comparar técnicas de Machine Learning y Deep Learning.
- Optimizar los modelos mediante validación cruzada.
- Evaluar el rendimiento mediante métricas de regresión.
- Incorporar explicabilidad mediante SHAP.
- Integrar el modelo en una aplicación web.

## 3. Descarga del proyecto

Debido al tamaño de los modelos entrenados y los archivos experimentales, el proyecto se encuentra disponible mediante GitHub Releases.

Instrucciones:

1. Ingresar a la sección Releases del repositorio.
2. Seleccionar la versión correspondiente a la Sumativa 2.
3. Descargar RentAI_Airbnb.2.zip desde Assets.
4. Descomprimir el archivo.
5. Seguir las instrucciones de instalación y ejecución del sistema.

## 4. Estructura del proyecto

    RentAI_Airbnb/
    ├── backend/
    ├── datasets/
    ├── frontend/
    ├── models/
    ├── notebooks/
    ├── resultados/
    ├── tests/
    ├── .env.example
    ├── .gitignore
    ├── Iniciar_RentAI.bat
    └── requirements.txt

### Descripción de las carpetas

| Carpeta | Descripción |
|---|---|
| backend | Código Python, API, seguridad y monitoreo. |
| datasets | Datos originales o instrucciones de descarga y datos procesados. |
| frontend | Interfaz web, HTML, CSS, JavaScript e imágenes. |
| models | Modelos entrenados y archivos de configuración. |
| notebooks | Limpieza, entrenamiento, validación y evaluación. |
| resultados | Gráficos, métricas, auditorías y resultados SHAP. |
| tests | Pruebas automatizadas del sistema. |

## 5. Tecnologías utilizadas

### Machine Learning y análisis de datos

- Python 3.12.
- Pandas.
- NumPy.
- Scikit-learn.
- CatBoost.
- SHAP.
- Joblib.
- Matplotlib.
- Seaborn.

### Desarrollo backend

- FastAPI.
- Uvicorn.
- Pydantic.
- SQLite.
- JWT.
- Argon2.

### Desarrollo frontend

- HTML.
- CSS.
- JavaScript.

### Entornos de desarrollo

- Google Colab.
- Visual Studio Code.
- Anaconda.
- Jupyter Notebook.
- GitHub.

## 6. Instalación del sistema

Descomprimir el proyecto y abrir Anaconda Prompt en la carpeta raíz.

### Crear el entorno virtual

```bash
conda create -n rentai_final python=3.12 -y
```

### Activar el entorno

```bash
conda activate rentai_final
```

### Instalar las dependencias

```bash
python -m pip install -r requirements.txt
python -m pip install -r models/requirements_modelo.txt
```

## 7. Configuración de seguridad

Por motivos de seguridad, el archivo .env real no debe incluirse en el repositorio.

El proyecto contiene el archivo .env.example, que funciona como plantilla de configuración.

Ejecutar el siguiente comando desde la carpeta raíz para crear un archivo .env con una clave JWT aleatoria, siempre que el archivo no exista previamente.

```bash
python -c "from pathlib import Path; import secrets; p=Path('.env'); p.exists() or p.write_text(Path('.env.example').read_text(encoding='utf-8').replace('REEMPLAZAR_CON_CLAVE_SEGURA', secrets.token_hex(32)), encoding='utf-8')"
```

Si existe un archivo .env con una clave de ejemplo, deberá reemplazarse por una clave segura nueva.

No compartir ni publicar las credenciales generadas.

## 8. Ejecución de la aplicación

Desde la carpeta raíz del proyecto, ejecutar:

```bash
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8081
```

Abrir el navegador e ingresar a:

http://127.0.0.1:8081

Documentación de la API:

http://127.0.0.1:8081/docs

Estado del sistema:

http://127.0.0.1:8081/api/health

El frontend se encuentra integrado con FastAPI, por lo que no requiere la ejecución de un servidor independiente.

También es posible utilizar Iniciar_RentAI.bat, siempre que Anaconda esté instalada en la ruta correspondiente y exista el entorno rentai_final.

Para detener el servidor, presionar Ctrl+C.

## 9. Metodología del proyecto

El proyecto utiliza la metodología CRISP-DM:

1. Comprensión del negocio.
2. Comprensión de los datos.
3. Preparación de los datos.
4. Modelado.
5. Evaluación.
6. Despliegue.

Durante la tercera fase se incorporaron las correcciones correspondientes a la primera evaluación, fortaleciendo la calidad de los datos, la optimización de los modelos y la explicabilidad de los resultados.

## 10. Limpieza y preprocesamiento

El proceso contempla:

- Eliminación de registros duplicados.
- Imputación de valores faltantes.
- Tratamiento de valores extremos.
- Análisis mediante IQR, MAD y percentiles.
- Escalamiento mediante RobustScaler.
- Estandarización del objetivo interno de las redes neuronales.
- Codificación One-Hot Encoding.
- Transformación logarítmica del precio.
- Análisis de correlaciones.
- Auditoría de calidad de los datos.

### Distribución definitiva de los datos

| Conjunto | Registros |
|---|---:|
| Entrenamiento | 12.525 |
| Validación | 2.676 |
| Prueba | 2.678 |
| Total | 17.879 |

La partición inicial se realizó mediante una distribución de 70 % para entrenamiento, 15 % para validación y 15 % para prueba, utilizando una semilla aleatoria de 42.

## 11. Modelos de aprendizaje automático

### Machine Learning

- DummyRegressor: línea base mediante la mediana.
- Regresión lineal.
- Árbol de decisión.
- Random Forest.
- Random Forest Mejorado.
- Gradient Boosting.
- CatBoost.

### Deep Learning

- MLP de dos capas ocultas: 64 y 32 neuronas.
- MLP de tres capas ocultas: 128, 64 y 32 neuronas.
- MLP de cuatro capas ocultas: 128, 96, 64 y 32 neuronas.

Las redes neuronales utilizan funciones de activación ReLU y una salida correspondiente al precio estimado.

## 12. Optimización y validación

Se incorporaron las siguientes técnicas:

- RandomizedSearchCV.
- Validación cruzada K-Fold de tres particiones.
- Comparación de arquitecturas neuronales.
- Curvas de convergencia.
- Comparación de hiperparámetros.
- Evaluación con datos no utilizados durante el entrenamiento.

### Técnicas de muestreo

- Muestreo aleatorio.
- Muestreo estratificado.
- Bootstrap.

Estas técnicas fueron comparadas con el conjunto de entrenamiento completo para evaluar su efecto sobre el rendimiento predictivo.

## 13. Modelo seleccionado

El modelo definitivo corresponde a Random Forest Mejorado – Comercial Log – Optimizado.

Características:

- Aprendizaje supervisado.
- Problema de regresión.
- 14 variables predictoras.
- Transformación logarítmica del precio.
- Salida expresada en pesos chilenos.
- Segmento comercial entre $5.000 y $750.000 por noche.

## 14. Resultados obtenidos

Evaluación realizada sobre 2.678 registros del conjunto de prueba.

| Métrica | Línea base | Modelo optimizado |
|---|---:|---:|
| MAE | $38.292,54 | $18.380,98 |
| RMSE | $81.412,20 | $39.654,58 |
| R² | -0,0781 | 0,7442 |
| WAPE | 49,79 % | 23,90 % |

Los resultados evidencian una reducción aproximada del 52 % en el MAE respecto de la línea base evaluada sobre el mismo conjunto de prueba.

## 15. Explicabilidad mediante SHAP

Se incorporó SHAP para identificar la contribución de las variables predictoras sobre las estimaciones generadas por el modelo.

El proyecto contiene tres casos individuales de análisis, correspondientes a subestimación, sobreestimación y predicción cercana al precio real.

Las evidencias se encuentran en la carpeta resultados.

## 16. Funcionalidades de la aplicación

- Registro de usuarios.
- Inicio y cierre de sesión.
- Estimación de precios.
- Explicación de predicciones mediante SHAP.
- Historial de estimaciones.
- Eliminación de registros del historial.
- Información del modelo predictivo.
- Monitoreo operacional.
- Validación de datos ingresados.

## 17. Seguridad y monitoreo

El sistema incorpora:

- Autenticación mediante JWT.
- Protección de contraseñas mediante Argon2.
- Validación de entradas mediante Pydantic.
- Almacenamiento local mediante SQLite.
- Control de acceso.
- Registro de errores.
- Monitoreo de solicitudes.
- Medición de latencia y tiempos de inferencia.

Las bases de datos de usuarios y los registros operacionales se generan localmente durante la ejecución.

## 18. Reproducibilidad de los resultados

Para reproducir el entrenamiento:

1. Abrir Limpieza_Datos.ipynb en Google Colab.
2. Ejecutar las celdas y cargar ApMquina.csv.
3. Descargar el ZIP con los datos procesados.
4. Abrir EntrenamientoSumativa2_de_modelos_Airbnb.ipynb.
5. Cargar el ZIP generado durante la limpieza.
6. Ejecutar las etapas de entrenamiento, validación y optimización.
7. Descargar los modelos entrenados y las evidencias experimentales.
8. Copiar los modelos, la configuración y las dependencias correspondientes a la carpeta models.

Los gráficos y tablas de entrenamiento se encuentran en RentAI_Entrenamiento_Definitivo.zip o su carpeta descomprimida.

## 19. Pruebas automatizadas

Ejecutar las pruebas del modelo:

```bash
python -m pytest tests/test_modelo.py -v
```

Con el servidor iniciado, ejecutar desde otra terminal:

```bash
python -m pytest tests/test_api.py -v
```

Estas pruebas permiten evaluar el comportamiento de la API, los modelos predictivos y determinadas funcionalidades del sistema.

## 20. Propuestas de mejoras

- Actualización periódica del dataset.
- Incorporación de nuevas variables predictoras.
- Optimización del rendimiento por comuna.
- Fortalecimiento de los mecanismos de seguridad.
- Ampliación del monitoreo operacional.
- Evaluación con nuevos datos.
- Escalabilidad y futuro despliegue en infraestructura cloud.

## 21. Fuente de los datos

Inside Airbnb – Santiago de Chile.

https://insideairbnb.com/get-the-data/

Los datos fueron utilizados con fines académicos y sometidos a procedimientos de limpieza, transformación, análisis y modelado.

Inside Airbnb ofrece sus datasets descargables bajo licencia Creative Commons Attribution 4.0 International (CC BY 4.0).

https://creativecommons.org/licenses/by/4.0/

Se debe verificar la procedencia del archivo específico y evitar la redistribución innecesaria de datos personales.

## 22. Autoría y finalidad

Proyecto desarrollado individualmente por Francisco Javier Carvajal Leiva, estudiante de Ingeniería Civil Informática Advance de la Universidad Andrés Bello.

Asignatura: Aprendizaje de Máquina – ACIF104.

Sumativa 2 – Fase 3.

Diciembre de 2026.

RentAI Profesional es un prototipo académico independiente, sin afiliación oficial con Airbnb. Sus predicciones son orientativas y no constituyen tasaciones profesionales.
