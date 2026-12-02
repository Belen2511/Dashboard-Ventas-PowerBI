# Dashboard de Ventas y Rentabilidad en Power BI

Proyecto final de Power BI de la Diplomatura en Ciencia de Datos (Coderhouse).
Es un tablero interactivo que sigue las ventas, los costos y la rentabilidad de una empresa comercial con sucursales en Argentina, para que el área comercial pueda tomar decisiones con datos actualizados.

**Autora:** Romina Belén Vögeli

## Vista previa

**Overview**

![Página Overview](capturas/overview.png)

**Detalle de Ventas**

![Página Detalle de Ventas](capturas/detalle-ventas.png)

## Problema de negocio

La empresa registra sus ventas en planillas separadas (productos, clientes, vendedores, ventas y territorios) y no tiene una vista consolidada del negocio. El tablero busca responder:

- ¿Cómo evolucionan las ventas y la rentabilidad mes a mes?
- ¿Qué medios de pago y qué segmentos (B2B / B2C) generan más ventas y más rentabilidad?
- ¿Cómo se distribuyen los costos según el tamaño de los productos?
- ¿Qué zonas de vendedores y qué tipo de productos (con o sin garantía) son más rentables?
- ¿Dónde se concentran geográficamente las ventas?

## Datos

Datos ficticios provistos por el curso:

| Tabla | Registros | Contenido |
|---|---|---|
| Ventas (tabla de hechos) | 1.673 | Fechas de compra, entrega y pago, valor unitario, cantidad, costos directos e indirectos |
| Producto | 97 | Tamaño, empaque, embalaje, garantía, peso y dimensiones |
| Cliente | 400 | Género, ocupación, educación, descuento, cliente frecuente |
| Vendedor | 108 | Sucursal, segmento (B2B/B2C), zona, tipo de contrato |
| Territorio | 27 | Provincia, ciudad, latitud y longitud (Argentina) |
| Medio de pago | — | Categoría de pago y tipo de tarjeta |

El período analizado va de junio de 2018 a diciembre de 2019.

## Qué incluye el modelo

- **Modelo estrella:** la tabla *Ventas* en el centro, relacionada con las dimensiones Producto, Cliente, Vendedor, Territorio y Medio de pago.
- **Tabla calendario creada con DAX**, para analizar por año y mes.
- **Tabla de medidas DAX** con, entre otras: Ventas Totales, Costos Totales, Rentabilidad (%), Rentabilidad por medio de pago, Cantidad de unidades vendidas, Variación de ventas respecto del período anterior y Promedio acumulado por mes.
- **Tabla de KPI** con metas para ventas, costos, rentabilidad y unidades vendidas.
- **Columnas calculadas** como Categoría de ventas y Costos totales (directos + indirectos).

## Páginas del tablero

**1. Overview**
- Tarjetas KPI: Ventas totales, Costos totales, Rentabilidad y Unidades vendidas, comparadas contra su meta.
- Gráfico combinado de ventas y rentabilidad por mes y año, filtrable por país.
- Ventas y rentabilidad por medio de pago.
- Costos totales por tamaño de producto.
- Treemap de rentabilidad por zona del vendedor y garantía del producto.
- Segmentador por año y mes.

**2. Detalle de Ventas**
- Matriz de unidades vendidas por categoría, con la variación contra el período anterior.
- Evolución de las ventas por año y mes.
- Ventas por medio de pago y segmento (B2B / B2C).
- Mapa con la ubicación de las ventas.
- KPI del promedio acumulado por mes.
- Segmentadores por fecha, ciudad y medio de pago.

**3. Tooltips:** página de información emergente que muestra ventas y costos totales al pasar el mouse sobre un gráfico.

## Herramientas

Power BI Desktop · Power Query (limpieza y transformación) · DAX (medidas, tabla calendario y KPI) · Excel (fuente de datos).

## Cómo abrirlo

1. Descargar el archivo `.pbix` de este repositorio.
2. Abrirlo con [Power BI Desktop](https://www.microsoft.com/es-es/power-platform/products/power-bi/desktop) (gratis, para Windows).
3. Si Power BI pide volver a conectar los datos, ir a *Transformar datos → Configuración de origen de datos* y apuntar a `Base de ventas.xlsx` y `Territorio.txt`, que están en este repositorio.

## Archivos

| Archivo | Contenido |
|---|---|
| `proyecto Final-Vögeli Romina Belén.pbix` | Tablero de Power BI |
| `Base de ventas (1).xlsx` | Tablas Producto, Cliente, Vendedor y Ventas |
| `Territorio (1).txt` | Tabla de territorios con coordenadas |
| `capturas/` | Imágenes de las páginas del tablero |
