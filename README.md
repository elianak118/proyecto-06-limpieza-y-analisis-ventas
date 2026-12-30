# Proyecto 06 | Limpieza y análisis de datos de ventas

## Descripción del proyecto

Este proyecto desarrolla un proceso integral de análisis de datos comerciales y financieros, desde la exploración y limpieza de una base de datos hasta la generación de indicadores mediante consultas SQL.

Se trabajó con una base de datos ficticia de ventas, utilizando Python para preparar y validar la información, y MySQL para analizar el comportamiento comercial y financiero del negocio.

## Objetivo

Transformar datos originales en información estructurada y confiable que permita identificar tendencias de ventas, evaluar el desempeño comercial, analizar la rentabilidad y generar información útil para la toma de decisiones.

## Herramientas y tecnologías

- **Python:** exploración, limpieza y preparación de datos.
- **Pandas:** manipulación y transformación de información.
- **Google Colab:** entorno de desarrollo para Python.
- **MySQL:** consultas y análisis de datos.
- **phpMyAdmin:** administración y consulta de la base de datos.
- **GitHub:** documentación y presentación del proyecto.

## Desarrollo del proyecto

### 1. Datos originales

Se partió de una base de datos de ventas con 1.470 registros y 14 columnas.

Se realizó una exploración inicial para identificar duplicados, valores faltantes, inconsistencias y problemas en los tipos de datos.

### 2. Limpieza y preparación con Python

Se utilizó Python y Pandas para:

- Identificar y tratar registros duplicados.
- Revisar valores faltantes.
- Estandarizar nombres de sedes, categorías y medios de pago.
- Corregir tipos de datos.
- Validar cantidades y campos financieros.

**Resultado:** base preparada con 1.450 registros y 1.450 identificadores únicos.

Archivo de trabajo: `limpieza_ventas.ipynb`.

Documentación: `README_limpieza.md`.

### 3. Análisis comercial y financiero con SQL

Se utilizó MySQL para desarrollar ocho consultas orientadas al análisis del negocio:

1. Ventas totales por asesor.
2. Ventas totales por categoría.
3. Ticket promedio por asesor.
4. Top 10 ventas de mayor valor.
5. Ventas totales por sede.
6. Ventas por medio de pago.
7. Utilidad y margen por categoría.
8. Indicadores generales del negocio.

Documentación y resultados: `README_sql.md` y capturas de las consultas ejecutadas.

## Principales resultados

| Indicador | Resultado |
|---|---:|
| Registros analizados | 1.450 |
| Unidades vendidas | 2.525 |
| Ventas totales | $2.083.341.470 |
| Costos totales | $1.554.858.225,06 |
| Utilidad total reportada | $528.483.248,16 |
| Ticket promedio | $1.436.787,22 |
| Margen de utilidad reportado | 25,37 % |

## Hallazgos del análisis

- **Desempeño comercial:** Santiago Díaz registró las mayores ventas, con $391.737.430.
- **Rentabilidad:** Computadores presentó la mayor utilidad, con $274.739.729,96.
- **Margen:** Almacenamiento obtuvo el mayor margen, con 26,61 %.
- **Desempeño por sede:** Norte registró las mayores ventas, con $765.414.960.
- **Medios de pago:** Transferencia presentó los mayores ingresos, con $458.100.130.

## Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `archivo_original` | Base de datos original. |
| `archivo_limpio` | Base de datos después de la limpieza. |
| `limpieza_ventas.ipynb` | Código y resultados del proceso en Python. |
| `README_limpieza.md` | Documentación de la limpieza. |
| `consultas_sql` | Evidencias de las consultas SQL. |
| `README_sql.md` | Documentación del análisis SQL. |

## Conclusión

Este proyecto permitió desarrollar un flujo de trabajo de análisis de datos, integrando exploración, limpieza, transformación, validación y consultas SQL.

El proceso permitió preparar una base de datos para el análisis y obtener indicadores comerciales y financieros que facilitan la interpretación del comportamiento del negocio.

## Nota

Los datos utilizados son ficticios y fueron creados exclusivamente con fines educativos y demostrativos.
