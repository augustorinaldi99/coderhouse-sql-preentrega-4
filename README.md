# Preentrega 4 - Consultas multicapa para análisis de negocio

**Autor:** Augusto Rinaldi Davids.
**Materia:** SQL y Estadística Aplicada al Negocio - Coderhouse.
**Motor comprobado:** PostgreSQL 18.6.

## Archivos

- `pre-entrega-modulo4.sql`: entregable principal con exactamente tres consultas de análisis comentadas.
- `preparar-vista-ventas.sql`: adaptación de lectura que permite consultar los pedidos y sus detalles como ventas.
- `dataset/ddl-tienda.sql`: copia exacta del archivo de datos de clases que ya se encontraba en `CLASES/VARIOS/ddl tienda.txt`.
- `resultados-verificados.txt`: resultados de las tres consultas y comprobaciones realizadas.

## Fuente, procedencia y privacidad

Se utiliza el dataset de tienda entregado como material de práctica de la cursada. La copia incluida coincide con ese material y el titular del repositorio confirma que sus registros son ficticios. No se presenta como una descarga oficial específica de la Preentrega 4.

Para no divulgar datos de contacto que no hacen falta para explicar el análisis, las consultas muestran identificadores internos en lugar de nombres y correos. `resultados-verificados.txt` conserva resultados agregados y no incluye datos individuales. Los importes se expresan como unidades monetarias del dataset, sin asignarles una divisa.

La consigna indica que deben estar cargadas las tablas del módulo anterior, pero no identifica una descarga ni un archivo concreto. El esquema registra las compras en `pedidos` y `detalle_pedidos`. Para alinearlo con la denominación `ventas` de la consigna se crea la vista `preentrega_4.ventas`. Una vista presenta los detalles de pedidos completados mediante una consulta: no agrega ni modifica registros de las tablas originales.

## Definición de compra e ingresos

Se consideran compras completadas únicamente los pedidos cuyo `estado = 'Completado'`. Se excluyen pedidos cancelados, enviados y en proceso. Por lo tanto, un cliente sin compras en el reporte es un cliente sin pedidos completados, aunque tenga pedidos en otros estados.

Cada fila de la vista corresponde a un detalle de pedido completado y conserva el identificador del pedido. Las ocasiones de compra se cuentan con `COUNT(DISTINCT id_pedido)`: dos detalles del mismo producto dentro de un pedido cuentan como una sola ocasión. Las unidades se suman por separado.

El ingreso procede de `detalle_pedidos.subtotal`, calculado en el DDL original como `cantidad * precio_unitario`. No se usa el precio actual del catálogo ni se presume que el total de cabecera sustituya a la suma de los detalles.

La fecha se toma de `pedidos.fecha_pedido`, conservando la hora original. No se usa `pedidos.fecha`, que recibe la fecha de carga por su valor predeterminado `CURRENT_DATE`.

La fuente no identifica una divisa. Los importes se reportan como unidades monetarias del dataset, sin asignar ARS, USD u otra moneda ni convertir entre países. Aunque la consigna denomina rentabilidad a la primera consulta, se calcula ingreso y no ganancia neta, porque no hay costos.

## Ejecución en DBeaver

### Si ya está cargada la base tienda

1. Conectarse a la base `tienda`, donde están las nueve tablas del DDL en `public`.
2. Ejecutar completo `preparar-vista-ventas.sql` como script con **Alt+X**.
3. Ejecutar completo `pre-entrega-modulo4.sql` como script con **Alt+X**.
4. Revisar los tres resultados y compararlos con `resultados-verificados.txt`.

No volver a ejecutar los INSERT del dataset si ya se cargaron. La adaptación de la vista y las tres consultas pueden repetirse. No se modifican las bases `retail_project` ni las entregas anteriores.

### Para reproducir desde una base vacía

1. Crear una base de práctica vacía y conectarse a ella. El nombre recomendado es `tienda`, pero el SQL funciona en otra base vacía.
2. Seleccionar `public` como esquema activo.
3. Ejecutar `dataset/ddl-tienda.sql` con **Alt+X**. Crea nueve tablas y carga los datos originales en el orden de sus referencias. La línea de creación de base del archivo original está comentada.
4. Ejecutar `preparar-vista-ventas.sql`.
5. Ejecutar `pre-entrega-modulo4.sql`.

El usuario de conexión necesita poder crear tablas en public y un esquema/vista para la adaptación.

### Ejecución equivalente en psql

Con la base creada y vacía, desde la carpeta del repositorio:

```text
psql -h localhost -U postgres -d tienda -v ON_ERROR_STOP=1 -c "SET search_path TO public;" -f dataset/ddl-tienda.sql
psql -h localhost -U postgres -d tienda -v ON_ERROR_STOP=1 -f preparar-vista-ventas.sql
psql -h localhost -U postgres -d tienda -v ON_ERROR_STOP=1 -f pre-entrega-modulo4.sql
```

Si los datos ya están cargados, ejecutar solo los dos últimos comandos. La autenticación corresponde a la configuración local de PostgreSQL.

## Consulta 1: rentabilidad por categoría

Combina `ventas`, `productos` y `categorias`. Agrupa por identificador y nombre de categoría, suma unidades e ingresos y aplica `HAVING` con un ingreso estrictamente mayor a **10000.00**. Sirve para identificar las categorías que más contribuyen a los ingresos.

| Categoría | Unidades vendidas | Ingreso total |
| --- | ---: | ---: |
| Electrónica | 203 | 137055.43 |
| Hogar y Decoración | 114 | 32123.63 |
| Deportes y Outdoors | 94 | 24509.36 |
| Ropa y Calzado | 126 | 18370.26 |

Las otras cuatro categorías quedan fuera del umbral, sin eliminar sus datos.

## Consulta 2: clientes escurridizos

Utiliza `LEFT JOIN` entre clientes y ventas y selecciona la falta de coincidencia con `WHERE v.id_venta IS NULL`. `COALESCE` presenta cero unidades compradas. Permite identificar destinatarios de una campaña de primera compra.

Resultado: **27 clientes sin compras completadas**. Sus nombres y correos son los del archivo original. Entre ellos aparecen Martín García, Santiago Martínez y Catalina Torres. La lista completa está en el registro de resultados.

## Consulta 3: top de compras por cliente

Cubre tanto la consigna detallada como la rúbrica:

- Agrupa por cliente y calcula ingreso total, número de pedidos completados y última transacción.
- Añade `DENSE_RANK` por ingreso total de cliente, con igual posición ante ingresos iguales y sin saltos.
- Identifica el producto comprado en más ocasiones, usando el número de pedidos distintos.
- Conserva todos los favoritos empatados.
- Muestra unidades y última compra del favorito por separado.
- La última transacción del cliente considera todos sus productos, no solo el favorito.

El resultado contiene **263 filas para 73 clientes compradores**: hay más filas que clientes porque varios tienen favoritos empatados. Los clientes sin compras se presentan en la consulta 2.

La primera posición corresponde a Verónica Torres, con ingreso acumulado de **21945.47**. Tiene dos favoritos con dos ocasiones de compra cada uno: Laptop HP ProBook 450 y Café Origen Etiopía 250g. Su última transacción es **2024-08-13 10:28:00**.

## Correspondencia con los criterios

| Criterio | Implementación |
| --- | --- |
| Rentabilidad por categoría | Consulta 1: JOIN de tres relaciones, SUM, GROUP BY y HAVING |
| Clientes escurridizos | Consulta 2: LEFT JOIN, ausencia de venta y COALESCE |
| Top ranking | Consulta 3: agrupación por cliente y ranking por ingreso, más producto favorito y última transacción |
| Comentarios y documentación | Pregunta de negocio y decisiones explicadas antes de cada consulta; origen de datos documentado |
| Estructura y cumplimiento | Script principal con el nombre solicitado, archivos auxiliares separados y orden de ejecución explícito |

Todas las tablas y subconsultas tienen alias. Los bloques que calculan agregados contienen GROUP BY. Los filtros sobre SUM y COUNT se aplican con HAVING. La vista de ventas se construye desde pedidos y detalles originales; se documenta esa equivalencia para mantener el dato de origen.

## Verificación

Se ejecutaron el DDL, la adaptación de la vista y las tres consultas en PostgreSQL 18, en una instancia temporal separada de las bases del usuario. La carga contiene 100 clientes, 39 productos, 8 categorías, 200 pedidos y 597 detalles. La vista devuelve 374 detalles de pedidos completados. También se ejecutó el script SQL archivado de la Preentrega 5 sobre el mismo esquema.

El archivo `resultados-verificados.txt` muestra solo agregados y posiciones del ranking, sin nombres ni correos individuales. Las cifras no son una calificación del corrector académico.

Estas comprobaciones verifican la ejecución técnica; no constituyen una calificación del corrector académico. La publicación del repositorio y el envío de su URL quedan a cargo de la instancia de entrega.

## Entregas anteriores

La [Preentrega 2](preentrega_2/README.md) se conserva en la carpeta `preentrega_2`, con su script y README originales. La entrega actual de este repositorio es la Preentrega 4, disponible en la raíz.

## Preentrega 5

La [Preentrega 5 tiene su propio repositorio](https://github.com/augustorinaldi99/coderhouse-sql-preentrega-5). La carpeta `preentrega_5` se conserva como copia histórica de esa publicación; su archivo de resultados pertenece a esa entrega. El script SQL se ejecutó correctamente sobre el esquema de esta carpeta.
