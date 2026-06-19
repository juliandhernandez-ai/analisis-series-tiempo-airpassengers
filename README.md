# analisis-series-tiempo-airpassengers

# Análisis y Pronóstico de la Serie de Tiempo AirPassengers

## 📖 Descripción del Proyecto
Este repositorio contiene el desarrollo completo de un trabajo aplicado de **Series de Tiempo**, utilizando el clásico conjunto de datos **AirPassengers**. El objetivo es realizar un análisis exploratorio, estabilizar la varianza, evaluar la estacionariedad, ajustar un modelo ARIMA estacional y generar pronósticos para los próximos 4 períodos (meses).

El proyecto fue desarrollado como parte de un trabajo académico en la Universidad de Antioquia (Facultad de Ciencias Exactas y Naturales, Instituto de Matemáticas) y está escrito íntegramente en **R**.

## 📊 Fuente de los Datos
- **Dataset:** AirPassengers
- **Descripción:** Número mensual de pasajeros de aerolíneas internacionales (en miles).
- **Período:** Enero de 1949 a Diciembre de 1960.
- **Frecuencia:** Mensual (12 observaciones por año).
- **Fuente:** Box & Jenkins (1976). Tiempo Series Analysis: Forecasting and Control.

## 🛠️ Metodología Aplicada
El análisis sigue los 9 pasos requeridos en la guía del trabajo aplicado:

1.  **Descripción de la serie:** Contextualización del dataset y su origen.
2.  **Gráfico y análisis exploratorio:** Identificación de tendencia creciente, estacionalidad anual y varianza no constante (efecto multiplicativo).
3.  **Transformación para estabilizar varianza:** Evaluación de transformación logarítmica, raíz cuadrada y Box-Cox. Se selecciona la transformación logarítmica (`lambda ≈ 0`).
4.  **Análisis de Estacionariedad:** Aplicación de pruebas ADF y KPSS. Se aplica **diferenciación regular (d=1)** y **diferenciación estacional (D=1, con m=12)** para lograr estacionariedad.
5.  **Identificación del modelo (ACF/PACF):** Interpretación de las funciones de autocorrelación y autocorrelación parcial sobre la serie transformada y diferenciada.
6.  **Ajuste del modelo:** Selección y ajuste de un modelo **ARIMA(0,1,1)(0,1,1)[12]** (modelo clásico para estos datos), validado con criterios AICc.
7.  **Diagnóstico del modelo:** Análisis de residuos mediante la prueba de Ljung-Box (ruido blanco) y gráficos Q-Q para verificar supuestos.
8.  **Pronósticos:** Generación de predicciones puntuales e intervalos de confianza al 95% para los próximos 4 meses.
9.  **Conclusiones:** Resumen de hallazgos y recomendaciones para el monitoreo futuro.

## 💻 Tecnologías y Librerías Utilizadas
- **Lenguaje:** R
- **Librerías principales:**
  - `ggplot2` (visualización avanzada)
  - `forecast` (modelado ARIMA y pronósticos)
  - `tseries` (pruebas de estacionariedad ADF y KPSS)
  - `lmtest` y `urca` (diagnóstico complementario)

## 📁 Estructura del Repositorio
```bash
.
├── AirPassengers.csv          # Base de datos original
├── codigo_completo.R          # Script completo con el análisis (comentado en español)
├── informe.pdf                # Informe final en PDF con todos los resultados (si aplica)
└── README.md                  # Este archivo