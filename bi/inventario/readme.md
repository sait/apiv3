## Bi Inventario

| Accion                                                                | Ruta                                                                                      |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [Totales](#totales)                                                   | POST   /api/v3/bi_inventario/:pk/totales                                                  |
| [Stock actual](#stock-actual)                                         | POST   /api/v3/bi_inventario/:pk/stock_actual?limit=..&offset=..&numalm=..                |
| [Valor por familia](#valor-por-familia)                               | POST   /api/v3/bi_inventario/:pk/valor_familia?limit=..&offset=..&numalm=..               |
| [Top artículos vendidos](#top-articulos-vendidos)                     | 📅 POST   /api/v3/bi_inventario/:pk/top_articulos?ano=..&mes=..&limit=..&offset=..      |
| [Valor de inventario por sucursal](#valor-de-inventario-por-sucursal) | 📅 POST   /api/v3/bi_inventario/:pk/valor_sucursal?ano=..&mes=..&limit=..&offset=..     |
| [Índice de rotación](#indice-de-rotacion)                             | 📅 POST   /api/v3/bi_inventario/:pk/indice_rotacion?ano=..&mes=..                       |
| [Márgenes de ganancia](#margenes-de-ganancia)                         | 📅 POST   /api/v3/bi_inventario/:pk/margenes?ano=..&mes=..&limit=..&offset=..           |
| [Unidades vendidas por artículo](#unidades-vendidas-por-articulo)     | 📅 POST   /api/v3/bi_inventario/:pk/unidades_vendidas?ano=..&mes=..&limit=..&offset=..  |
| [Total de unidades vendidas](#total-de-unidades-vendidas)             | POST   /api/v3/bi_inventario/:pk/unidades_vendidas_total?fini=..&ffin=..                  |
| [Alertas de inventario](#alertas-de-inventario)                       | POST   /api/v3/bi_inventario/:pk/alertas?fini=..&ffin=..&tipo=..&limit=..&offset=..       |
| [Compras del periodo](#compras-del-periodo)                           | POST   /api/v3/bi_inventario/:pk/compras_periodo?fini=..&ffin=..&groupby=..&numalm=..&numprov=.. |
| [Existencias fuera de límites](#existencias-fuera-de-limites)          | POST   /api/v3/bi_inventario/:pk/reposicion?limit=..&offset=..&estado=..&numalm=..&numart=..&q=..&incluir_sin_limites=.. |
| [Aumentos de precio en compras](#aumentos-de-precio-en-compras)       | POST   /api/v3/bi_inventario/:pk/aumentos_precio?fini=..&ffin=..&numprov=..&numart=..&solo_aumentos=..&q=..&limit=..&offset=.. |
| [Historial mensual de precio](#historial-mensual-de-precio)           | POST   /api/v3/bi_inventario/:pk/historial_precio?fini=..&ffin=..&numart=..&numprov=..           |

> `:pk` (obligatorio) actualmente no se usa para filtrar la consulta, pero es requerido por la ruta. Ejemplo: `1`.

---

### Conceptos generales

Cada ruta basada en movimientos (`minv`) usa su propio criterio de "venta":

| Ruta                | Movimientos que considera                                                                                |
|---------------------|----------------------------------------------------------------------------------------------------------|
| `top_articulos`     | `tipodoc = ' F'` (Factura) o `tipodoc = ' N'` (Nota de venta), sumando `abs(cant)`                       |
| `indice_rotacion`   | `tipodoc = ' F'` o `' N'` **y** `cant` negativo (salida de almacén)                                      |
| `margenes`          | Cualquier movimiento con `cant` negativo (salida de almacén), sin importar el `tipodoc`                  |
| `unidades_vendidas` | `tipodoc` `' F'`, `' N'`, `'DV'` y `'DN'` (ventas y sus devoluciones), venta neta: ventas menos devoluciones |
| `unidades_vendidas_total`, `alertas` | Igual que `top_articulos`: `tipodoc = ' F'` o `' N'`, sumando `abs(cant)`                 |

#### Márgenes contra unidades vendidas

`margenes` y `unidades_vendidas` no regresan las mismas unidades porque cuentan movimientos distintos:

- `margenes` (`unidades`): todas las salidas del almacén (`cant` negativo), de cualquier `tipodoc`: facturas y notas, pero también traspasos, devoluciones a proveedor y otras salidas.
- `unidades_vendidas` (`cant_vendida`): solo facturas y notas de venta (`' F'`, `' N'`) menos sus devoluciones (`DV`, `DN`).

Ejemplo real de siscom, artículo `5C` en septiembre de 2026 (`ano=2026&mes=9`), con los nombres de `concinv`:

| `tipodoc` | Concepto                | Unidades | `margenes` | `unidades_vendidas` |
|-----------|-------------------------|---------:|:----------:|:-------------------:|
| `ST`      | Salida por traspaso     |      873 | suma       | no                  |
| `' F'`    | Factura                 |      444 | suma       | suma                |
| `DP`      | Devolución al proveedor |      104 | suma       | no                  |
| `SD`      | Salida por devoluciones |        1 | suma       | no                  |
| `DV`      | Devolución de venta     |       11 | no (entrada) | resta             |
| **Total** |                         |          | **1,422**  | **433**             |

Ninguna de las dos descuenta las ventas canceladas: la cancelación de una factura (`CF`) es una entrada que no resta en ninguna. En el ejemplo, `5C` tuvo 164 unidades canceladas (`CF`) en el mes; 149 son de facturas del mismo mes, que siguen sumando dentro de las 444.

`limit`/`offset` no tienen un valor por defecto: si no se envían, la consulta regresa todos los registros sin límite. La excepción es [Unidades vendidas por artículo](#unidades-vendidas-por-articulo), que regresa 15 registros si no se envía `limit`.

Las rutas basadas en existencias (`totales`, `stock_actual`, `valor_familia`) usan `bi_inventario_existencias` (foto de `multialm`, que no tiene fecha): muestran el inventario del día de la última carga y no aceptan filtros de fecha.

---

### Filtros de fecha

Las rutas marcadas con 📅 filtran por fecha usando la tabla `fechas` (igual que `bi/ventas`) con estos parámetros. Si no se envía ninguno se usa el [periodo por default](#periodo-por-default):

| parametro | descripcion                                                                  |
|-----------|------------------------------------------------------------------------------|
| dia       | Día especificado (será necesario especificar mes y ano)                      |
| semana    | Semana especificada (será necesario especificar ano)                         |
| mes       | Mes especificado (será necesario especificar ano)                            |
| trimestre | Trimestre especificado (será necesario especificar ano)                      |
| semestre  | Semestre especificado (será necesario especificar ano)                       |
| ano       | Año especificado                                                             |
| fini      | Fecha inicial a considerar (20250101), debe enviarse junto con ffin          |
| ffin      | Fecha límite a considerar  (20251231), debe enviarse junto con fini          |

Ejemplos: `?ano=2025&mes=3`, `?ano=2025&trimestre=2`, `?fini=20250101&ffin=20250630`

Todas las combinaciones válidas de filtros forman un rango continuo de días. Por eso, excepto en [Márgenes de ganancia](#margenes-de-ganancia) (que hace el join con `fechas`), los filtros se resuelven primero contra `fechas` para obtener la fecha inicial, la final y los días, y las consultas filtran `id_fecha BETWEEN fecha inicial AND fecha final` sobre las [tablas BI](#tablas-bi). Si los filtros no encuentran fechas, la ruta regresa vacío (o `NULL` en índice de rotación).

---

### Tablas BI

Las rutas leen tablas pre-agregadas en lugar de `minv` y `multialm` directamente. Las tablas y su llenado estan en `database/dbtest/dashboard_inventario_propuesta.sql`. En las secciones de cada ruta, `minv` y `multialm` indican de donde salen los datos de esas tablas.

| Tabla                        | Se llena desde        | Rutas                                                              |
|------------------------------|-----------------------|--------------------------------------------------------------------|
| `bi_inventario_existencias`  | `multialm` + `arts`   | totales, stock_actual, valor_familia, indice_rotacion (inventario si no hay cortes), alertas (existencias) |
| `bi_inventario_mov`          | `minv` (dia, articulo, almacen) | top_articulos, margenes, unidades_vendidas, alertas (ventas) |
| `bi_inventario_mov_dia`      | `bi_inventario_mov` (dia, almacen) | valor_sucursal, indice_rotacion (costo de ventas), unidades_vendidas_total |
| `bi_inventario_existencias_hist` | `bi_inventario_existencias` (corte por fin de mes y almacen) | indice_rotacion (inventario promedio) |

> `bi_inventario_existencias` es una foto de `multialm` al momento de la carga, por lo que debe recargarse diario. Si no se recarga, las rutas de existencias regresan el inventario del último día cargado. Los movimientos de `minv` solo aparecen en las rutas después de recargar `bi_inventario_mov` y `bi_inventario_mov_dia`.

> Los importes de `bi_inventario_mov` se guardan con 4 decimales, por lo que las rutas de movimientos regresan los montos con 4 decimales.

#### Columnas `valdep` y `cant_mov` (migración 202612161200)

El cargador diario (`src/bi/actualizar_datos.go`) inserta `valdep` en `bi_inventario_existencias` y `cant_mov` en `bi_inventario_mov`. En una base donde esas tablas se crearon antes de que existieran esas columnas, cada carga falla con `Error 1054 (42S22): Unknown column 'valdep'` (o `'cant_mov'`), se deshace, y las dos tablas se quedan con la última carga buena. Además, `bi_inventario_mov_dia` y `bi_inventario_existencias_hist` se siguen llenando, pero desde esas tablas viejas: el corte del día guarda la foto vieja. El error solo queda en el log de la API (`bi.ActualizarDatos <tabla>: Error 1054 ...`).

La migración `database/migrations/202612161200_bi_inventario_valdep_cant_mov.up.sql` agrega las dos columnas (`ALTER TABLE IF EXISTS ... ADD COLUMN IF NOT EXISTS`; no falla en empresas sin tablas bi). Después de aplicarla:

- `bi_inventario_existencias` se corrige sola en la siguiente carga (es una foto completa).
- `bi_inventario_mov` hay que **vaciarla** (`TRUNCATE`) junto con `bi_inventario_mov_dia`: la carga es incremental y los renglones ya cargados quedarían con `cant_mov` en `NULL`, y `totales` con `fecha` calcularía mal la existencia al corte. Con las tablas vacías, el cargador vuelve a cargar todo el historial (en `siscom`, 6.6 millones de renglones en unos 9 minutos).

---------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `totales`           | Sin cambios, recorre `multialm`                                                                                                           |
| `stock_actual`      | Join diferido: agrupa y pagina `multialm` y después une `arts` solo con los artículos de la página                                        |
| `valor_familia`     | Agrupa `multialm` por artículo antes de unir `arts` y `familias`                                                                          |
| `top_articulos`     | Con `limit`: `force index (tip_fec)` solo con `' F'`/`' N'` y join diferido a `arts`. Si la página no se llena con ventas > 0, usa la consulta completa por `fecha` (ver [Top artículos vendidos](#top-articulos-vendidos)) |
| `valor_sucursal`    | Obtiene los almacenes de `minv` leyendo solo el índice `alm_fec` y recorre cada almacén por rango de fecha con `force index (alm_fec)`; une `almacen` ya agrupado |
| `indice_rotacion`   | Costo de ventas con `force index (tip_fec)`                                                                                                |
| `margenes`          | Sin índice forzado, join con `fechas`                                                                                                      |
| `unidades_vendidas` | Join diferido: agrupa y pagina `minv` y después une `arts`                                                                                 |

---

### Totales

POST /api/v3/bi_inventario/:pk/totales?numalm=..&fecha=..

Regresa el resumen general del inventario: cantidad de artículos distintos, cantidad de almacenes distintos y el valor total de inventario (existencia x costo) en toda la empresa o en una sucursal, a partir de `bi_inventario_existencias` (foto de `multialm` de la última carga de las tablas bi).

filtros
| Filtro | Descripcion |
|--------|-------------|
| numalm | (opcional) Almacén/sucursal, igual que en [Stock actual](#stock-actual) |
| fecha  | (opcional) `YYYY-MM-DD`. Totales con la existencia al cierre de ese día. Sin `fecha`, vacía o con la fecha de hoy: existencia actual |

Campos
| Campo                  | Tipo  | Significado                                                                   |
|------------------------|-------|-------------------------------------------------------------------------------|
| total_numart           | int   | Cantidad de artículos distintos (`numart`) con registro en la foto (aunque su existencia sea 0) |
| total_numalm           | int   | Cantidad de almacenes distintos (`numalm`) con registro en la foto            |
| valor_total_inventario | float | Suma de `existencia x costopro` de los artículos en los almacenes consultados; un renglón con existencia negativa vale 0 |

El valor no suma existencias negativas (por ejemplo, servicios como descuento o mano de obra, que se venden pero no se compran). Se evalúa por renglón (artículo + almacén): si su existencia es menor a 0 vale 0; las positivas se valúan igual (`existencia x costopro`). Las existencias y los conteos no cambian. En `siscom` (dic-2026) el total pasó de −201,036,189.56 a 95,455,816.62: las existencias negativas restaban −296,492,006.18, casi todo del artículo `DESC` (DESCUENTO, −198.5 M) y del `18` (MANO DE OBRA, −96.0 M).

#### Existencia al cierre de una fecha

Con `fecha` los campos son los mismos, pero la existencia de cada artículo y almacén es la del cierre de ese día:

```
existencia_al_corte = existencia de la foto − cant_mov de bi_inventario_mov con id_fecha > fecha
```

- `cant_mov` es la suma de `minv.cant` con signo (entradas +, salidas −). Se reconstruye hacia atrás desde la foto porque `minv` no siempre tiene el historial completo (inventarios iniciales), pero sí los movimientos posteriores.
- Se valúa a **costo promedio actual** (`bi_inventario_existencias.costopro`), no al costo que tenía el artículo en esa fecha.
- La regla de existencias negativas se aplica a la existencia al corte de cada renglón: un renglón negativo hoy pero positivo en esa fecha sí suma, y al revés.
- `total_numart` y `total_numalm` cuentan lo mismo que sin fecha: los registros de la foto, incluidos artículos dados de alta después de la fecha. Un artículo/almacén que ya no está en `multialm` no se cuenta.
- `bi_inventario_mov` cubre todo el historial de `minv`; los movimientos con `fecha` NULL no se cargan, así que nunca se restan (cuentan como anteriores a cualquier fecha).
- La foto y `bi_inventario_mov` deben ser de la misma carga ([dashboard_inventario.sql](../../../database/dbtest/dashboard_inventario.sql)).
- "Hoy" es la fecha en la zona horaria `America/Mexico_City` (UTC-6), sin importar la zona del servidor.

Errores (400)
| Caso | error |
|------|-------|
| Formato inválido (`20260115`, `2026-02-30`) | `bi_inventario.totales: fecha debe ser una fecha valida en formato YYYY-MM-DD` |
| Fecha futura | `bi_inventario.totales: fecha 2026-12-01 es futura, debe ser menor o igual a hoy (2026-11-24)` |
| Antes del primer movimiento cargado | `bi_inventario.totales: fecha 2023-12-31 es anterior al primer movimiento cargado (2024-01-25)` |
| `bi_inventario_mov` vacía | `bi_inventario.totales: no hay movimientos cargados en bi_inventario_mov para calcular la existencia a una fecha` |
| La empresa no tiene la columna `cant_mov` | `bi_inventario.totales: el parametro fecha no esta disponible: faltan columnas en las tablas bi; aplica las migraciones pendientes` |

Ejemplo: inventario de la sucursal 1 al cierre de 2025 (siscom, dic-2026)

POST /api/v3/bi_inventario/1/totales?fecha=2025-12-31&numalm=1

Response
```json
{
  "result": {
    "total_numart": "60386",
    "total_numalm": "1",
    "valor_total_inventario": "19597174.17799110"
  }
}
```

---

### Stock actual

POST /api/v3/bi_inventario/:pk/stock_actual?limit=..&offset=..&numalm=..&familia=..&linea=..&categoria=..

Regresa la existencia total y el valor por artículo de `bi_inventario_existencias` (todos los almacenes o solo `numalm`), junto con su nombre/descripción (tabla `arts`), ordenado de mayor a menor existencia y, en empates, por `numart`.

El valor no suma existencias negativas (por ejemplo, servicios como descuento o mano de obra, que se venden pero no se compran). `valor_total` suma solo los renglones (artículo + almacén) con existencia mayor o igual a 0; un artículo con existencia negativa se sigue mostrando con su existencia y su `valor_total` no resta. La suma de `valor_total` de todas las filas (sin `limit`) es igual a `valor_total_inventario` de [Totales](#totales) con el mismo `numalm` y sin los filtros de clasificación.

Los filtros `numalm`, `familia`, `linea` y `categoria` se aplican antes de sumar, ordenar y paginar, y se pueden combinar entre sí. Sin ellos el resultado es el de toda la empresa.

filtros
| Filtro | Descripcion                                        |
|--------|----------------------------------------------------|
| limit  | (opcional) Cantidad de registros a tomar           |
| offset | (opcional) Tomar registros a partir del registro X |
| numalm | (opcional) Almacén/sucursal, se alinea a 2 caracteres (`2` = `" 2"`, `02` es otro almacén) |
| familia | (opcional) Clave de familia del artículo (`arts.familia`, catálogo `familias`). Se alinea a 5 |
| linea | (opcional) Clave de línea del artículo (`arts.linea`, catálogo `lineas`). Se alinea a 5 |
| categoria | (opcional) Clave de categoría del artículo (`arts.categoria`, catálogo `catego`). Se alinea a 5 |
| depto | (opcional) Número de departamento (`deptos.numdep`, por ejemplo `1` o `50`). Se alinea a la derecha en 3 caracteres como `valdep` (`1` = `"  1"`). No incluye subdepartamentos |

La clasificación es la copiada de `arts` en la última carga de `bi_inventario_existencias`. Un filtro vacío (`familia=`) no filtra.

**Claves:** ninguna clave se rechaza por su largo. Todas (`numalm`, `familia`, `linea`, `categoria`, `depto`, `numprov`, `numart`) se recortan de espacios y se alinean a la derecha al ancho de su columna con `AlignR`; una clave más larga que la columna queda igual y simplemente no encuentra registros.

**`depto` está pensado para departamentos de nivel 1.** En SAIT el `valdep` de nivel 1 es `numdep` alineado a la derecha en 3 caracteres (`"1"` → `"  1"`, `"50"` → `" 50"`, ver [deptos](../../inventario/deptos/readme.md)). `valdep` mide 9 caracteres y `numdep` 11, lo que sugiere subdepartamentos de hasta 3 niveles, pero no se conoce la regla con la que SAIT arma el `valdep` de un subdepartamento. `depto` no la inventa ni la valida: el valor se alinea a 3 y se compara tal cual contra `valdep`, así que un subdepartamento (`1.1`) no encuentra registros.

`depto` usa la columna `valdep`, que se agregó a `bi_inventario_existencias`. Si la empresa todavía no tiene las tablas bi actualizadas responde 400:

```json
{"error": "bi_inventario.stockActual: el filtro depto no esta disponible: faltan columnas en las tablas bi; aplica las migraciones pendientes"}
```

Ejemplo: artículos de la línea `L1` en la sucursal 2

POST /api/v3/bi_inventario/1/stock_actual?linea=L1&numalm=2&limit=10

Campos
| Campo            | Tipo   | Significado                                                                             |
|------------------|--------|-----------------------------------------------------------------------------------------|
| numart           | string | Número de identificación del artículo                                                   |
| nombre           | string | Descripción / nombre del artículo (`arts.desc`); `"Articulo sin nombre"` si viene vacío |
| existencia_total | string | Suma de la existencia del artículo en los almacenes consultados                         |
| valor_total      | string | Suma de `existencia x costopro` de los renglones del artículo con existencia no negativa (4 decimales) |

Response (siscom, dic-2026, `limit=2`)
```json
{"result":[
  {"existencia_total":"50020.000","nombre":"FORMATO DEVOLUCION DE MERCANCIA","numart":"            IPH12114","valor_total":"32648.2000"},
  {"existencia_total":"16701.000","nombre":"FILTRO ACEITE CHECKER AUTOMOTRIZ  (PH7317)","numart":"               CH139","valor_total":"209380.9811"}
]}
```

---

### Valor por familia

POST /api/v3/bi_inventario/:pk/valor_familia?limit=..&offset=..&numalm=..&agrupar=..

Regresa la existencia total agrupada por familia de artículo (`bi_inventario_existencias.familia`), tomando el nombre de familia desde el catálogo `familias`, ordenado de mayor a menor existencia y, en empates, por código de familia. Con `numalm` solo se suman las existencias de esa sucursal.

Con `agrupar` se agrupa por otra clasificación del artículo con la misma lógica. Sin `agrupar` (o con `agrupar=familia`) la respuesta es la de siempre.

El valor no suma existencias negativas (por ejemplo, servicios como descuento o mano de obra, que se venden pero no se compran). `valor_total` es la suma de los renglones (artículo + almacén) del grupo con existencia mayor o igual a 0, igual que en [Stock actual](#stock-actual); `existencia_total` sí incluye las negativas.

filtros
| Filtro | Descripcion                                        |
|--------|----------------------------------------------------|
| limit  | (opcional) Cantidad de registros a tomar           |
| offset | (opcional) Tomar registros a partir del registro X |
| numalm | (opcional) Almacén/sucursal, igual que en [Stock actual](#stock-actual) |
| agrupar | (opcional) `familia` (default), `linea`, `categoria` o `depto`. Otro valor regresa 400 |

| agrupar   | Campo de la clave | Catálogo (clave, nombre)  | Sin clasificación | Nombre vacío en el catálogo |
|-----------|-------------------|---------------------------|-------------------|-----------------------------|
| familia   | `familia`         | `familias` (numfam, nomfam) | `"Sin familia"`   | `"Familia sin nombre"`      |
| linea     | `linea`           | `lineas` (numlin, nomlin)   | `"Sin línea"`     | `"Línea sin nombre"`        |
| categoria | `categoria`       | `catego` (numcat, nomcat)   | `"Sin categoría"` | `"Categoría sin nombre"`    |
| depto     | `depto` (es el `valdep`) | `deptos` (valdep, nomdep) | `"Sin departamento"` | `"Departamento sin nombre"` |

En todas las agrupaciones, incluida `familia`:
- Si la clave del artículo **no existe en el catálogo**, `nombre` es `""` (cadena vacía), no `null` ni `"... sin nombre"`.
- Si el artículo no existe en `arts` (su clasificación quedó NULL en la carga), se agrupa aparte con la clave `""` y `nombre` `""`. Es un grupo distinto del de `"Sin familia"` (clave vacía en `arts`), aunque los dos muestran la clave `""`.

`agrupar=depto` agrupa por departamento exacto (`valdep`, tal como viene de `arts`): si una empresa tuviera subdepartamentos, cada uno sería otro grupo (no se suman a su departamento de nivel 1). Si la empresa todavía no tiene la columna `valdep` en `bi_inventario_existencias` responde 400 (`agrupar=depto no esta disponible: faltan columnas en las tablas bi; aplica las migraciones pendientes`).

```json
{"error": "bi_inventario.valorPorFamilia: agrupar 'marca' no valido, opciones: categoria, depto, familia, linea"}
```

Campos
| Campo            | Tipo   | Significado                                                                                                                                      |
|------------------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| familia          | string | Número de identificación de la familia (con `agrupar`, el campo se llama `linea`, `categoria` o `depto`)                                         |
| nombre           | string | Nombre de la familia (`familias.nomfam`); `"Sin familia"` si `familia` viene vacía, `"Familia sin nombre"` si el nombre del catálogo está vacío, `""` si la clave no existe en el catálogo |
| existencia_total | string | Suma de la existencia de los artículos de esa familia en los almacenes consultados                                                               |
| valor_total      | string | Suma de `existencia x costopro` de los renglones de la familia con existencia no negativa (4 decimales)                                          |

**Decimales en `existencia_total`.** Es una suma de **unidades** (no de pesos), con 3 decimales (`decimal(14,3)` como `multialm.existencia`). Los decimales vienen de existencias fraccionarias reales de SAIT, no de redondeo: `bi_inventario_existencias` copia `multialm` tal cual y la suma en decimal es exacta. En `siscom` (dic-2026), 1,273 renglones de 444 artículos tienen decimales. La mayoría son artículos que se venden por metro (`05729` CABLE INST #12 AMARILLO, 1,562.25 en la sucursal 1). Las fracciones más comunes son .5, .3, .9, .8 y .25. También hay piezas con milésimas que ya vienen así en `multialm` (`CC1` "INACTIVO", 8,239.002).

Response (siscom, dic-2026, `limit=2`)
```json
{"result":[
  {"existencia_total":"799575.056","familia":"","nombre":"Sin familia","valor_total":"38079873.6898"},
  {"existencia_total":"497505.230","familia":"  ELE","nombre":"ELECTRICO","valor_total":"9093978.6382"}
]}
```

POST /api/v3/bi_inventario/1/valor_familia?agrupar=linea&numalm=1&limit=2 (siscom, dic-2026)
```json
{"result":[
  {"existencia_total":"51575.590","linea":"TNLLO","nombre":"TORNILLOS","valor_total":"46583.8685"},
  {"existencia_total":"33761.470","linea":"01001","nombre":"CABLE INSTALACION 01 CIOSA","valor_total":"211791.1944"}
]}
```

---

### Top artículos vendidos

POST /api/v3/bi_inventario/:pk/top_articulos?ano=..&mes=..&limit=..&offset=..

Regresa los artículos con mayor cantidad vendida (ver [criterio de venta](#conceptos-generales)), junto con su nombre/descripción (tabla `arts`), ordenado de mayor a menor cantidad vendida.

También regresa con `cant_vend` en 0 los artículos que tuvieron movimientos de otro tipo en el periodo.

filtros
| Filtro | Descripcion                                                                    |
|--------|--------------------------------------------------------------------------------|
| 📅     | (obligatorio) [Filtros de fecha](#filtros-de-fecha) sobre `minv.fecha`         |
| limit  | (opcional) Cantidad de registros a tomar                                       |
| offset | (opcional) Tomar registros a partir del registro X                             |

Campos
| Campo     | Tipo   | Significado                                                                             |
|-----------|--------|-----------------------------------------------------------------------------------------|
| numart    | string | Número de identificación del artículo                                                   |
| nombre    | string | Descripción / nombre del artículo (`arts.desc`); `"Articulo sin nombre"` si viene vacío |
| cant_vend | float  | Suma de las unidades vendidas (`cant`, en valor absoluto) del artículo en el rango dado |

Response
```json
{
  "result": [
    { "numart": "  A102", "nombre": "TORNILLO 1/4 X 2", "cant_vend": "845.0000" },
    { "numart": "  B045", "nombre": "TUERCA HEXAGONAL 1/2", "cant_vend": "712.0000" },
    {}
  ]
}
```

---

### Valor de inventario por sucursal

POST /api/v3/bi_inventario/:pk/valor_sucursal?ano=..&mes=..&limit=..&offset=..

Regresa el valor de inventario (cantidad x costo) agrupado por almacén/sucursal, a partir de los movimientos de la tabla `minv` dentro del periodo, junto con el nombre del almacén (tabla `almacen`), ordenado por `numalm`.

filtros
| Filtro | Descripcion                                                                    |
|--------|--------------------------------------------------------------------------------|
| 📅     | (obligatorio) [Filtros de fecha](#filtros-de-fecha) sobre `minv.fecha`         |
| limit  | (opcional) Cantidad de registros a tomar           |
| offset | (opcional) Tomar registros a partir del registro X |

Campos
| Campo            | Tipo   | Significado                                                                  |
|------------------|--------|------------------------------------------------------------------------------|
| numalm           | string | Número de identificación del almacén/sucursal                                |
| nombre           | string | Nombre del almacén (`almacen.nomalm`); `"Almacen sin nombre"` si viene vacío |
| valor_inventario | float  | Suma de `cantidad x costo` de todos los artículos en ese almacén             |

Response
```json
{
  "result": [
    { "numalm": " 01", "nombre": "SUCURSAL CENTRO", "valor_inventario": "1250430.0000" },
    { "numalm": " 02", "nombre": "SUCURSAL NORTE", "valor_inventario": "685920.5000" },
    {}
  ]
}
```

---

### Índice de rotación

POST /api/v3/bi_inventario/:pk/indice_rotacion?ano=2025&mes=3

Calcula el índice de rotación de inventario y los días que tardaría en venderse el inventario promedio, dentro del periodo indicado con los [filtros de fecha](#filtros-de-fecha).

`indice_rotacion` = costo de ventas del periodo (ver [criterio de venta](#conceptos-generales)) / inventario promedio.
`dias_rotacion` = días del periodo entre `indice_rotacion`.

Si no hay ventas en el periodo, `costo_ventas` es 0 cuando hubo otros movimientos en `minv` y `NULL` (texto vacío en la respuesta) cuando no hubo ningún movimiento.

> El rango (fecha inicial, fecha final y cantidad de días) se resuelve con la tabla `fechas` a partir de los filtros enviados. Reemplaza al parámetro `periodo=mes|anio`, que ya no se acepta.

> El inventario promedio es el promedio del valor total de inventario de los cortes de `bi_inventario_existencias_hist` (un corte por fin de mes, más el día de la última carga) desde el día anterior a la fecha inicial hasta la fecha final. Así se incluye el corte de fin del mes anterior como inventario inicial: para marzo se promedian los cortes del 28/29 de febrero y del 31 de marzo.
>
> Si no hay cortes en ese rango (por ejemplo, periodos anteriores a que se empezara a guardar el historial), se usa el valor **actual** del inventario (`bi_inventario_existencias`).

El valor no suma existencias negativas (por ejemplo, servicios como descuento o mano de obra, que se venden pero no se compran), igual que [Totales](#totales): el valor actual deja en 0 cada renglón (artículo + almacén) con existencia negativa y cada corte de `bi_inventario_existencias_hist` se guarda así al cargarlo. Los cortes guardados antes de este cambio conservan su valor anterior (con negativos) hasta que se borran o se recargan. En `siscom`, septiembre de 2026 (sin cortes, valor actual) pasó de `-0.04257651` / `-704.6139` días a `0.08966892` / `334.5641` días.

#### Cómo se calcula

En palabras: se compara lo que costó lo vendido en el periodo contra lo que vale el inventario.

1. **Costo de ventas** (`costo_ventas`): cuánto costó la mercancía vendida en el periodo, a costo promedio (no a precio de venta). Es la suma de `costo_vend` de `bi_inventario_mov_dia`: facturas y notas de venta (`' F'`, `' N'`) con cantidad negativa, `abs(cant) × costopro` del movimiento.
2. **Inventario promedio** (`inventario_promedio`): cuánto vale el inventario, en pesos a costo. Es el promedio de los cortes de fin de mes del periodo (`fuente_inventario` = `cortes`; el día de la última carga también es un corte) o, si no hay cortes, el valor de hoy (`fuente_inventario` = `valor_actual`). Ver la nota de abajo.
3. **Índice** = costo de ventas ÷ inventario promedio: cuántas veces se vendió el inventario en el periodo.
4. **Días de rotación** = días del periodo (`dias`, días de calendario del rango) ÷ índice: cuántos días tardaría en venderse todo el inventario al ritmo de venta del periodo. Es lo mismo que `dias × inventario_promedio ÷ costo_ventas`.

Si el periodo termina después de hoy (hora de la Ciudad de México), se cuenta solo hasta hoy: `dias`, el costo de ventas y los cortes van del inicio del periodo a hoy. Por ejemplo, `ano=2026` consultado el 16 de diciembre cuenta 350 días, no 365; los 15 días que faltan no tienen ventas y harían crecer los días de rotación. Un periodo que empieza después de hoy da `dias` = 0 y sin resultado.

Ejemplo en `siscom`, septiembre de 2026 (30 días, sin cortes de fin de mes, se usa el valor de hoy):

- costo de ventas = $8,559,419.68
- inventario promedio = $95,455,816.62
- índice = 8,559,419.68 ÷ 95,455,816.62 = **0.0897**
- días = 30 ÷ 0.0897 = **334.6 días**

> Hoy el costo de ventas incluye artículos marcados como servicio (en septiembre de 2026 la mano de obra, artículo `18`, es el 10.5 %: $899,269.62) y facturas canceladas.

Campos
| Campo               | Tipo   | Significado                                                                                                                       |
|---------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------|
| indice_rotacion     | float  | Costo de ventas del periodo entre el inventario promedio                                                                          |
| dias_rotacion       | float  | Días que tardaría en venderse todo el inventario actual al ritmo de venta del periodo (`días del periodo / indice_rotacion`)       |
| costo_ventas        | float  | Costo de lo vendido en el periodo (numerador del índice)                                                                          |
| inventario_promedio | float  | Valor del inventario usado como denominador del índice                                                                            |
| dias                | int    | Días de calendario del periodo, contando el primero y el último; si el periodo termina después de hoy, solo hasta hoy             |
| fuente_inventario   | string | `cortes`: promedio de los cortes de `bi_inventario_existencias_hist` del periodo; `valor_actual`: no hubo cortes y se usó el valor de hoy |

Todos vienen como texto. Si no hubo ningún movimiento en el periodo, `costo_ventas`, `indice_rotacion` y `dias_rotacion` vienen como texto vacío (`""`).

Response (siscom, `ano=2026&mes=9`)
```json
{
  "result": {
    "indice_rotacion": "0.08966892",
    "dias_rotacion": "334.5641",
    "costo_ventas": "8559419.6797",
    "inventario_promedio": "95455816.62110000",
    "dias": "30",
    "fuente_inventario": "valor_actual"
  }
}
```

---

### Márgenes de ganancia

POST /api/v3/bi_inventario/:pk/margenes?ano=..&mes=..&limit=..&offset=..

Regresa unidades, ventas totales, costo total y ganancia por artículo (ver [criterio de venta](#conceptos-generales)), ordenado de mayor a menor ganancia. Agrupa `minv` por `numart` dentro del periodo: los artículos que solo tuvieron entradas regresan en 0.

filtros
| Filtro | Descripcion                                                                    |
|--------|--------------------------------------------------------------------------------|
| 📅     | (obligatorio) [Filtros de fecha](#filtros-de-fecha) sobre `minv.fecha`         |
| limit  | (opcional) Cantidad de registros a tomar                                       |
| offset | (opcional) Tomar registros a partir del registro X                             |

Campos
| Campo          | Tipo   | Significado                                                         |
|----------------|--------|---------------------------------------------------------------------|
| numart         | string | Número de identificación del artículo                               |
| unidades       | float  | Suma de la cantidad de las salidas (`abs(cant)` con `cant` negativo), las mismas que suman `ventas_totales` y `costo_total` |
| ventas_totales | float  | Suma de `cantidad vendida x precio` del artículo en el rango dado   |
| costo_total    | float  | Suma de `cantidad vendida x costopro` del artículo en el rango dado |
| ganancia       | float  | `ventas_totales - costo_total`                                      |

Response (siscom, `ano=2026&mes=9`, dos de los artículos)
```json
{
  "result": [
    { "numart": "                  5C", "unidades": "1422.000", "ventas_totales": "1183715.0109", "costo_total": "842759.2660", "ganancia": "340955.7449" },
    { "numart": "               CN36N", "unidades": "7734.000", "ventas_totales": "17036.6831", "costo_total": "6324.3383", "ganancia": "10712.3448" },
    {}
  ]
}
```

---

### Unidades vendidas por artículo

POST /api/v3/bi_inventario/:pk/unidades_vendidas?ano=..&mes=..&limit=..&offset=..

Regresa las unidades y el monto vendido agrupados por artículo (ver [criterio de venta](#conceptos-generales)), junto con su descripción (tabla `arts`), ordenado por `cant_vendida` de mayor a menor.

filtros
| Filtro | Descripcion                                                                    |
|--------|--------------------------------------------------------------------------------|
| 📅     | (obligatorio) [Filtros de fecha](#filtros-de-fecha) sobre `minv.fecha`         |
| limit  | (opcional) Cantidad de registros a tomar, default 15                           |
| offset | (opcional) Tomar registros a partir del registro X                             |

Campos
| Campo         | Tipo   | Significado                                                                   |
|---------------|--------|-------------------------------------------------------------------------------|
| numart        | string | Número de identificación del artículo                                         |
| desc          | string | Descripción del artículo (`arts.desc`)                                        |
| cant_vendida  | float  | Unidades vendidas netas: facturas y notas (`' F'`,`' N'`) menos devoluciones (`DV`,`DN`) |
| monto_vendido | float  | Monto vendido neto (`precio x cant`) de los mismos movimientos                           |

> En `minv` las ventas tienen `cant` negativa y las devoluciones positiva, por eso se regresa `-sum(cant)` y `-sum(precio*cant)`: una venta suma en positivo y una devolución resta. Un artículo con más devoluciones que ventas en el periodo regresa valores negativos.

Response
```json
{
  "result": [
    { "numart": "  A102", "desc": "TORNILLO 1/4 X 2", "cant_vendida": "845.0000", "monto_vendido": "4225.0000" },
    { "numart": "  B045", "desc": "TUERCA HEXAGONAL 1/2", "cant_vendida": "712.0000", "monto_vendido": "3560.0000" },
    {}
  ]
}
```

---

### Rango fini-ffin

[Total de unidades vendidas](#total-de-unidades-vendidas), [Alertas de inventario](#alertas-de-inventario), [Compras del periodo](#compras-del-periodo), [Aumentos de precio en compras](#aumentos-de-precio-en-compras) e [Historial mensual de precio](#historial-mensual-de-precio) no usan los [filtros de fecha](#filtros-de-fecha) de la tabla `fechas`. Solo reciben un rango:

| parametro | descripcion                                                                   |
|-----------|-------------------------------------------------------------------------------|
| fini      | Fecha inicial, inclusiva, en formato `YYYYMMDD` (ej. `20260401`)               |
| ffin      | Fecha final, inclusiva, en formato `YYYYMMDD` (ej. `20260430`)                 |

Ambas deben ser fechas reales (`20260231` no es válida) y `fini <= ffin`. Sin ninguna de las dos se usa el [periodo por default](#periodo-por-default); con solo una responde 400.

#### Periodo por default

Las rutas con periodo (las de [filtros de fecha](#filtros-de-fecha) 📅 y las de este rango) usan **los últimos 12 meses contando el mes actual** cuando no se envía **ningún** parámetro de fecha (`dia`, `semana`, `mes`, `trimestre`, `semestre`, `ano`, `fini`, `ffin`; vacíos cuentan como no enviados):

- `fini` = día 1 del mes de hace 11 meses; `ffin` = hoy. "Hoy" es la fecha en hora de la Ciudad de México, no la del servidor.
- Ejemplo: el 3-dic-2026 el periodo es del `20260101` al `20261203`; el 31-ene-2026, del `20250201` al `20260131`.
- Si se envía cualquier parámetro de fecha no se completa nada: se valida como siempre. Solo `fini` o solo `ffin` sigue siendo 400.
- No aplica a `totales`, que no recibe un periodo sino una fecha de corte (`fecha`).

Errores:
| HTTP | Cuándo                                                                                          |
|------|-------------------------------------------------------------------------------------------------|
| 400  | Solo una de `fini`/`ffin`, fechas inválidas, `fini > ffin`, `tipo` desconocido, `limit`/`offset` inválidos |
| 500  | Falla la consulta en la base de datos                                                           |

```json
{ "error": "bi_inventario.alertas: el parametro fini debe ser una fecha valida en formato YYYYMMDD" }
```

---

### Total de unidades vendidas

POST /api/v3/bi_inventario/:pk/unidades_vendidas_total?fini=20260401&ffin=20260430

Regresa el total de unidades vendidas en el [rango](#rango-fini-ffin), con el mismo criterio que [Top artículos vendidos](#top-articulos-vendidos): suma `abs(cant)` de los movimientos de factura (`' F'`) y nota de venta (`' N'`) de todos los artículos. Conserva las cantidades fraccionarias y regresa `0` si no hubo ventas. Coincide con la suma de `cant_vend` de `top_articulos` sin paginar para el mismo rango.

Campos
| Campo                   | Tipo  | Significado                              |
|-------------------------|-------|------------------------------------------|
| total_unidades_vendidas | float | Unidades vendidas en el rango (inclusivo) |

Response
```json
{
  "result": {
    "total_unidades_vendidas": 1240
  }
}
```

---

### Alertas de inventario

POST /api/v3/bi_inventario/:pk/alertas?fini=20260401&ffin=20260430&tipo=..&dias_cobertura=..&limit=..&offset=..

Cruza la existencia **actual** de cada artículo (suma de todos los almacenes en `bi_inventario_existencias`, igual que [Stock actual](#stock-actual)) con sus unidades vendidas en el [rango](#rango-fini-ffin) (`cant_vend` de `bi_inventario_mov`, mismo criterio que [Total de unidades vendidas](#total-de-unidades-vendidas)). Existencias y ventas se agrupan por artículo antes de cruzarse, para no multiplicar filas. Solo considera artículos con registro en `bi_inventario_existencias`. Si un artículo no tuvo ventas en el rango, sus ventas cuentan como 0.

`dias_periodo` son los días calendario del rango, incluyendo ambos extremos.

Cada artículo queda como máximo en una alerta, evaluadas en este orden:

| tipo           | Condición                                                                                             |
|----------------|-------------------------------------------------------------------------------------------------------|
| stock_negativo | `existencia_total < 0`, sin importar las ventas                                                        |
| sin_ventas     | `existencia_total > 0` y `unidades_vendidas = 0`                                                       |
| cobertura_baja | `existencia_total >= 0`, `unidades_vendidas > 0` y cobertura **estrictamente menor a `dias_cobertura`** (default 14 días) |

Cobertura = `existencia_total × dias_periodo ÷ unidades_vendidas`. La comparación contra `dias_cobertura` se hace con el valor sin redondear (con el default, una cobertura de exactamente 14 días no genera alerta). Con existencia 0 y ventas positivas, la cobertura es 0.

filtros
| Filtro    | Descripcion                                                                                           |
|-----------|-------------------------------------------------------------------------------------------------------|
| fini/ffin | [Rango de fechas](#rango-fini-ffin); sin ellas, los últimos 12 meses                                  |
| tipo      | (opcional) `stock_negativo`, `sin_ventas` o `cobertura_baja`. Sin `tipo` regresa solo el resumen        |
| dias_cobertura | (opcional) Entero mayor a 0, días debajo de los cuales hay `cobertura_baja`. Default 14. Aplica al resumen y al detalle; vacío = default |
| limit     | (opcional) Entero mayor a 0, cantidad de artículos del detalle. Default 10                             |
| offset    | (opcional) Entero mayor o igual a 0, tomar artículos a partir del registro X. Default 0                |

Un `dias_cobertura` que no sea entero mayor a 0 (`0`, `-3`, `1.5`, `abc`) regresa 400:

```json
{"error": "bi_inventario.alertas: dias_cobertura debe ser un entero mayor a 0"}
```

Ejemplo: cobertura baja con umbral de 30 días

POST /api/v3/bi_inventario/1/alertas?fini=20260401&ffin=20260430&tipo=cobertura_baja&dias_cobertura=30

#### Resumen (sin tipo)

POST /api/v3/bi_inventario/1/alertas?fini=20260401&ffin=20260430

Cada conteo es de artículos distintos. Las alertas sin artículos regresan 0.

| Campo        | Tipo | Significado                                   |
|--------------|------|-----------------------------------------------|
| dias_periodo | int  | Días calendario del rango (incluye ambos extremos) |
| conteos      | obj  | Cantidad de artículos en cada tipo de alerta  |

Response
```json
{
  "result": {
    "dias_periodo": 30,
    "conteos": {
      "cobertura_baja": 18,
      "sin_ventas": 42,
      "stock_negativo": 3
    }
  }
}
```

#### Detalle (con tipo)

POST /api/v3/bi_inventario/1/alertas?fini=20260401&ffin=20260430&tipo=cobertura_baja&limit=10&offset=0

Detalle paginado de la alerta, ordenado por `numart`. `total` es la cantidad de artículos de la alerta antes de aplicar `limit` y `offset`. Una página fuera de rango regresa `articulos: []`.

| Campo                         | Tipo   | Significado                                                                                      |
|-------------------------------|--------|--------------------------------------------------------------------------------------------------|
| tipo                          | string | Tipo de alerta consultado                                                                        |
| total                         | int    | Artículos de la alerta sin paginar                                                               |
| limit / offset                | int    | Paginación aplicada                                                                              |
| articulos[].numart            | string | Número de identificación del artículo                                                            |
| articulos[].nombre            | string | Descripción del artículo (`arts.desc`); `"Articulo sin nombre"` si viene vacío o no existe en `arts` |
| articulos[].existencia_total  | float  | Existencia actual sumada en todos los almacenes                                                  |
| articulos[].unidades_vendidas | float  | Unidades vendidas en el rango                                                                    |
| articulos[].dias_cobertura    | float  | Cobertura redondeada a 2 decimales; `null` en `sin_ventas` y `stock_negativo`                    |

Response
```json
{
  "result": {
    "tipo": "cobertura_baja",
    "total": 18,
    "limit": 10,
    "offset": 0,
    "articulos": [
      {
        "numart": "A102",
        "nombre": "TORNILLO 1/4 X 2",
        "existencia_total": 20,
        "unidades_vendidas": 60,
        "dias_cobertura": 10
      }
    ]
  }
}
```

---

### Compras del periodo

POST /api/v3/bi_inventario/:pk/compras_periodo?fini=20260101&ffin=20260103&groupby=dia&numalm=1&numprov=123

Datos de la gráfica "Compras del periodo": importes de compras, devoluciones de compra y neto en MXN del rango `fini`-`ffin`, agrupados por calendario igual que "Ventas totales" (`GET /bi/ventas/empresa`). Incluye un resumen del rango y el neto del periodo anterior para el comparativo. Lee directamente la tabla `docum` (no usa tablas BI pre-agregadas), por lo que refleja los documentos al momento de la consulta.

filtros
| Filtro  | Descripcion                                                                                                      |
|---------|------------------------------------------------------------------------------------------------------------------|
| fini    | Fecha inicial, inclusiva, `YYYYMMDD`. Mismas validaciones que el [rango fini-ffin](#rango-fini-ffin); sin fechas, los últimos 12 meses |
| ffin    | Fecha final, inclusiva, `YYYYMMDD`                                                                               |
| groupby | (opcional) `dia`, `semana`, `mes`, `trimestre`, `semestre` o `ano`. Default `mes`. Se escribe en minúsculas       |
| numalm  | (opcional) Almacén/sucursal. Se alinea a la derecha a 2 caracteres (`1` y `" 1"` son lo mismo)                    |
| numprov | (opcional) Proveedor. Se alinea a la derecha a 5 caracteres (`123` y `"  123"` son lo mismo)                      |

#### Documentos que se consideran

| Concepto     | Documentos de `docum`                                         |
|--------------|---------------------------------------------------------------|
| compras      | `tipodoc = ' C'` (compras)                                    |
| devoluciones | `tipodoc = 'DC'` (devoluciones de compra)                     |
| fuera        | `tipodoc = ' O'` (órdenes de compra) y cualquier otro tipodoc |
| fuera        | Documentos cancelados: `status = 1`. `status` vacío (`NULL`) u otro valor cuenta como vigente |

La fecha que se usa es `docum.fecha` (fecha de registro del documento, la misma de los filtros `fecha1`/`fecha2` de `GET /compras`).

#### Importes

- **Total del documento**: `importe + impuesto1 + impuesto2 - descuento`, igual que `GET /compras?totalizar=true`. Incluye impuestos y descuentos del documento; no resta `descuentog`.
- **Conversión a MXN**: si `divisa = 'P'` el total se toma tal cual; con cualquier otra divisa se multiplica por el tipo de cambio del documento (`tc`), igual que la totalización de compras.
- **Redondeo**: el total en MXN de cada documento se redondea a centavos (`ROUND(..., 2)` de MySQL).
- `compras` y `devoluciones` se regresan en positivo (las devoluciones se guardan en positivo en `docum`) y `neto = compras - devoluciones`, por lo que las devoluciones se restan una sola vez. El neto puede ser negativo.
- `documentos` cuenta las compras y devoluciones vigentes incluidas en los importes.

#### Agrupación

Los intervalos salen de la tabla `fechas`, con las mismas columnas que `GET /bi/ventas/empresa`:

| groupby   | Intervalo                                                                                                        |
|-----------|------------------------------------------------------------------------------------------------------------------|
| dia       | Un día                                                                                                           |
| semana    | `ano` + `semana`, donde `semana = WEEK(fecha)` de MySQL (empieza en domingo, de 0 a 53). La semana que cruza de diciembre a enero se parte en dos intervalos, uno por año (ej. `20251228-20251231` y `20260101-20260103`) |
| mes       | `ano` + `mes`                                                                                                    |
| trimestre | `ano` + `trimestre` (enero-marzo, abril-junio, julio-septiembre, octubre-diciembre)                               |
| semestre  | `ano` + `semestre` (enero-junio, julio-diciembre)                                                                |
| ano       | `ano`                                                                                                            |

- Regresa una fila por cada intervalo que toca el rango, en orden cronológico, incluyendo los intervalos sin movimientos (importes y documentos en `0`).
- `fini`/`ffin` de cada fila son los días que realmente se consideran: el primer y el último intervalo se recortan al rango solicitado. Los intervalos son continuos, sin huecos ni traslapes.

#### Periodo anterior

Es el rango inmediatamente anterior con la misma cantidad de días calendario: termina el día previo a `fini`. Ejemplos:

| Periodo consultado      | Periodo anterior        |
|-------------------------|-------------------------|
| `20260101` - `20260103` | `20251229` - `20251231` |
| `20240301` - `20240331` | `20240130` - `20240229` |
| `20260101` - `20261231` | `20250101` - `20251231` |

Usa los mismos filtros (`numalm`, `numprov`), tipos de documento, cancelaciones y reglas de importes. Solo regresa el neto: el porcentaje de cambio (y el caso de neto anterior en `0`) lo resuelve el frontend.

#### Errores

| HTTP | Cuándo                                                                                                    |
|------|-----------------------------------------------------------------------------------------------------------|
| 400  | Solo una de `fini`/`ffin`, fechas inválidas, `fini > ffin`, `groupby` no válido                          |
| 500  | Falla la consulta en la base de datos                                                                     |

```json
{ "error": "bi_inventario.comprasPeriodo: groupby 'quincena' no valido, opciones: dia, semana, mes, trimestre, semestre, ano" }
```

#### Respuesta

Campos
| Campo                    | Tipo   | Significado                                                       |
|--------------------------|--------|-------------------------------------------------------------------|
| moneda                   | string | Siempre `MXN`                                                     |
| agrupacion               | string | `groupby` aplicado                                                |
| periodo.fini / ffin      | string | Rango consultado, `YYYYMMDD`                                      |
| resumen                  | objeto | Suma de todos los intervalos (mismos campos que cada intervalo, sin fechas) |
| periodo_anterior.fini / ffin | string | Rango anterior, `YYYYMMDD`                                    |
| periodo_anterior.neto    | number | Neto del rango anterior                                           |
| periodos[].fini / ffin   | string | Días considerados del intervalo, `YYYYMMDD`                       |
| periodos[].compras       | number | Compras en MXN                                                    |
| periodos[].devoluciones  | number | Devoluciones de compra en MXN, en positivo                        |
| periodos[].neto          | number | `compras - devoluciones`                                          |
| periodos[].documentos    | int    | Compras y devoluciones vigentes del intervalo                     |

Los importes son números con hasta 2 decimales. Cada elemento de `periodos` es una barra de la gráfica y la estructura es la misma para todas las agrupaciones.

POST /api/v3/bi_inventario/1/compras_periodo?fini=20260101&ffin=20260103&groupby=dia
```json
{
  "result": {
    "moneda": "MXN",
    "agrupacion": "dia",
    "periodo": { "fini": "20260101", "ffin": "20260103" },
    "resumen": { "compras": 6000, "devoluciones": 300, "neto": 5700, "documentos": 8 },
    "periodo_anterior": { "fini": "20251229", "ffin": "20251231", "neto": 5000 },
    "periodos": [
      { "fini": "20260101", "ffin": "20260101", "compras": 2000, "devoluciones": 100, "neto": 1900, "documentos": 3 },
      { "fini": "20260102", "ffin": "20260102", "compras": 2500, "devoluciones": 0, "neto": 2500, "documentos": 2 },
      { "fini": "20260103", "ffin": "20260103", "compras": 1500, "devoluciones": 200, "neto": 1300, "documentos": 3 }
    ]
  }
}
```

POST /api/v3/bi_inventario/1/compras_periodo?fini=20251215&ffin=20260210&groupby=mes
```json
{
  "result": {
    "moneda": "MXN",
    "agrupacion": "mes",
    "periodo": { "fini": "20251215", "ffin": "20260210" },
    "resumen": { "compras": 4878.88, "devoluciones": 3316, "neto": 1562.88, "documentos": 12 },
    "periodo_anterior": { "fini": "20251018", "ffin": "20251214", "neto": 0 },
    "periodos": [
      { "fini": "20251215", "ffin": "20251231", "compras": 1499, "devoluciones": 200, "neto": 1299, "documentos": 3 },
      { "fini": "20260101", "ffin": "20260131", "compras": 3379.88, "devoluciones": 3116, "neto": 263.88, "documentos": 9 },
      { "fini": "20260201", "ffin": "20260210", "compras": 0, "devoluciones": 0, "neto": 0, "documentos": 0 }
    ]
  }
}
```

#### Rendimiento

- `docum` se filtra por `tipodoc IN (' C','DC')` y `fecha BETWEEN` sobre la columna sin funciones, para que MySQL pueda usar los index `tip_fec` / `alm_tip_fec` / `fecha`. No se fuerza un index porque no todas las bases lo tienen.
- Los documentos se agregan por día antes de cruzarse con `fechas` (una fila por fecha en cada lado), por lo que el join no duplica documentos. `fechas` se filtra por su llave primaria (`id` = `YYYYMMDD`).
- El periodo anterior es una sola consulta de suma sobre `docum` con el mismo filtro.

---

### Existencias fuera de limites

POST /api/v3/bi_inventario/:pk/reposicion?limit=10&offset=0&estado=agotado&numalm=..&numart=..&q=..&incluir_sin_limites=false

Datos de la tarjeta "Existencias fuera de límites": combinaciones **artículo + sucursal** de `multialm` cuya existencia está agotada, bajo el mínimo o arriba del máximo. Es inventario actual, no recibe fechas. Los `NULL` de existencia, mínimo y máximo se toman como `0`.

| estado          | Condición                                    |
|-----------------|----------------------------------------------|
| agotado         | `existencia <= 0`                            |
| bajo_minimo     | mínimo > 0 y `existencia < minimo`           |
| sobreinventario | máximo > 0 y `existencia > maximo`           |

filtros
| Filtro | Descripcion                                                                                     |
|--------|-------------------------------------------------------------------------------------------------|
| limit  | (opcional) 1 a 100. Default 10                                                                  |
| offset | (opcional) Registros a saltar. Default 0. Negativo regresa 400 (`bi_inventario.reposicion: offset debe ser un entero mayor o igual a 0`) |
| estado | (opcional) `agotado`, `bajo_minimo` o `sobreinventario`. Omitido: los tres                       |
| numalm | (opcional) Almacén exacto, se alinea a 2 caracteres                                             |
| numart | (opcional) Artículo exacto, se alinea a 20 caracteres                                           |
| q      | (opcional) Cada palabra debe aparecer en el código o nombre del artículo o de la sucursal       |
| incluir_sin_limites | (opcional) `true` incluye combinaciones sin mínimo ni máximo positivos. Default `false` |

- `resumen` son los conteos por estado **sin** aplicar `estado`, para que la tarjeta no cambie al seleccionar uno.
- `total` es el conteo con todos los filtros, para paginar; `hay_mas = offset + filas < total`.
- Orden: `agotado`, `bajo_minimo`, `sobreinventario` y dentro de cada uno por `numart`, `numalm`.
- `sucursal` es `almacen.nomalm` o `"Almacén {numalm}"` si no existe o está vacío, igual que `nomalm` en `GET /existencias/:numart`.

Response (HTTP 201)
```json
{"result":{"limit":10,"offset":0,"total":23,"hay_mas":true,
 "resumen":{"total":23,"agotados":3,"bajo_minimo":5,"sobreinventario":15},
 "filas":[
  {"numart":"700795083447","nombre":"PINTURA BERELINTE AZUL REY 834  LITRO","numalm":"2","sucursal":"Almacen 2","existencia":0,"minimo":1,"maximo":6,"estado":"agotado"},
  {"numart":"WTH1","nombre":"ANTICONGELANTE DILUIDO 30% ROSA GALO","numalm":"1","sucursal":"Almacen 1","existencia":2,"minimo":240,"maximo":500,"estado":"bajo_minimo"}
 ]}}
```

#### Pruebas

`bi/inventario/*_test.go`. Las pruebas de integración crean una base de datos temporal y requieren `SAITNUBE_TEST_DSN`:

```sh
cd src
SAITNUBE_TEST_DSN='usuario:password@tcp(127.0.0.1:3306)/' go test ./bi/inventario/ -v
```

---

### Aumentos de precio en compras

POST /api/v3/bi_inventario/:pk/aumentos_precio?fini=20260201&ffin=20260228&numprov=..&numart=..&q=..&solo_aumentos=..&limit=..&offset=..

Responde como las demás acciones (HTTP 201); ya no tiene ruta GET.

Regresa **una fila por artículo**: su última compra válida entre `fini` y `ffin` (`compra_actual`) y su **penúltima** compra (`compra_anterior`), de **cualquier proveedor** y sucursal, aunque sea anterior a `fini`. Cada compra trae su proveedor. Regresa aumentos, disminuciones y precios sin cambio; con `solo_aumentos=true` solo los aumentos.

| Filtro  | Descripcion                                                                                   |
|---------|-----------------------------------------------------------------------------------------------|
| fini    | [Rango](#rango-fini-ffin) `YYYYMMDD`. Solo se aplica a la fecha de la compra actual. Sin fechas, los últimos 12 meses |
| ffin    | [Rango](#rango-fini-ffin) `YYYYMMDD`. Se ignoran las compras posteriores                      |
| numart  | (opcional) Artículo (`minv.numart`), se alinea a 20 caracteres. Vacío = todos                  |
| numalm  | (ignorado) Ya no filtra ni se valida; se acepta para no romper al frontend mientras se actualiza |
| numprov | (opcional) Proveedor (`minv.numprov`), se alinea a 5 caracteres. Vacío = todos. Considera **solo las compras de ese proveedor**: la última, la penúltima y `compras_rango` son las de ese proveedor |
| solo_aumentos | (opcional) `true` deja solo las filas cuyo costo actual es **mayor** que el de `compra_anterior` (los dos redondeados a 6 decimales, como se regresan). Sin penúltima compra o con el mismo costo no es aumento. Otro valor o sin el parámetro: todas las filas |
| q       | (opcional) Búsqueda: cada palabra (separadas por espacios) debe aparecer en la clave o descripción del artículo o en la clave o nombre del proveedor **de la compra actual** (no el de la penúltima), sin importar mayúsculas. Varias palabras = todas deben aparecer (AND), igual que `q` en `reposicion`. `%` y `_` se buscan literales; el texto va siempre como parámetro (`?`) |
| limit   | (opcional) Entero mayor a 0: cantidad de filas a regresar. Sin `limit` regresa todas. `0`, negativo o no numérico regresa 400 (`limit debe ser un entero mayor a 0`) |
| offset  | (opcional) Entero mayor o igual a 0: filas a saltar. Default 0. Negativo o no numérico regresa 400 (`offset debe ser un entero mayor o igual a 0`) |

#### Origen

```
minv i                                                  -- partidas de compra
  INNER JOIN arts a      ON a.numart = i.numart         -- nombre y unidad del articulo
  LEFT JOIN provedor p   ON p.numprov = i.numprov       -- proveedor de cada compra, no arts.numprov
  LEFT JOIN almacen al   ON al.numalm = i.numalm        -- sucursal de la ultima compra
```

- Compras válidas, en la última y en la penúltima: `i.tipodoc = ' C'`, `i.cant > 0` y `i.costo > 0`, sin cancelar. Quedan fuera órdenes, devoluciones (`'DC'`), ventas, las partidas con cantidad negativa (devoluciones dentro de una compra: 4,001 en `siscom`) y las partidas sin costo positivo. La `'C'` alineada a la izquierda no se lee (`siscom` no tiene ninguna; `historial_precio` sí la acepta).
- Canceladas: una compra cancelada **se queda** en `minv` como `' C'`; su cancelación agrega un `'CC'` con el mismo `numdoc`, cantidades contrarias y la fecha de la cancelación. Una compra cuenta si **no** existe un `'CC'` con su `numdoc`. Se revisa en la última, en la penúltima y en `compras_rango`.
- Última compra: la más reciente del rango por `fecha DESC, numdoc DESC`.
- Penúltima compra: la compra válida anterior a la última en ese orden. Si hay otra compra el **mismo día** (otro documento), esa es la penúltima. Puede ser de otro proveedor, de otra sucursal o de años atrás.
- Partidas del mismo artículo en un documento se consolidan: `cantidad = SUM(cant)` y costo `SUM(cant * costo) / SUM(cant)`, solo con sus partidas válidas.
- Un artículo que no existe en `arts` no se regresa. Una sucursal que no existe en `almacen` se regresa con `sucursal: "Sucursal sin nombre"`.
- Proveedor fuera del catálogo: `proveedor: "Proveedor sin nombre"`. Sin proveedor (`numprov` vacío o `NULL`): `numprov: ""` y `proveedor: "Sin proveedor"`. Aplica a las dos compras.
- `fecha` es `minv.fecha`: la fecha de **entrada al inventario**, que puede ser posterior a la del documento de compra.
- `unidad` es `arts.unidad` sin espacios: la unidad base del artículo, en la que `minv` guarda cantidad y costo. Solo es dato, no filtra.

#### Costo unitario (`costo_unitario_mxn`)

`minv.costo` redondeado a 6 decimales: costo de adquisición por unidad base, neto de descuentos, sin IVA ni IEPS, en MXN.

- SAIT ya aplica el descuento de la partida. En `siscom`, por documento, `SUM(cant * costo)` de `minv` es igual a `importe - descuento` de la compra. El descuento global (`descuentog`) no se pudo comprobar: todas las compras de `siscom` lo tienen en 0.
- En una compra en dólares SAIT ya guarda el costo convertido a MXN en `costo` (la otra moneda va en `costodls`, ver `inventario/movinv`). No se pudo comprobar con datos: `siscom` no tiene compras en dólares con tipo de cambio mayor a 1.
- `minv.costo` tiene 5 decimales.
- No se usan `costodls`, `costo2` ni `costopro`. Las partidas con costo `<= 0` o `NULL` no se consideran, así que `costo_unitario_mxn` siempre trae valor.

#### Respuesta

`{"result": {"total": N, "filas": [...]}}`, igual que [reposicion](#existencias-fuera-de-limites):

- `total`: cuántos artículos cumplen el periodo y los filtros (`numart`, `numprov`, `solo_aumentos`, `q`), **sin** tomar en cuenta `limit`/`offset`. Sin `limit` es igual al largo de `filas`.
- `filas`: los comparativos de la página, uno por artículo, con estos campos:

| Campo                         | Origen                                                     |
|-------------------------------|------------------------------------------------------------|
| id                            | `precio-{numart}`, estable por artículo                    |
| numart / articulo             | `minv.numart` / `arts.desc`                                |
| numprov / proveedor           | Los de `compra_actual` (se quedan en la fila para no romper al frontend) |
| numalm / sucursal             | `minv.numalm` / `almacen.nomalm` de la compra actual, `"Sucursal sin nombre"` si no está en el catálogo |
| unidad                        | `arts.unidad`                                              |
| compra_*.fecha                | `minv.fecha`, fecha de entrada al inventario (`YYYY-MM-DD`) |
| compra_*.folio                | `C-{numdoc}` sin espacios, ej. `C-E3613`                   |
| compra_*.numprov / proveedor  | Proveedor de esa compra: `minv.numprov` / `provedor.nomprov`, `"Proveedor sin nombre"` si no está en el catálogo, `"Sin proveedor"` si es vacío o `NULL` |
| compra_*.cantidad             | Cantidad comprada del artículo en el documento             |
| compra_*.costo_unitario_mxn   | Costo unitario neto en MXN                                 |
| compras_rango                 | Documentos de compra del artículo entre `fini` y `ffin`, de todos los proveedores (con `numprov`, solo de ese proveedor) |
| cambio_pct                    | `(costo actual / costo penúltimo - 1) * 100`, 2 decimales; `null` si no hay penúltima compra |

Las claves se regresan como texto sin alinear. `compra_anterior` es `null` si no hay compra previa. Sin resultados regresa `{"result":{"filas":[],"total":0}}`.

**Orden y paginación.** Las filas salen ordenadas por `numart` (la clave alineada como en SAIT). Hay una sola fila por artículo, así que el orden es total y `limit`/`offset` no repiten ni saltan filas entre páginas. `limit`/`offset` se aplican al final, después de `q` y `solo_aumentos`. La consulta procesa el rango completo en cada página; paginar no la hace más rápida.

**Cálculo de `total`.** `COUNT(*) OVER ()` en la misma consulta: se evalúa sobre todas las filas que pasan los filtros, antes de `LIMIT`/`OFFSET`, así que cada página lo trae sin costo de otra lectura. Si `offset` pasa del final (no regresa filas de donde leerlo), se cuenta aparte con `COUNT(*)` sobre la misma consulta sin `LIMIT`; solo en ese caso se procesa el rango dos veces. Cada sentencia tiene el límite de 50 s.

Response (HTTP 201), `siscom` con `fini=20251001&ffin=20260930&numart=31336`
```json
{"result":{"total":1,"filas":[
 {"id":"precio-31336","numart":"31336","articulo":"TAPON GATES RADIADOR 16 LBS. CHICO",
  "numprov":"ATM1","proveedor":"AUTOTODO MEXICANA SA DE CV","numalm":"4","sucursal":"PUERTA ORIENTE","unidad":"PZA",
  "compra_anterior":{"fecha":"2026-09-16","folio":"C-B22379","numprov":"GMM","proveedor":"GRUPO MORSA DE MEXICO",
                     "cantidad":6,"costo_unitario_mxn":68.82},
  "compra_actual":{"fecha":"2026-09-18","folio":"C-D18471","numprov":"ATM1","proveedor":"AUTOTODO MEXICANA SA DE CV",
                   "cantidad":6,"costo_unitario_mxn":65.5092},
  "compras_rango":31,"cambio_pct":-4.81}
]}}
```

Errores
| HTTP | Causa                                                                                        |
|------|----------------------------------------------------------------------------------------------|
| 400  | Solo una de `fini`/`ffin`, fechas inválidas, `fini > ffin`, `limit`/`offset` inválidos. `numprov` y `numart` más largos que su columna no se rechazan: no encuentran registros |
| 400  | La consulta pasó de 50 s (`max_statement_time` de MariaDB, error 1969): `{"error":"bi_inventario.aumentosPrecio: La consulta tardó demasiado; reduce el rango de fechas o filtra por proveedor o artículo"}`. MariaDB detiene la consulta |
| 500  | Falta el índice `idx_minv_c3` (la base no tiene la migración `202612071200_idx_minv_c3`): `{"error":"bi_inventario.aumentosPrecio: falta el indice idx_minv_c3 en minv; aplica las migraciones de la base de datos"}` |
| 500  | Otro error de base de datos: `{"error":"bi_inventario.aumentosPrecio: error al consultar la base de datos"}`; el detalle queda en el log |

#### Cálculo

Parte de la consulta de Oto (la última compra por artículo con `ROW_NUMBER` y una subconsulta por artículo para la anterior, sobre el índice `idx_minv_c3 (tipodoc, numart, fecha, costo)`) y le aplica las reglas de compra válida en todas sus lecturas:

1. `compras`: partidas válidas del rango por `tip_fec` (con `numart`, por `idx_minv_c3`). `ROW_NUMBER` por artículo toma la última; `compras_rango` cuenta documentos distintos.
2. `ultimas`: por artículo, la fecha de la penúltima compra: subconsulta por `idx_minv_c3` con `ORDER BY fecha DESC LIMIT 1`, que se detiene en la primera compra válida. Se materializa para que la subconsulta corra una vez por artículo.
3. `con_anterior`: en esa fecha, el documento de la penúltima (el `numdoc` mayor antes de la última).
4. Cantidad y costo de los dos documentos por `idx_minv_c3` (artículo + fecha); al final, catálogos, `q`, `solo_aumentos` y `limit`/`offset`.

`ORDER BY fecha DESC` es el único orden que MariaDB sigue sin ordenar todas las compras del artículo (`minv` está particionada en 16); por eso el documento del mismo día se resuelve en un paso aparte. Con todas las reglas, la consulta de Oto tal cual (subconsulta con `ORDER BY` de varias columnas) tardaba 25 s en un año.

En `siscom` (8.8 M renglones de `minv`, 1.04 M de compras), mejor de 3 en caliente: un mes (sep-2026) ~1.2 s, 12 meses (default) ~5.1 s, año 2026 ~5.1 s, año 2025 ~7.1 s, `numprov` ~0.4 s, `numart` ~5 ms, `q` ~5 s (la búsqueda filtra al final). Todo el historial (`fini=20000101`) ~31 s, dentro del límite de 50 s (`limiteAumentosSeg`, menor que el timeout de 60 s del gateway).

Índice: `idx_minv_c3 (tipodoc, numart, fecha, costo)`, migración `database/migrations/202612071200_idx_minv_c3` (en línea: `ALGORITHM=INPLACE, LOCK=NONE`). En `siscom` se creó en ~29 s.

#### Cambio de contrato (una fila por artículo)

Antes había una fila por **artículo + proveedor**, con la compra anterior del mismo proveedor y el proveedor más barato. Ahora:

- **Una fila por artículo**; `compra_anterior` es la penúltima compra de **cualquier** proveedor. El `id` pasa de `precio-{numart}|{numprov}|{unidad}` a `precio-{numart}`.
- `compra_actual` y `compra_anterior` traen `numprov` y `proveedor`. `numprov`/`proveedor` de la fila son los de la compra actual.
- **Ya no hay `menor_costo`** (no aplica con una fila por artículo; el proveedor más barato está pendiente de definir).
- `cambio_pct_rango` (contra la compra anterior a `fini`) se reemplaza por **`cambio_pct`**, contra la penúltima compra.
- `numprov` ahora considera solo las compras de ese proveedor (antes solo filtraba las filas). `compras_rango` cuenta todas las compras del artículo.
- Orden: `numart` (antes `numart, numprov`).
- `result` deja de ser un arreglo: ahora es `{"total": N, "filas": [...]}` (pedido por Rubén), con el mismo formato que `reposicion`.
- La `'C'` alineada a la izquierda ya no se lee (no existe en `siscom`).
- Excluir canceladas en las dos compras, en `siscom` sep-2026: 448 de 3,454 artículos cambian. 24 desaparecen (su única compra del mes está cancelada), en 8 cambia la compra actual, en 165 la penúltima y en 251 solo `compras_rango`. Ejemplos: `MNR` (la compra `Z11541` del 28-sep está cancelada; la actual pasa a `E9189`) y `A88` (su penúltima era `A25952` de 2021, cancelada; queda sin penúltima).

Pruebas: `go test ./bi/inventario/ -run 'Aumentos|ClaveOpt|IdComparativo' -v` (ver [Pruebas](#pruebas)).

### Historial mensual de precio

POST /api/v3/bi_inventario/:pk/historial_precio?fini=20250101&ffin=20251231&numart=..&numprov=..

Responde como las demás acciones (HTTP 201); no tiene ruta GET. Para la gráfica de evolución de precios: en una sola consulta regresa, por mes, la **última compra** del artículo entre `fini` y `ffin`.

| Filtro  | Descripcion |
|---------|-------------|
| fini, ffin | [Rango](#rango-fini-ffin) `YYYYMMDD`; sin ellas, los últimos 12 meses |
| numart  | (obligatorio) Artículo (`minv.numart`), se alinea a 20 caracteres |
| numprov | (opcional) Proveedor de la compra, se alinea a 5 caracteres. Vacío = todos |

- Compras válidas `' C'` o `'C'` con cantidad y costo positivos y sin cancelar (`'CC'`), mismo [costo unitario](#costo-unitario-costo_unitario_mxn) que `aumentos_precio` y orden `fecha DESC, tipodoc DESC, numdoc DESC`; todas las sucursales juntas. Varias partidas del artículo en un documento se consolidan igual.
- Sin `numprov` regresa una serie por proveedor, ordenada por proveedor y mes. `unidad` es la de `arts` en todas las filas.
- `unidad` no es filtro (un parámetro `unidad` se ignora): la unidad es `arts.unidad`, una por artículo, y se regresa solo como dato. En `siscom` y `saitnube` ningún artículo tiene compras en más de una unidad: ninguna partida de compra de `movim` tiene unidad capturada (964,579 y 25,530 vacías) y `minv` no tiene columna de unidad.
- Los meses sin compras **no** se regresan; el frontend decide si deja el hueco o repite el último precio.
- No valida que el artículo o el proveedor existan en los catálogos: sin compras regresa `[]`.

Response (HTTP 201), `siscom` con `fini=20260701&ffin=20260930&numart=31336&numprov=SBM`
```json
{"result": [
  {"mes": "2026-07", "numprov": "SBM", "unidad": "PZA", "fecha": "2026-07-28", "folio": "C-C26165", "cantidad": 2, "costo_unitario_mxn": 66.924},
  {"mes": "2026-08", "numprov": "SBM", "unidad": "PZA", "fecha": "2026-08-25", "folio": "C-C26297", "cantidad": 2, "costo_unitario_mxn": 66.924},
  {"mes": "2026-09", "numprov": "SBM", "unidad": "PZA", "fecha": "2026-09-14", "folio": "C-A41522", "cantidad": 6, "costo_unitario_mxn": 66.924}
]}
```

Consulta: las partidas del artículo por `art_fec_cant` (`numart`, `fecha`), una fila por documento y `ROW_NUMBER` por proveedor y mes. En `siscom`, el artículo con más compras: un año ~0.15 s, todo el historial ~0.4 s. Usa el mismo límite de 50 s y el mismo error 400 que `aumentos_precio`.

#### Cambio de contrato (minv)

Antes se leía `docum` + `movim`; ahora solo `minv`:

- `fecha` y `mes` son los de entrada al inventario: una compra puede pasar al mes siguiente.
- `unidad` es `arts.unidad` y ya no separa series.
- Sin `hora`, el desempate del mismo día es `tipodoc, numdoc`.
- Ya no salen meses cuya última compra tenía costo `<= 0` o sin costo; ya no hay `costo_unitario_mxn: null`.
- Salen las compras de 2011–2018 de las sucursales 3 y 4 que solo están en `minv`.

Pruebas: `go test ./bi/inventario/ -run HistorialPrecio -v`.
