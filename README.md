# Puntualidad y satisfacción en comercio electrónico

Proyecto integrador del módulo Preparación, Recopilación y Análisis Exploratorio de Datos · MIADAS, 2.ª versión · UMSA. Docente M.Sc. Marcelo Pinto Macedo.

## Grupo 5

- Katherine Deina Nina Alejo
- Carlos Pacha Córdova
- Gabriel Marcelo Alejo Nina

## Pregunta de negocio

¿Qué proporción de pedidos completados supera su plazo estimado, cómo cambia su calificación y qué métodos de envío o almacenes ameritan una revisión operativa?

Se define retraso como días reales mayores que días estimados. El denominador incluye pedidos completados con ambos plazos válidos. Los datos son sintéticos y abarcan del 1 de enero de 2021 al 31 de diciembre de 2025.

## Origen y archivos

La fuente es el [E-Commerce Sales Analytics Dataset de Kaggle](https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics). La copia del [repositorio del Grupo 5](https://github.com/KatherineNina/miadas-grupo5-proyecto) está en `E-Commerce/`. Los archivos de pedidos e ítems están comprimidos en GitHub.

| Archivo de origen | Filas | Uso |
|---|---:|---|
| `ecommerce_sales_customer_analytics_150k.csv` | 138.116 | Pedidos, plazos, calificación y dimensiones logísticas |
| `customer_master.csv` | 25.000 | Validación de clientes y país |
| `order_items.csv` | 397.569 | Detalle de líneas y conciliación con pedidos |
| `product_catalog.csv` | 1.175 | Claves y categorías de producto |
| `dataset_statistics.csv` | 1 | Contraste de estadísticas publicadas con los archivos de detalle |

## Contenido de la entrega

- [Notebook final](final_Proyecto_Integrador_MIADAS_Gfive.ipynb) con recopilación, muestreo, integración, limpieza, EDA, transformación, evaluación de calidad y conclusiones.
- [Avance 1](Grupo5_Avance1.ipynb) con el trabajo inicial de tipos, escalas, muestreo e integración.
- `Presentacion_Grupo5.pdf` para Moodle, con ocho diapositivas.
- `Reporte_de_Calidad_Grupo5.pdf` para Moodle, con evidencia ISO/IEC 25012 y registro de decisiones.

## Reproducción

Instalar las dependencias en un entorno Python 3 y abrir el notebook final con Jupyter.

```bash
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
python -m jupyterlab
```

En Jupyter, reiniciar el kernel y ejecutar todas las celdas. El notebook puede leer los CSV locales de `E-Commerce/` o el ZIP de Kaggle llamado `e-commerce-sales-and-customer-analytics.zip`. Busca ambos en la carpeta de ejecución y en su carpeta superior. Si el conjunto local está incompleto, descarga los cinco archivos de una revisión fija de GitHub y dispone del ZIP oficial de Kaggle como contingencia. El registro de linaje muestra el origen y el SHA-256 de los archivos utilizados.

La sección 1.1 documenta la prioridad entre descarga directa, API y scraping. También incluye una consulta REST de metadatos del repositorio y transforma la respuesta JSON en una tabla de procedencia.

## Resultados principales

- **14,87 %** de pedidos tardíos entre 113.559 pedidos completados con plazos válidos.
- Mediana de calificación de **3,2** en pedidos tardíos y **3,8** en pedidos en plazo o anticipados.
- **11.226** pedidos con diferencias de venta neta frente al agregado de ítems. Los importes se conservan en su granularidad y moneda de origen.

## Reparto sugerido de la exposición

| Tiempo | Diapositivas | Integrante | Qué explicar |
|---|---|---|---|
| 0:00–3:00 | 1–3 | Katherine Deina Nina Alejo | Presentar la pregunta, definir el denominador, explicar el origen y las claves de los CSV, y resumir las decisiones de limpieza. |
| 3:00–6:30 | 4–6 | Carlos Pacha Córdova | Interpretar la caída en la calificación, comparar tasas y volúmenes por método y explicar por qué el ejemplo de normalización usa USD. |
| 6:30–10:00 | 7–8 | Gabriel Marcelo Alejo Nina | Explicar la evidencia de calidad, distinguir el alcance del análisis logístico y proponer cómo validar el piloto de alertas. |

En los cinco minutos de preguntas, explicar por qué se usan solo completados para logística, cómo se preserva el nivel pedido frente al nivel ítem y qué evidencia nueva haría falta para validar el piloto.
