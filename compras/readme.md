## Compras

Rutas de compras (documentos de la tabla `docum`)

| Accion                         | Ruta                                            |
|--------------------------------|-------------------------------------------------|
| [Listar](#listar)              | GET   /api/v3/compras?filters...                |
| [Totales](#totales-de-compras) | GET   /api/v3/compras?totalizar=true&filters... |

---
### Listar

GET /api/v3/compras?filters...

Regresa los encabezados de los documentos de compra (sin partidas). Si no se envia `limit` se regresan todos los registros.

| Filtros   | significado                                         | Tipo de filtro         | Uso                                                                  |
|-----------|-----------------------------------------------------|------------------------|----------------------------------------------------------------------|
| offset    | A partir del registro a iniciar                     | despues de             | desde que registro empezar: offset=10                                |
| limit     | Cuantos registros obtener                           | cantidad               | cuantos registros recibir: limit=50                                  |
| tipodoc   | tipo de documento. Default `C` (compras)            | busqueda por exactitud | `C`=Compras, `DC`=Devoluciones de compra. Ver [tipodoc](#tipodoc)   |
| q         | Palabras a buscar (numdoc, refer, numprov, nomprov) | busqueda por similitud | traer compras donde numdoc,refer,numprov,nomprov sean similares a q=F-0098 |
| numdoc    | clave de compra                                     | busqueda por exactitud | traer compras cuando numdoc="A41512"                                 |
| numalm    | clave de almacen                                    | busqueda por exactitud | traer compras cuando numalm=" 1"                                     |
| numuser   | clave de usuario                                    | busqueda por exactitud | traer compras cuando numuser="  MSL"                                 |
| numprov   | clave de proveedor                                  | busqueda por exactitud | traer compras cuando numprov="  123"                                 |
| status    | status de la compra                                 | busqueda por exactitud | 1=canceladas, ""=todas las compras                                   |
| divisa    | divisa de la compra                                 | busqueda por exactitud | P=MXN, D=USD                                                         |
| fecha1    | traer las compras con fecha mayor o igual a fecha1  | busqueda mayor a       | traer compras con fecha de registro mayor a "2025-03-21"             |
| fecha2    | traer las compras con fecha menor o igual a fecha2  | busqueda menor a       | traer compras con fecha de registro menor a "2025-03-29"             |
| totalizar | regresar totales en lugar del listado               | totales                | ver [Totales de compras](#totales-de-compras)                        |
| format    | generar reporte en lugar de JSON (ignora limit y offset) | reporte           | pdf, xlsx                                                            |

#### tipodoc

| tipodoc | Documentos de `docum`                       |
|---------|---------------------------------------------|
| `C`     | Compras (`tipodoc = ' C'`). Es el default   |
| `DC`    | Devoluciones de compra (`tipodoc = 'DC'`)   |

- Sin `tipodoc` (o vacío) se listan solo compras.
- Se alinea a la derecha a 2 caracteres como en `docum`: `C`, `" C"` y `+C` en la URL (el `+` es un espacio) son lo mismo.
- Cualquier otro valor, incluidas las órdenes de compra (`O`), regresa 400:

```json
{ "error": "compras.List: tipodoc 'O' no valido, opciones: C (compras), DC (devoluciones de compra)" }
```

- Aplica igual al listado, a los [totales](#totales-de-compras) y al reporte PDF/XLSX.

Response
```json
[
  {
    "id": 1830021,
    "created": "2020-01-04 10:21:13",
    "updated": "2020-01-04 10:21:13",
    "tipodoc": " C",
    "numdoc": "    A41512",
    "status": "",
    "tc": "1",
    "fecha": "2020-01-04",
    "divisa": "P",
    "moneda": "MXN",
    "refer": "F-0098",
    "uuid": "1a2b3c4d-...",
    "importe": "8220.69",
    "impuesto1": "1315.31",
    "impuesto2": "0",
    "descuento": "0",
    "total": "9536",
    "total_mxn": "9536.000000",
    "numprov": "  123",
    "nomprov": "PROVEEDOR EJEMPLO SA DE CV"
  }
]
```

| Campo   | significado                                                         |
|---------|---------------------------------------------------------------------|
| refer   | numero de referencia / factura del proveedor                        |
| total   | importe + impuesto1 + impuesto2 - descuento - descuentog            |
| total_mxn | total convertido a MXN: `total * tc` si la divisa no es `P`       |

Con `format=pdf` o `format=xlsx` regresa el reporte con las columnas Fecha, Folio, Referencia, Proveedor, Moneda, Subtotal, Descuento, IVA, IEPS, Total y Total MXN, igual que el reporte de notas de credito. El titulo es "Reporte de Compras" o, con `tipodoc=DC`, "Reporte de Devoluciones de Compra". Los documentos cancelados (status 1 o 3) se marcan en color y no se suman en la fila de totales. En los filtros aparecen la sucursal y el proveedor con su nombre. Sin `order` (o con uno no permitido) el reporte sale ordenado por fecha y folio.

```json
{
  "archivo": "UEsDBBQACAAIAAAAAAAAAAAAAAAA...",
  "nombre": "xaxx010101000-reporte-de-compras-20261124-101500.xlsx"
}
```

---
### Totales de compras

Totales agrupados por Divisa, en el caso de la moneda "ZZZ" se refiere a la suma de los totales de todas las divisas convertidas a pesos mexicanos

GET /api/v3/compras?totalizar=true&filters...

Acepta los mismos filtros que [Listar](#listar), incluido `tipodoc`, excepto `limit` y `offset`.
Los documentos cancelados (status 1 o 3) cuentan en `items` pero no se suman; `status` vacío (`NULL`) cuenta como vigente y sí se suma.
Si se envia `onlyitems=true` solo regresa la cantidad de documentos: `{"items": "1203"}`.

Response
```json
{
  "total": {
    "descuento": 89865.61,
    "importe": 2002011.28,
    "impuesto1": 320321.8,
    "impuesto2": 0,
    "items": 1203,
    "moneda": "ZZZ",
    "total": 2232467.47
  },
  "totalesmoneda": [
    {
      "descuento": 314.15,
      "importe": 1915.33,
      "impuesto1": 306.45,
      "impuesto2": 0,
      "items": 3,
      "moneda": "DLS",
      "total": 1907.63
    },
    {
      "descuento": 84603.6,
      "importe": 1968700.12,
      "impuesto1": 314992.02,
      "impuesto2": 0,
      "items": 1200,
      "moneda": "MXN",
      "total": 2199088.54
    }
  ]
}
```
