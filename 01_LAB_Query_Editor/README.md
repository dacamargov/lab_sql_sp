
<img src="https://raw.githubusercontent.com/Databricks-BR/lab_sql/main/images/header_handson_sql.png">

# Hands-On LAB 01 - Explorando el Editor de Consultas

Entrenamiento Hands-on en la plataforma Databricks con enfoque en las funcionalidades de Analytics (SQL, Query, DataViz, Genie).


## Objetivos del Ejercicio

El objetivo de este laboratorio es conocer las funcionalidades de consulta (_Query_) de la plataforma Databricks, utilizando el lenguaje SQL (y las interfaces visuales), explorando los potenciales Analíticos. </br>
</br>
Los ejercicios deberán ejecutarse en la opción del Menú lateral "**SQL Editor**".

<img src="https://github.com/CaduBettanim/lab_sql/blob/2fcf6023d5922037e7b70bc866419fff55a92f6e/images/v3_lab01_1.png?raw=true">


</br></br></br>
## Sesión 01:  Estructura TABLAS, DATABASE y CATÁLOGOS

<img src="https://raw.githubusercontent.com/Databricks-BR/lab_sql/main/images/lab01_uc.png">


| Tópico | Comando |
| -- | -- |
| **Catálogo** | CREATE CATALOG <nombre_catalogo> |
| **Schema** | CREATE DATABASE IF NOT EXISTS <nombre_catalogo>.<nombre_database>; |
| **Tabla** | CREATE OR REPLACE TABLE  <nombre_catalogo>.<nombre_database>.<nombre_tabla>; |
| **View** |  CREATE OR REPLACE VIEW  <nombre_catalogo>.<nombre_database>.<nombre_tabla> AS ...; |

#### Referencia:
* [Databricks Help - DDL Syntax](https://docs.databricks.com/sql/language-manual/sql-ref-syntax-ddl-create-table.html)

## Ejercicio 01.01 - Creación del catálogo y database

``` sql
--GRANT CREATE CATALOG ON METASTORE TO `account users`;
--CREATE CATALOG IF NOT EXISTS dbacademy;
USE CATALOG dbacademy;

CREATE DATABASE IF NOT EXISTS <su_usuario>;
USE <su_usuario>;
```

## Ejercicio 01.02 - Creación de la Tabla
1. En la primera consulta del laboratorio realizamos la creación del catálogo y database y utilizamos la cláusula *USE*, pero ésta solo persiste en tiempo de ejecución;
2. Debemos siempre asignar el nombre del catálogo y database antes del nombre de la tabla separado por "." (catalogo.<su_usuario>.tipo_empresa)</br>
o podemos especificar el catálogo y database que queremos usar en el propio editor conforme la imagen abajo:
</br></br>
<img src="https://github.com/CaduBettanim/lab_sql/blob/4af0ea650f77b5feb29dcccca0c0bb5da6850d0a/images/v3_lab01_setcatalago.png?raw=true">
</br></br>

3. Cree la siguiente tabla:

``` sql
CREATE OR REPLACE TABLE tipo_empresa 
  ( id_naturaleza_juridica    INT     COMMENT "codigo del tipo de empresa",
    sig_naturaleza_juridica   STRING  COMMENT "sigla que representa la naturaleza juridica de la empresa",
    desc_naturaleza_juridica  STRING  COMMENT "descripcion de la naturaleza juridica" )
COMMENT "Tabla auxiliar del tipo de naturaleza juridica de las empresas";
```
</br>

 ## Ejercicio 01.03 - Insertando datos en la Tabla mediante SQL INSERT

 ``` sql
 INSERT INTO tipo_empresa VALUES (1, "MEI", "Microemprendedor Individual") ;
 INSERT INTO tipo_empresa VALUES (2, "EI", "Empresario Individual") ;
 INSERT INTO tipo_empresa VALUES (3, "SLU", "Sociedad Limitada Unipersonal") ;
 INSERT INTO tipo_empresa VALUES (4, "LTDA", "Sociedad Empresarial Limitada") ;
 INSERT INTO tipo_empresa VALUES (5, "SS", "Sociedad Simple") ;
 INSERT INTO tipo_empresa VALUES (6, "S/A", "Sociedad Anónima") ;
 INSERT INTO tipo_empresa VALUES (7, "NULL", "NULL") ;
```

 ## Ejercicio 01.04 - Verificando el contenido de la TABLA

 ``` sql
SELECT * 
FROM tipo_empresa 
ORDER BY id_naturaleza_juridica;
```

 ## Ejercicio 01.05 - Modificando el contenido de la TABLA

 ``` sql
UPDATE tipo_empresa  
SET desc_naturaleza_juridica = "OTROS" 
WHERE id_naturaleza_juridica = 7;
```

``` sql
SELECT * 
FROM tipo_empresa
WHERE id_naturaleza_juridica = 7;
```

``` sql
DELETE 
FROM tipo_empresa 
WHERE id_naturaleza_juridica = 7;
```

``` sql
SELECT * FROM tipo_empresa;
```

## Ejercicio 01.06 - Liquid Clustering
Liquid clustering sustituye el particionamiento de tablas y ZORDER para simplificar las decisiones de disposición de datos y optimizar el rendimiento de las consultas. Ofrece la flexibilidad de redefinir la clave de clustering sin reescribir los datos existentes, permitiendo que la disposición de datos evolucione junto con las necesidades analíticas a lo largo del tiempo.

¿Cuándo aplicar liquid clustering?
* Tablas normalmente filtradas por columnas de alta cardinalidad.</br>
* Tablas con gran distorsión en la distribución de datos.</br>
* Tablas que crecen rápidamente y requieren mantenimiento y acciones de ajuste.</br>
* Tablas con requisitos de escritura concurrente.</br>
* Tablas con patrones de acceso que cambian con el tiempo.</br>
* Tablas donde una clave de partición típica podría dejar la tabla con demasiadas o muy pocas particiones.</br>

La sintaxis para habilitar esta funcionalidad en una tabla ya creada es: </br>
<span style="color:red"> **NO EJECUTAR** </span>
```sql
ALTER TABLE <nombre_tabla>
CLUSTER BY (<columnas_clustering>)
```
Además, podemos dejar que la propia Plataforma de datos inteligente de Databricks defina cuáles son las mejores columnas de nuestra tabla para ser definidas como *clustering*.</br>
<span style="color:green"> **VAMOS A EJECUTAR ESTE EJEMPLO** </span>
```sql
-- captura informaciones antes de activar el recurso
DESC EXTENDED tipo_empresa;

ALTER TABLE tipo_empresa
CLUSTER BY AUTO;

-- captura informaciones después de activar el recurso
DESC EXTENDED tipo_empresa;
```
#### Referencias:
* [Databricks Liquid Clustering](https://docs.databricks.com/aws/pt/delta/clustering)
* [BLOG - Announcing Automatic Liquid Clustering](https://www.databricks.com/blog/announcing-automatic-liquid-clustering)

## Ejercicio 01.07 - Visualizando el Historial de Actualizaciones de la tabla

 ``` sql
DESCRIBE HISTORY tipo_empresa ;
```

## Ejercicio 01.08 - Visualizando el contenido de la tabla en la versión anterior (TIME TRAVEL)

 ``` sql
SELECT * FROM tipo_empresa VERSION AS OF 7;
```

## Ejercicio 01.09 - RESTAURANDO el contenido de la tabla a la versión anterior (TIME TRAVEL)

 ``` sql
RESTORE TABLE tipo_empresa TO VERSION AS OF 7;
```

## Ejercicio 01.10 - Visualizando las propiedades de la Tabla

 ``` sql
DESCRIBE DETAIL tipo_empresa ;
```

## Ejercicio 01.11 - Visualizando las informaciones DETALLADAS de la Tabla

 ``` sql
DESCRIBE TABLE EXTENDED tipo_empresa;
```
