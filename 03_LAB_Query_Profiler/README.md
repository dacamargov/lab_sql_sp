
<img src="https://raw.githubusercontent.com/Databricks-BR/lab_sql/main/images/header_handson_sql.png">

# Hands-On LAB 03 - Explorando el Query Profiler 

Entrenamiento Hands-on en la plataforma Databricks con enfoque en las funcionalidades de Analytics (SQL, Query, DataViz, Genie).


## Objetivos del Ejercicio

El objetivo de este laboratorio es explorar las funcionalidades de plan de ejecución de las consultas (Query Profiler). Sabiendo identificar los cuellos de botella y oportunidades de mejora de rendimiento. </br>
</br>


<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/modelagem.png?raw=true">

Vamos a utilizar el "Editor SQL".

## Ejercicio 03.01 - Creación de la Query

``` sql
CREATE OR REPLACE TABLE tabla_grande AS
SELECT 
  ve.id_tienda AS id_tienda,
  lo.cod AS codigo_tienda,
  lo.minorista AS minorista,
  lo.xpto AS nombre_tienda,
  lo.tipo AS tipo_tienda,
  lo.codigo_postal AS codigo_postal,
  lo.lat_long AS lat_long,
  ve.id_producto AS id_producto,
  me.nombre_medicamento AS nombre_medicamento,
  me.categoria_regulatoria AS categoria_regulatoria,
  me.numero_registro_producto AS numero_registro_producto,
  me.fecha_vencimiento_registro AS fecha_vencimiento_registro,
  me.numero_proceso AS numero_proceso,
  me.clase_terapeutica AS clase_terapeutica,
  me.cod_empresa AS cod_empresa,
  me.empresa_titular_registro AS empresa_titular_registro,
  me.principio_activo AS principio_activo,
  es.id_inventario AS id_inventario,
  es.fecha_inventario AS fecha_inventario,
  es.inventario AS cantidad_inventario,
  ve.id_venta AS id_venta,
  ve.dt_venta AS fecha_venta,
  ve.qt_venta AS cantidad_venta,
  ve.vl_venta AS vl_venta
FROM ventas ve
LEFT JOIN dim_tienda lo
  ON ve.id_tienda = lo.cod
LEFT JOIN dim_medicamento me
  ON ve.id_producto = me.id_producto
LEFT JOIN inventario es
  ON me.id_producto = es.id_producto

```

## Ejercicio 03.02 - Visualizando el Historial de ejecución de las Consultas


En el Menú, elija la opción "Query History"

<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab03_1.png?raw=true" style="height: 300px;">

Filtre las Consultas (por ejemplo, seleccione sus propias Queries):

<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab03_2.png?raw=true">

## Ejercicio 03.03 - Analizando el Query Profiler

<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab03_3.png?raw=true" style="height: 400px;">


## Ejercicio 03.04 - Analizando el Plan de Ejecución

<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab03_4.png?raw=true" style="height: 300px;">

<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab03_5.png?raw=true">


