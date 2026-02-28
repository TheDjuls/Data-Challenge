# 🚀 Data Challenge: E-commerce ETL & Analytics Pipeline

¡Bienvenido al desafío técnico para el rol de **Data Engineer / Data Scientist**! Esta prueba tiene como objetivo evaluar tu capacidad para construir un flujo de datos de extremo a extremo, desde la ingesta de fuentes heterogéneas hasta la entrega de insights accionables.

---

## 📋 El Escenario

Una startup de e-commerce internacional te ha proporcionado extractos de sus bases de datos. Los datos están fragmentados y presentan algunos problemas de calidad.

**Tu misión:** Centralizar esta información, limpiarla y generar un reporte que ayude a la dirección a entender el comportamiento de sus clientes.

---

## 🛠️ Requerimientos Técnicos

Para completar este reto, deberás utilizar:

- **Python 3.x** (Pandas, Numpy, etc.)
- **SQL** (SQLite, PostgreSQL o similar)
- **JSON** (Estructuras anidadas)
- **Git/GitHub** (Control de versiones)
- **Visualización** (Power BI, Streamlit, Plotly o Seaborn)

---

## 📂 Estructura del Proyecto

Debes organizar tu repositorio de la siguiente manera:

```
.
├── data/              # Archivos fuente (users_data.json y transactions.csv)
├── scripts/           # Código de procesamiento ETL
├── sql/               # Scripts de creación de tablas y consultas
├── output/            # Dashboard (.pbix) y capturas de pantalla
├── requirements.txt   # Librerías necesarias
└── README.md
```

---

## ⚡ Tareas a Realizar

### 1. Extracción y Transformación (ETL)

**Ingesta:**
- Cargar `users_data.json` y aplanar los campos anidados dentro de `metadata`

**Limpieza:**
- Normalizar formatos de fecha
- Tratar valores nulos en la columna `amount` de transacciones (justifica tu decisión: ¿imputación o eliminación?)
- Asegurar la integridad de los tipos de datos

**Enriquecimiento:**
- Unificar los datasets de usuarios y transacciones

### 2. Persistencia en Base de Datos (SQL)

- Diseñar un modelo relacional sencillo
- Cargar los datos limpios en tablas SQL
- **Consulta Obligatoria:** Redactar un Query que devuelva el Top 3 de usuarios con mayor gasto total y su país de origen

### 3. Análisis y Visualización

Crea un Dashboard o set de gráficas que respondan:

- ¿Cuál es el ingreso total por país?
- ¿Cuál es la categoría de producto más vendida?
- ¿Existe alguna tendencia estacional en las fechas proporcionadas?

---

## 📈 Criterios de Evaluación

- **Arquitectura:** Organización del repositorio y modularidad del código
- **Robustez:** Manejo de errores y casos de borde (ej. nulos, formatos inconsistentes)
- **Documentación:** Claridad en el README sobre cómo ejecutar tu solución
- **Storytelling:** Capacidad de las visualizaciones para contar una historia clara

---

## 📧 Instrucciones de Entrega

1. Sube tu solución a un repositorio público de GitHub o haz un fork de este repositorio
2. Asegúrate de que el código sea reproducible (usa entornos virtuales o especifica versiones)
3. Envía el enlace del repositorio al equipo de reclutamiento antes de la fecha límite
