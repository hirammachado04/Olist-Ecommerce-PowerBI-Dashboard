# 📊 Análisis Integral de E-commerce — Olist (Power BI)

Proyecto de Business Intelligence end-to-end desarrollado en **Power BI** sobre el dataset público de **Olist** (~99.000 pedidos reales en Brasil entre 2016 y 2018). El objetivo del reporte es evaluar el rendimiento comercial, diagnosticar cuellos de botella logísticos y medir el impacto directo de los tiempos de entrega en la satisfacción del cliente.

---

## 🎯 Principales Hallazgos de Negocio

* **Ventas y Crecimiento:** Ingresos totales de **$15,84M** con un ticket medio de **$159,33**, impulsados principalmente por pagos con tarjeta de crédito (**78,34%** de las ventas) y liderados por categorías como *Beleza Saude* y *Relogios Presentes*.
* **Eficiencia Logística:** Cumplimiento global de plazos de entrega (SLA) del **91,89%** y un tiempo promedio de entrega de **12,5 días**, mostrando una optimización operativa en 2018 tras absorber el pico de demanda de finales de 2017.
* **Experiencia del Cliente (CX):** La puntualidad es el factor más determinante en la valoración del usuario: los pedidos entregados a tiempo alcanzan **4,29 / 5 estrellas**, mientras que las entregas con retraso caen a **2,57 / 5 estrellas**.

---

## 🛠️ Arquitectura y Aspectos Técnicos

* **ETL (Power Query):** Limpieza de registros nulos, estandarización de formatos de fecha/hora, configuración regional para precisión decimal en moneda y agrupación de métodos de pago minoritarios.
* **Modelado de Datos:** Esquema en estrella centrado en la tabla de hechos `Orders`, conectada a dimensiones de calendario (`Date`), clientes (`Costumers`), productos (`Products`), vendedores (`Sellers`), pagos y reseñas.
* **DAX:** Medidas dinámicas con `CALCULATE` y `DIVIDE`, propagación de contexto bidireccional mediante `CROSSFILTER` para cruzar categorías de producto con reseñas, y columnas condicionales para evaluación de SLA.

---

## 📸 Vistas del Dashboard y Modelo

### 1. Ventas & Crecimiento
![Ventas y Crecimiento](img/01_ventas.png)

### 2. Eficiencia Logística & Operaciones
![Eficiencia Logística](img/02_logistica.png)

### 3. Satisfacción del Cliente (CX)
![Satisfacción del Cliente](img/03_cx.png)

### 4. Modelo Relacional (Esquema en Estrella)
![Modelo de Datos](img/04_modelo_datos.png)

---

## 📂 Archivos del Repositorio
* **[Descargar archivo fuente de Power BI (.pbix) — Versión v1.0](https://github.com/hirammachado04/Olist-Ecommerce-PowerBI-Dashboard/releases/tag/v1.0)**: Incluye el modelo relacional completo, transformaciones en Power Query, medidas DAX y las 3 páginas del reporte.
