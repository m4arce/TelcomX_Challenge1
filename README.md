# 📊 Telecom X - Análisis de Evasión de Clientes (Churn)

## 🚀 Descripción del Proyecto
Este proyecto corresponde al **Challenge 1 de Data Science LATAM**, cuyo objetivo es analizar la **evasión de clientes (churn)** en la empresa ficticia **Telecom X**.  

La empresa enfrenta una alta tasa de cancelaciones y necesita comprender los factores que influyen en la pérdida de clientes para tomar decisiones estratégicas.  

El análisis se desarrolló en **Google Colab (Python)** aplicando un flujo **ETL → Análisis Exploratorio (EDA) → Visualización → Conclusiones**, con el fin de sentar las bases para un futuro modelo predictivo de churn.

---

## 📂 Datos Utilizados
Los datos provienen de un archivo JSON alojado en GitHub y fueron importados directamente desde la API:

- **Fuente de datos:** [TelecomX_Data.json](https://github.com/ingridcristh/challenge2-data-science-LATAM/blob/main/TelecomX_Data.json)  
- **Formato:** JSON con estructuras anidadas y arrays dentro de columnas  
- **Variables incluidas:**  
  - Datos demográficos de clientes  
  - Tipo de contrato y servicios contratados  
  - Métodos de pago y facturación  
  - Estado de churn (evasión de clientes)

---

## ⚙️ Tecnologías y Librerías
- **Lenguaje:** Python 3  
- **Entorno:** Google Colab  
- **Principales librerías:**
  - `pandas` → manipulación y limpieza de datos  
  - `numpy` → operaciones numéricas  
  - `matplotlib` & `seaborn` → visualizaciones  
  - `json` → lectura de datos anidados  

---

## 🔄 Flujo del Proyecto (ETL + EDA)

1. **Extracción (Extract)**  
   - Lectura directa del JSON desde GitHub.  
   - Conversión a DataFrame de Pandas.  
   - Normalización de columnas con arrays/listas.  

2. **Transformación (Transform)**  
   - Manejo de valores nulos y duplicados.  
   - Ajuste de formatos (numéricos, categóricos, fechas).  
   - Creación de la columna `Cuentas_Diarias` a partir de la facturación mensual.  
   - Estandarización de variables (ej: Sí/No → 1/0).  

3. **Carga (Load)**  
   - Dataset preparado para análisis exploratorio y modelado.  

4. **Análisis Exploratorio de Datos (EDA)**  
   - Estadísticas descriptivas.  
   - Distribución de churn en la población.  
   - Recuento de churn según variables categóricas (género, contrato, método de pago, etc).  
   - Relación de churn con variables numéricas (tiempo de contrato, total gastado, cuentas diarias).  
   - Gráficos de barras, boxplots y distribuciones.  

5. **Conclusiones e Insights**  
   - Identificación de perfiles con mayor riesgo de churn.  
   - Relación entre tipo de contrato/método de pago y la evasión.  
   - Hallazgos clave para estrategias de retención.  

---

## 📊 Resultados y Conclusiones
- Los clientes con **contratos mensuales** presentan mayor evasión.  
- Métodos de pago **electrónicos** tienden a retener más clientes que pagos manuales.  
- Un **mayor gasto acumulado** y mayor tiempo de permanencia reducen la probabilidad de churn.  
- Variables demográficas (edad, género) tienen menor peso comparadas con factores contractuales y de servicio.  

Estos insights permiten diseñar **estrategias de retención focalizadas**, como incentivos para contratos de largo plazo o mejoras en el servicio para clientes con facturación baja.

---

## 🧩 Estructura del Repositorio
```text
TelcomX_Challenge1/
├── TelecomX_Churn_Final.ipynb   # Notebook principal con ETL + EDA
└── README.md                    # Documentación del proyecto
```
---

## 👩‍💻 Autora
**Marcela Arce**  


📍 Chile  
🔗 [Repositorio GitHub](https://github.com/m4arce/TelcomX_Challenge1)

---
