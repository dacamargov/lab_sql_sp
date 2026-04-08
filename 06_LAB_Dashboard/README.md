<img src="https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/header_genie.png">

# Hands-On LAB 06 - Creando el Dashboard AI/BI

Entrenamiento Hands-on en la plataforma Databricks con enfoque en las funcionalidades de Análisis Exploratorio y Paneles.
</br></br>

## Objetivos del Ejercicio

El objetivo de este laboratorio es montar un Panel, utilizando los datos de acciones de las Big Tech del NASDAQ.</br> 
***Si aún no lo ha hecho, cargue los datos conforme lo descrito en el Lab 02 - LAB_Notebook.***
</br></br>


## Ejercicio 06.01 - Creando el Dashboard

En el Menú Lateral, elija la opción DASHBOARDS:

Haga clic en la opción **CREATE DASHBOARD**

En la pantalla del Dashboard, haga clic en la pestaña **"Data"** para agregar una fuente de datos:

<img src="https://raw.githubusercontent.com/Databricks-BR/lab_sql/main/images/lab05_ai_01.png" style="height: 300px;"></br>

1 - Elija la opción *"Create from SQL"*

2 - Copie la consulta abajo y péguela en el editor (no olvide incluir su base de datos)
``` md
SELECT to_date(`date`, 'MM/dd/yyyy') `nueva_fecha`, * FROM dbacademy.<su_database>.stock_bigtech
```

3 - Haga clic en *"Run"*

<img src="https://github.com/CaduBettanim/lab_sql/blob/main/images/v3_lab05_5.png?raw=true" style="height: 300px;">


Vaya a la pestaña del dashboard *"Untitled page"*.  </br>

En la esquina superior derecha, seleccione el ícono de Genie Code.

En el cuadro de diálogo ingrese la siguiente información:
``` md
gráfico de líneas del valor de cierre por día y por empresa
```

<img src="https://github.com/CaduBettanim/lab_sql/blob/4a4a65496b601a7a959d55569e8b26e8fa415f01/images/v2_lab05_ai_05.png" style="height: 500px;">

</br></br>
Se generó un gráfico como en el ejemplo abajo:
<img src="https://github.com/CaduBettanim/lab_sql/blob/main/images/v3_lab05_1.png?raw=true" width="800px">
</br></br></br>

## Ejercicio 02.03 - Agregando un FILTRO de página

Haga clic en el menú azul desplegable en el ícono de FILTRO.</br>
Elija el atributo (Field): "**company**"
</br></br>
<img src="https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/lab2_06.png" width="850px">
</br></br></br>


## Ejercicio 02.04 - Cambiando el título del panel por una imagen

Cree ahora un nuevo objeto de tipo TEXT. En el cuadro que se creó </br>
inserte el código (markdown) abajo: </br>
</br>

``` sql
![image](https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/header_painel.png)
```

</br></br>
<img src="https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/lab2_07.png" width="700px">
</br></br></br>


Organice el layout del dashboard para que quede con la apariencia de la imagen abajo.</br>
Realice la debida alineación del gráfico en el layout.</br>
Cambie el nombre del Dashboard en la barra superior.</br>
Haga clic en el botón "**Publish**" para publicar el Panel.
</br></br>
<img src="https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/lab2_08.png" width="700px">
</br></br></br>


## Ejercicio 02.05 - Creando un NUEVO contexto de datos con Genie Code

Vamos a crear ahora un nuevo contexto de datos.</br>
Para ello, seleccione nuevamente el ícono de Genie Code, </br>
En el campo de diálogo, copie el texto abajo, pegue (ajuste para su base de datos) y ejecute la instrucción</br>
Haga clic en *"Allow (Permitir)"* si es necesario</br>

``` 
Considerando la siguiente base de datos:
dbacademy.<su_database>.stock_bigtech

Cree un nuevo dataset:
Seleccione el nombre de la empresa, stock,
mínimo valor de cierre, máximo valor de cierre
y porcentaje de variación entre el mínimo y el máximo valor de cierre
de la tabla dbacademy.<su_nombre>.stock_bigtech
agrupando por empresa y stock.
Use la columna company para encontrar el nombre de la empresa
```
Espere a que la ejecución termine 
</br>
</br>
<img src="https://github.com/CaduBettanim/lab_sql/blob/96d89fd92d7e2626f4c364ac0126ef175424b724/images/v2_lab2_09.png" width="700px">
</br></br></br>

Vaya hasta *"Data (Datos)"*
Seleccione el nuevo dataset creado y agregue al resultado la línea de concatenación con el nombre de la acción (STOCK), </br>
con el LINK (URL) de una imagen. </br>

``` sql

SELECT 
  "https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/" || stock || ".png" AS image,
  company,
  stock,
  MIN(close) AS min_close,
  MAX(close) AS max_close,
  ((MAX(close) - MIN(close)) / MIN(close) * 100) AS porcentaje_variacion
FROM dbacademy.<su_database>.stock_bigtech
GROUP BY company, stock;

```
</br>
Al ejecutar la consulta (botón RUN),</br>
el resultado esperado es el mostrado abajo:</br>
<img src="https://raw.githubusercontent.com/Databricks-BR/genie_ai_bi/main/images/lab2_10.png" width="700px">
</br></br></br>

## Ejercicio 02.06 - Agregando un nuevo Gráfico con el nuevo contexto de datos

1. Haga clic en el menú azul desplegable en la posición inferior del panel, </br>
en el botón con el ícono de gráfico </br>
2. En la barra de configuración (lateral derecha del panel),</br>
elija el nombre del Dataset (que vino del Genie Code).</br> 
3. Configure el tipo de Visualización a "Table" (Tabla).</br>
4. En la opción Columns (Columnas) haga clic en el signo "+".
5. Seleccione la opción "Add all (Agregar todos)"

</br></br>
<img src="https://github.com/CaduBettanim/lab_sql/blob/main/images/v4_lab05_2.png?raw=true" width="900px">
</br></br></br>

6. Pase el mouse sobre la columna image y seleccione la flecha hacia abajo.</br>
7. Haga clic en "Style (Estilo)".
8. En "Display Type" seleccione la opción "Image (Imagen)"
9. En "Height (Altura)" escriba el valor 25
</br></br>
<img src="https://github.com/CaduBettanim/lab_sql/blob/main/images/v4_lab05_3.png?raw=true" width="400px">
</br></br></br>

Como resultado esperado, tendremos la figura abajo.</br>
Guarde (Publique) nuevamente el Panel.
</br></br>
<img src="https://github.com/Gabriel-Rangel/lab_sql/blob/main/images/v2_lab05_4.png?raw=true" width="700px">
</br></br></br>




