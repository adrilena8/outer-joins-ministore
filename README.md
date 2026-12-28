MiniStore – Análisis de inventario y ventas con Outer JOINs

----------------------------------------------------------------------------------------------------------------
Descripción del proyecto

Este proyecto forma parte de las prácticas del módulo de SQL y tiene como objetivo aplicar los diferentes tipos de uniones externas (LEFT JOIN, RIGHT JOIN y FULL OUTER JOIN) para analizar la relación entre el catálogo de productos y los registros de ventas de una tienda minorista.

A través de estas consultas se busca identificar tanto los productos que no registran ventas como las ventas asociadas a productos que no se encuentran en el catálogo, situaciones que podrían indicar oportunidades comerciales o inconsistencias en los datos.

---------------------------------------------------------------------------------------------------------------
- **Motor de base de datos:** Microsoft SQL Server.
- **Cliente utilizado:** SQL Server Management Studio (SSMS).
- **Nota sobre FULL OUTER JOIN:** La Consulta 3 se diseñó y ejecutó sobre SQL Server, motor que admite la sintaxis nativa de `FULL OUTER JOIN`. En caso de ejecutarse en motores como MySQL (que no lo soportan nativamente), requiere emularse combinando `LEFT JOIN` y `RIGHT JOIN` mediante `UNION`.

---------------------------------------------------------------------------------------------------------------
Estructura de la base de datos

Para realizar el ejercicio se trabajó con dos tablas relacionadas mediante el campo producto_id:

productos: contiene el catálogo de productos, incluyendo su identificador, nombre, categoría y precio.

ventas: contiene los registros de ventas, incluyendo el identificador de venta, el producto asociado, el cliente, la cantidad y la fecha de venta.

La base de datos contiene 9 productos y 10 registros de ventas. Se incluyeron intencionalmente dos productos sin ventas asociadas y una venta vinculada a un identificador de producto inexistente (999), con el propósito de simular situaciones de datos incompletos o inconsistentes.

-----------------------------------------------------------------------------------------
Objetivos

Identificar productos del catálogo que nunca fueron vendidos.

Detectar ventas asociadas a productos inexistentes en el catálogo.

Comparar los resultados de los distintos tipos de JOIN.

Comprender cómo se utilizan los valores NULL para identificar registros sin coincidencias entre tablas.

------------------------------------------------------------------------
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
