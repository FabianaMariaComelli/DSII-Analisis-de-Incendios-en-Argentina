# 🔥 Análisis Integral de Incendios Utilizando Datos de NASA FIRMS

## 📌 Descripción del Proyecto
Este proyecto analiza **1.15 millones de registros de incendios activos** obtenidos de la plataforma **NASA FIRMS (Fire Information for Resource Management System)**.  
Se aplicaron técnicas de **preprocesamiento, análisis exploratorio y modelos de machine learning** para identificar patrones, perfiles de incendios y posibles anomalías.

## 📂 Archivos en este repositorio
- **Entrega Final.ipynb** → Notebook principal con todo el análisis, preprocesamiento, EDA y modelos aplicados (Random Forest, XGBoost y KMeans).
- **Análisis Integral de Incendios Utilizando Datos de NASA.pptx** → Presentación ejecutiva con resultados, conclusiones y visualizaciones.

## 📊 Fuentes de Datos
Los datos fueron descargados desde **NASA FIRMS**, incluyendo:
- MODIS (Terra y Aqua)
- VIIRS (Suomi NPP, NOAA-20 y NOAA-21)

## 🔎 Metodología
1. **Preprocesamiento de datos**
   - Limpieza y unificación de datasets MODIS y VIIRS.
   - Escalado de variables numéricas.
   - Codificación *One-Hot* de variables categóricas.

2. **Análisis Exploratorio (EDA)**
   - Distribución de variables de intensidad (brightness, bright_t31).
   - Patrones temporales (hora del día, estación, mes).
   - Mapas de calor y boxplots por categorías.

3. **Modelos aplicados**
   - 🌳 Random Forest → predicción de `type`.
   - ⚡ XGBoost → comparación de performance.
   - 📈 KMeans → agrupamiento en 4 clusters de incendios.

4. **Resultados principales**
   - **Cluster 0 y 3**: incendios típicos, vespertinos, intensos, mayormente *Type 0*.
   - **Cluster 1**: nocturnos, heterogéneos, “contenedor de anomalías” (Types 2 y 3).
   - **Cluster 2**: incendios moderados, mezcla de tipos.

## ✅ Conclusiones
- Existen **patrones claros** según hora y estación del año.
- Los incendios más típicos (Clusters 0 y 3) coinciden con las condiciones más comunes de propagación.
- El **Cluster 1** concentra casos atípicos, útiles para alertas tempranas.
- Este enfoque permite fortalecer la **gestión y mitigación de riesgos** frente a incendios forestales.

---

👩‍💻 *Proyecto desarrollado como parte de análisis de datos aplicados a la gestión de riesgos ambientales.*
