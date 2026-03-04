# RetailFlow Databricks: End-to-End Spark & Medallion Architecture

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/499427c8-fe89-43b1-99aa-8b3e9ea44549" />

## Overview / Resumen

**EN:** This project implements a scalable data pipeline using the **Medallion Architecture** on **Databricks**. The goal is to transform raw E-commerce transactional data into high-value business KPIs, leveraging **PySpark** for big data processing and **Unity Catalog** for modern data governance.

**ES:** Este proyecto implementa un pipeline de datos escalable utilizando la **Arquitectura Medallón** en **Databricks**. El objetivo es transformar datos transaccionales de E-commerce en KPIs de negocio de alto valor, aprovechando **PySpark** para el procesamiento masivo y **Unity Catalog** para una gobernanza de datos moderna.

---

## Tech Stack / Tecnologías

* **Platform / Plataforma:** Databricks (Unity Catalog Enabled).
* **Engine / Motor:** Apache Spark 3.5+ (PySpark).
* **Storage / Almacenamiento:** Delta Lake & Unity Catalog Volumes.
* **Languages / Lenguajes:** Python (PySpark), SQL.
* **Governance / Gobernanza:** Unity Catalog (Volumes & Schemas).

---

## Project Structure / Estructura del Proyecto

El pipeline se divide en notebooks modulares para asegurar la mantenibilidad y escalabilidad del código:

* **`00_Setup_Data`**: Generación de datos sintéticos y configuración del entorno en el Catálogo.
* **`01_Bronze_Layer`**: Ingesta de datos crudos (CSV) hacia tablas **Delta**, preservando la integridad original y añadiendo metadatos de auditoría.
* **`02_Silver_Layer`**: Limpieza, deduplicación, manejo de nulos y tipado estricto de datos (Capa de Calidad).
* **`03_Gold_Layer`**: Agregaciones de negocio y creación de tablas de KPIs listas para consumo analítico.

---

## Key Features / Características Clave

* **Data Quality:** Implementación de tipado estricto y manejo de nulos en la capa Silver para asegurar reportes precisos.
* **ACID Transactions:** Uso de **Delta Lake** para garantizar la consistencia de los datos y permitir el "Time Travel" (auditoría de versiones).
* **Scalability:** Arquitectura diseñada para manejar volúmenes masivos de datos aprovechando el procesamiento distribuido de Spark.
* **Governance:** Integración total con **Unity Catalog Volumes** para una gestión de archivos segura siguiendo estándares de industria de 2026.

---

## How to use / Cómo usar

1. Clonar este repositorio en tu espacio de trabajo de Databricks mediante **Git Folders**.
2. Asegurarse de tener un cluster activo con **Databricks Runtime 14.3 LTS** o superior.
3. Ejecutar los notebooks en orden numérico para procesar el pipeline completo.

---

## Business Insights / Resultados de Negocio



* **Total Revenue per Category:** Identificación de los productos más rentables.
* **Daily Performance Trends:** Monitoreo de la salud del negocio en tiempo real.

<img width="661" height="196" alt="image" src="https://github.com/user-attachments/assets/f7bcc0a9-9572-4fe6-98b5-487b0227595d" />
