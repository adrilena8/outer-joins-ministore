Análisis de las consultas SQL

1. ¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?
Use LEFT JOIN porque necesitaba obtener todos los productos registrados en el catálogo, incluso aquellos que nunca fueron vendidos.

No use INNER JOIN porque este devuelve únicamente los registros que tienen coincidencias en ambas tablas. Si hubiera utilizado INNER JOIN, se perderían los productos que no tienen ventas asociadas.

2. ¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?
Use RIGHT JOIN porque necesitaba conservar todos los registros de la tabla ventas, incluso aquellos cuyo producto no existe en el catálogo.

En mi consulta, la tabla productos está a la izquierda porque aparece después de FROM, mientras que la tabla ventas está a la derecha porque aparece después de RIGHT JOIN.

De esta manera, SQL conserva todos los registros de ventas y completa con valores NULL las columnas de productos cuando no encuentra una coincidencia.

3. ¿Qué representan los valores NULL en cada resultado?
Representan la ausencia de coincidencias entre las tablas relacionadas.

4. ¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?
Cuando necesitara comparar o auditar información proveniente de dos tablas o fuentes de datos, sin perder registros de ninguna de ellas.

Ejemplo:
En una empresa podría utilizarse para comparar el catálogo de productos con los registros de ventas y detectar tanto productos que todavía no fueron vendidos como ventas asociadas a productos que no existen en el catálogo.
