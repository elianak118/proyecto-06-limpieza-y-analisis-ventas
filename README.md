Proyecto 06 | Limpieza y análisis de datos de ventas

Descripción del proyecto

Este proyecto desarrolla un proceso de limpieza, preparación, validación y análisis de datos comerciales y financieros utilizando Python y SQL.

Se trabajó con una base de datos ficticia de ventas de un negocio con tres sedes, con el propósito de transformar los datos originales en información útil para el análisis y la toma de decisiones.

Objetivo

Aplicar técnicas de limpieza y análisis de datos para evaluar el comportamiento de las ventas, la rentabilidad, el desempeño de los asesores y los resultados de las diferentes sedes y categorías.

Herramientas utilizadas
Python: lenguaje de programación.
Pandas: exploración, transformación y limpieza de datos.
Google Colab: entorno de desarrollo para el proceso de limpieza.
Excel: revisión y almacenamiento de datos.
MySQL: gestión y consulta de la base de datos.
SQL: análisis comercial y financiero.
Desarrollo del proyecto
El proyecto se desarrolló en tres etapas:

1. Limpieza y preparación de datos con Python
Se cargó y exploró el archivo original en Google Colab. Durante esta etapa se realizaron actividades como:
Inspección de filas, columnas y tipos de datos.
Identificación de registros duplicados e identificadores repetidos.
Depuración de registros.
Estandarización de categorías, sedes y otros campos.
Revisión de valores faltantes.
Validación de cantidades y campos financieros.
Exportación de la base de datos limpia.
Resultado: se pasó de 1.470 registros originales a una base depurada de 1.450 registros, con identificadores únicos.

2. Importación y validación en MySQL
La base depurada se importó a MySQL mediante phpMyAdmin.
Se realizaron comprobaciones de:
Estructura y tipos de datos.
Integridad de los identificadores.
Registros y campos vacíos.
Consistencia de ventas, costos y utilidades.
También se revisaron y corrigieron inconsistencias financieras detectadas durante la validación.

3. Análisis de datos mediante SQL
Se desarrollaron ocho consultas para responder preguntas comerciales y financieras:
Ventas totales por asesor.
Ventas totales por categoría.
Ticket promedio por asesor.
Las 10 ventas de mayor valor.
Ventas totales por sede.
Ventas por medio de pago.
Utilidad y margen por categoría.
Indicadores generales del negocio.

Principales resultados
1.450 transacciones analizadas.
2.525 unidades vendidas.
Identificación de los asesores con mayor volumen de ventas.
Identificación de las categorías con mayor utilidad.
Comparación del desempeño comercial de las tres sedes.
Análisis de los medios de pago y del ticket promedio.
Evaluación de la rentabilidad por categoría.

Conclusión
El proyecto permitió desarrollar un flujo de trabajo completo de análisis de datos, desde la exploración y limpieza con Python hasta la validación y consulta de información en MySQL.
Los resultados permiten identificar patrones comerciales, evaluar la rentabilidad y reconocer oportunidades de mejora que pueden apoyar la toma de decisiones gerenciales.


Nota
Los datos utilizados en este proyecto son ficticios y fueron creados con fines educativos y demostrativos.
