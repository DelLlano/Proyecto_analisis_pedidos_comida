# Proyecto_analisis_pedidos_comida
Análisis de los factores que influyen en la disminución de pedidos de comida en linea
# Análisis de los factores en la disminución de pedidos de comida en línea

Proyecto final de Introducción a la Ciencia de Datos, Universidad Veracruzana.
Docente: Dra. Cecilia Cruz López.

## Objetivo
Analizar el perfil de los clientes de una empresa de entrega de comida en línea e identificar los factores relacionados con que dejen de hacer pedidos. Cerca de una cuarta parte de los clientes (23.86 %) abandona el servicio.

## Datos
Se utilizó la base pública [Online Food Dataset](https://www.kaggle.com/datasets/sudarshan24byte/online-food-dataset) de Kaggle, con 388 registros de consumidores de Bangalore, India. Después de eliminar 103 registros duplicados, la muestra quedó con 285 clientes únicos: 217 que siguen pidiendo y 68 que dejan de pedir.

Variables analizadas: edad, tamaño familiar, género, estado civil, ocupación, ingreso mensual, nivel de estudios, tipo de cliente, comentarios (feedback) y continuidad de los pedidos (variable objetivo).

## Metodología
1. Limpieza de datos: revisión de valores vacíos, eliminación de duplicados y de columnas que no pertenecen al perfil del cliente.
2. Análisis descriptivo: tablas de resumen, promedios, medianas y gráficos para conocer a los clientes.
3. Comparación entre quienes dejan de pedir y quienes continúan, con tablas por grupo, diagramas de caja y porcentajes por categoría.
4. Pruebas de hipótesis con 95 % de confianza: t de Welch (edad), U de Mann-Whitney (tamaño familiar) y Chi-cuadrada (variables cualitativas).

## Herramientas
Python, pandas, NumPy, Matplotlib y SciPy.

## Resultados
- El cliente típico es un adulto joven de 24 a 25 años, soltero, estudiante, sin ingresos propios y con una opinión positiva del servicio.
- Quienes dejan de pedir son un poco mayores (25.90 años en promedio frente a 24.29).
- Los comentarios negativos son el factor más fuerte: 72.22 % de los clientes con comentarios negativos deja de pedir, frente a 12.55 % de quienes dieron comentarios positivos.
- El abandono también es mayor entre personas casadas, empleados, trabajadores independientes y con ingresos medios o altos.
- Edad, estado civil, ocupación, ingreso mensual y comentarios tienen relación con la continuidad de los pedidos. Tamaño familiar, género y tipo de cliente no mostraron relación.
- Limitación: los datos vienen de una sola ciudad y las pruebas muestran relaciones, no causas directas.

## Autores
- Acosta Alcudia Rachel Elidé
- Del Llano Viveros Azura Lizeth
- Franco Villa Zuriko
- Grajeda Alarcón Emiliano
- Ortiz Ortiz Angela Yuridiana
