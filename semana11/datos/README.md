# Base destino MediSur (cierre de la semana 10)

Es el resultado de ejecutar, sin modificarlo, el laboratorio dirigido de la semana 10 (`LAB-D10-FGD-2026II-ESTUDIANTE.ipynb`, versión de 100 minutos) sobre la base oficial `03_farmacia_medisur.db`. Incluye las dos corridas del ETL: la carga inicial y la repetición que no agrega filas.

Archivo: [`medisur_destino.db`](medisur_destino.db)  
SHA-256: `db3698cfaa533182889983d241fd52781c97696a9693bfd082a3a531525e7f3d`

El laboratorio de la semana 11 lo descarga automáticamente en su primera celda, de modo que el estudiante no repite el ETL.

## Contenido: 12 tablas y 89 columnas

| Grupo | Tablas | Columnas |
|---|---|---|
| Negocio | `sedes` (6 filas), `empleados` (40), `clientes` (202), `productos_servicios` (30), `operaciones` (987), `detalle_operacion` (2 489), `pagos` (977), `incidencias` (153) | 62 |
| Control del ETL | `etl_corridas` (2), `etl_log` (16), `rechazados` (112), `duplicados` (25) | 27 |

Los datos son ficticios. No forma parte de `casos/`: es el ejemplo guiado, no un caso asignable a un grupo.
