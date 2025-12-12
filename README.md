# SIMCE: Análisis de Resultados por Nivel Socioeconómico (GSE) y Dependencia

Este proyecto de Jupyter Notebook (`dimce.ipynb`) permite cargar y visualizar de forma interactiva los resultados del SIMCE (Sistema de Medición de la Calidad de la Educación) para 4° Básico y 2° Medio. El análisis se enfoca en la dispersión de puntajes por Grupo Socioeconómico (GSE) y Dependencia Administrativa.

---

### Estructura del Proyecto

Para la correcta ejecución del análisis, asegúrate de que todos los archivos se encuentren en la misma carpeta:

| Archivo | Tipo | Descripción |
| :--- | :--- | :--- |
| `dimce.ipynb` | Jupyter Notebook | Script principal con el código de carga, procesamiento (`preparar_df`) y visualización interactiva (`plot_matriz`). |
| `data_simce4b.xlsx` | Datos (Excel) | Archivo de datos históricos del SIMCE para **4° Básico**. Se espera que contenga múltiples hojas (una por año). |
| `data_simce2m.xlsx` | Datos (Excel) | Archivo de datos históricos del SIMCE para **2° Medio**. Se espera que contenga múltiples hojas (una por año). |

### Requisitos e Instalación

Para ejecutar el notebook, necesitas tener instalado Python y las siguientes librerías:

```bash
pip install pandas openpyxl ipywidgets plotly
