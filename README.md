# RetailPro

Proyecto académico de análisis de ventas. Los scripts trabajan con la base
`ventas_tech_db` y permiten analizar la facturación mensual, el ticket promedio,
los productos con mayores ventas y el comportamiento de compra de los clientes.

## Herramientas

- MySQL 8.0 o posterior para ejecutar los scripts SQL.
- MySQL Workbench para ejecutar las consultas y revisar sus resultados.
- Power Query y Power BI para las etapas de transformación, modelado e informes.

## Archivos SQL

| Archivo | Contenido |
| --- | --- |
| `Pre_Entrega 3.sql` | Crea la base ventas_tech_db con las tablas categorias, clientes, productos y ventas, y carga los datos de ejemplo. |
| `m4_consultas_negocio.sql` | Incluye la preparación de la base y las consultas de negocio. |
| `m5_joins` | Usa tablas ya cargadas para combinar datos de ventas, clientes, productos y categorías. |

## Cómo ejecutar los scripts

1. Abre MySQL Workbench y conéctate a una instancia de práctica.
2. Para comenzar desde cero, ejecuta `m4_consultas_negocio.sql` completo.
   Este archivo prepara la base y ejecuta las consultas del Módulo 4.
3. Abre el contenido de `m5_joins` como script SQL en Workbench y ejecútalo en la misma instancia.
4. Si la base ya contiene los datos de práctica, selecciona en MySQL Workbench desde el comentario `PRE-ENTREGA 4` hasta el final de `m4_consultas_negocio.sql`. Ejecuta esa selección y luego el script `m5_joins`.

**Importante:** los scripts de preparación contienen `DROP TABLE IF EXISTS`.
Ejecuta la preparación completa en una instancia de práctica donde puedas
reemplazar las tablas del ejercicio.

## Comprobación

Las 10 ventas registradas del 5 al 15 de marzo de 2024 suman $6,444.00. El ticket promedio es $644.40.
