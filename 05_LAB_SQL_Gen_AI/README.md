<img src="https://raw.githubusercontent.com/Databricks-BR/lab_sql/main/images/header_handson_sql.png">

# Hands-On LAB 07 - Funcionalidades de IA Generativa en SQL

Entrenamiento Hands-on en la plataforma Databricks con enfoque en las funcionalidades de Analytics (SQL, Query, Dask, DataViz, SQL end-point).


## Ejercicio 07.01 - Sobre las Funcionalidades:


Una forma de aplicar los modelos de IA Generativa es utilizar las Databricks AI SQL Functions.

Éstas permiten el uso de SQL, un lenguaje ampliamente utilizado por analistas de datos y de negocio, para ejecutar un LLM sobre nuestras bases de datos corporativas. Con esto, también podemos crear nuevas tablas con la información extraída para ser utilizada en nuestros análisis más fácilmente.

Existen funciones nativas para ejecutar tareas predefinidas o enviar cualquier instrucción deseada para ser ejecutada. A continuación las descripciones:



| Gen AI SQL Function | Descripción |
| -- | -- |
| [ai_analyze_sentiment](https://docs.databricks.com/pt/sql/language-manual/functions/ai_analyze_sentiment.html) | Análisis de Sentimiento |
| [ai_classify](https://docs.databricks.com/pt/sql/language-manual/functions/ai_classify.html) | Clasificación de Texto |
| [ai_extract](https://docs.databricks.com/pt/sql/language-manual/functions/ai_extract.html) | Extracción de Términos |
| [ai_fix_grammar](https://docs.databricks.com/pt/sql/language-manual/functions/ai_fix_grammar.html) | Corrección de Gramática |
| [ai_gen](https://docs.databricks.com/pt/sql/language-manual/functions/ai_gen.html) | Generación de Textos | 
| [ai_mask](https://docs.databricks.com/pt/sql/language-manual/functions/ai_mask.html) | Enmascaramiento de datos sensibles |
| [ai_query](https://docs.databricks.com/pt/sql/language-manual/functions/ai_query.html) | Consultas Gen AI |
| [ai_similarity](https://docs.databricks.com/pt/sql/language-manual/functions/ai_similarity.html) | Análisis de Similitud |
| [ai_summarize](https://docs.databricks.com/pt/sql/language-manual/functions/ai_summarize.html) | Resumen de Textos |
| [ai_translate](https://docs.databricks.com/pt/sql/language-manual/functions/ai_translate.html) | Traducción de Textos |


</br></br>
Para este ejercicio, vamos a explorar las funcionalidades mencionadas, conforme el ejemplo abajo:

**ai_translate**
``` md
SELECT texto as original, 
       ai_translate(texto, 'es') as traduccion
  FROM (select 'Hello, how are you?' as texto)
;
```
</br>

**ai_extract**

``` md
SELECT ai_extract(
    'Envíe un email a jane.doe@example.com sobre la reunión que agendamos a las 10am.',
    array('email', 'time')
  );
```

**ai_mask**.
``` md

SELECT ai_mask(
    'Me llamo Flavio Da Silva. Contácteme al 555-1234 o visítenos en Av.Paulista, 1000',
    array('phone', 'address')
);
```

**ai_gen**
``` md
SELECT principio_activo
     , ai_gen(concat('proporcione más detalles de cómo el medicamento ',principio_activo,' actúa en el organismo de una persona adulta. Proporcione un texto de hasta 50 palabras')) 
  FROM dbacademy.<su_database>.dim_medicamento 
 LIMIT 10
 ;
```

Ahora vamos a tomar nuestra tabla de medicamentos,</br> 
crear una nueva columna asignando comentarios a cada medicamento de forma aleatoria usando la función **ai_gen** </br>
y después crear una nueva columna con el análisis de sentimiento de la columna de comentarios usando la función **ai_analyze_sentiment**.

``` md
WITH 
sizing AS (SELECT * FROM dbacademy.<su_database>.dim_medicamento LIMIT 10),
comentarios AS (
    SELECT
    CASE
            WHEN rand() > 0.5 THEN ai_gen(CONCAT('Escribe en español un comentario positivo sobre el medicamento: ', nombre_medicamento))
            ELSE ai_gen(CONCAT('Inventa en español un comentario negativo sobre el medicamento ', nombre_medicamento,'. Este medicamento no existe. Sé creativo'))
    END AS medicamento_review
    FROM sizing
)
    SELECT
    *,
    ai_analyze_sentiment(medicamento_review) AS sentimiento_review
    FROM comentarios;
```


</br></br>
</br></br>


