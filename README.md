# Telecom-Analysis
  
# 📱 ConnectaTel - Análisis de Usuarios

## 🎯 Objetivo del proyecto
Analizar el comportamiento de los usuarios de ConnectaTel para identificar patrones de uso, detectar outliers y segmentar a los clientes por edad y nivel de uso, con el fin de proponer estrategias para retener, convertir y hacer crecer la base de clientes.

## 📊 Datasets utilizados
- **user_profile:** Contiene la información de cada usuario.
    - `age`: Edad del usuario
    - `cant_mensajes`: Cantidad de mensajes enviados
    - `cant_llamadas`: Cantidad de llamadas realizadas
    - `cant_minutos_llamada`: Total de minutos en llamadas
    - `grupo_uso`: Segmento creado por nivel de uso (Bajo uso, Uso medio, Alto uso)
    - `grupo_edad`: Segmento creado por edad (Joven, Adulto, Adulto Mayor)

## 🔍 Etapas del análisis realizadas
1.  **Exploración inicial:** Revisión de tipos de datos, valores nulos y duplicados.
2.  **Limpieza de datos:** Tratamiento de valores faltantes y corrección de tipos.
3.  **Análisis descriptivo:** Estadísticas generales con `describe()` y distribuciones.
4.  **Visualización:** Histogramas y boxplots para `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
5.  **Detección de outliers:** Método IQR. Se detectaron outliers en mensajes, llamadas y minutos, pero se decidió mantenerlos porque son usuarios reales de alto consumo.
6.  **Segmentación de clientes:**
        - Por uso: Bajo uso (<5), Uso medio (<10), Alto uso (resto)
        - Por edad: Joven (<30), Adulto (<60), Adulto Mayor (60+)
7.  **Análisis ejecutivo:** Hallazgos y recomendaciones para retener al grupo de Alto uso, convertir a Bajo uso y crecer en el segmento Joven.

## ▶️ Cómo ejecutar el notebook
1. Abre el notebook en Google Colab:
      - Entra a [Google Colab](https://colab.research.google.com/)
      - Pica en **Archivo > Abrir notebook > GitHub**
      - Pega la URL de este repositorio y selecciona el archivo `.ipynb`
2. O descárgalo y ábrelo en Jupyter Notebook / VS Code.
3. Ejecuta las celdas en orden de arriba hacia abajo: `Runtime > Run all`.

### Librerías necesarias
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
