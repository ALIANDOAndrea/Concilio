
- [HAVAS Afluencia (visor)](#adif-llegadas-trenes)
  - [Introducción](#introducción)
  - [Información de conexión](#información-de-conexión)
    - [Datos de conexiones](#datos-de-conexiones)
  - [Catálogo de datos:](#catálogo-de-datos)
  - [Metainformación](#metainformación)
    - [Frecuencia de actualización](#frecuencia-de-actualización)
    - [Se modifican registros a pasado](#se-modifican-registros-a-pasado)
    - [Se necesita tener registro de todos los cambios](#se-necesita-tener-registro-de-todos-los-cambios)
    - [Volumen de datos](#volumen-de-datos)

# HAVAS Afluencia (visor)

## Introducción

Estos datos se obtienen API REST de Havas. Los datos se obtienen en formato json. Tratan sobre la asistencia a los diferentes eventos en diferentes ubicaciones en la ciudad de Valencia. La documentación proporcionada por la fuente de datos se puede leer desde [aqui](#20250716_api_sit_afluencia.pdf)

## Información de conexión

Estos datos se obtienen API REST de Havas. Los datos se obtienen en formato json.

### Datos de conexiones

- URL de conexión: https://asociados.visitvalencia.com/ws/sit/afluencia
- Autenticación: Este servicio utiliza autenticación mediante Bearer Token
- Método: POST
- Encabezados requeridos:
  - Content-Type: application/json
  - Authorization: Bearer #####TOKEN#####
    > Nota: *El TOKEN lo guardamos en Keeper*
- Cuerpo de la petición (Body) : <br>
    { <br>
      &nbsp;&nbsp;&nbsp;&nbsp;"fecha_inicio": "2025-07-01",<br>
      &nbsp;&nbsp;&nbsp;&nbsp;"fecha_fin": "2025-07-10"<br>
    }
    > Nota: *Si no se envían fecha_inicio y fecha_fin, la API devolverá los datos por defecto según la configuración del servicio.*

## Catálogo de datos:

Formato de respuesta exitosa:

```json
{
  "ok": true,
  "items": [
    {
      "uuid": "027a1a96-9738-4429-b919-23ab747d7585",
      "titulo": "Trofeo SM La Reina y OWN Festival",
      "ubicacion": "RCNV y Feria VLC",
      "asistentes": "1000",
      "fecha_inicio": "2025-07-03 00:00:00",
      "fecha_fin": "2025-07-06 00:00:00",
      "categoria": "Eventos"
    }
 // ...
  ]
}
```
> Nota: *Si ok es false, la respuesta incluirá detalles del error*

| Campo         | Tipo   | Descripción                                         |
|---------------|--------|---------------------------------------------|
| uuid          | string | Identificador único del evento                      |
| titulo        | string | Nombre del evento |
| ubicacion     | string | Ubicación del evento (puede ser null) |
| asistentes    | string | Número de asistentes estimados |
| fecha_inicio  | string | Fecha de inicio en formato YYYY-MM-DD HH:MM:SS |
| fecha_fin     | string | Fecha de fin en formato YYYY-MM-DD HH:MM:SS |
| categoria     | string | Categoría del evento |


## Metainformación

### Frecuencia de actualización 

Todavía no tenemos información

### Se modifican registros a pasado

Todavía no tenemos información

### Se necesita tener registro de todos los cambios

No, no es necesario guardar el registro de todos los cambios, se dará por bueno siempre el último valor actualizado.

### Volumen de datos

Todavía no tenemos información
