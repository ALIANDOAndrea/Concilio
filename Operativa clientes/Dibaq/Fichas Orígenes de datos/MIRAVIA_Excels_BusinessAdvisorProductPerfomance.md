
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

Estos datos tratan sobre los ingresos y ventas de la empresa DIBAQ en la plataforma MIRAVIA, con información relacionada sobre el producto y los compradores.

## Información de conexión

Los datos son proporcionados directamente desde Dibaq en formato .xls (hoja de Excel).

### Datos de conexiones

Si se intenta cargar los datos directamente en Power BI del archivo .xls que nos pasa DIBAQ, da error. Posibles causas:

Problema con el formato de la tabla de Excel original, tiene 5 filas extra antes de la tabla de datos. Se recomienda simplemente borrarlas, ya que la información que aparece no es relevante (podemos encontrarla fácilmente).

Problema con el tipo de archivo. Cambiar a .xlsx

## Catálogo de datos:


| Campo                           | Tipo           | Descripción | 
|---------------------------------|----------------|-------------|
| Nombre de producto              | String         | Nombre del producto. |
| ID producto                     | String         | Identificador único del producto. |
| Enlace                          | String         | URL Web del producto |
| Seller SKU                      | String         | Identificador único del vendedor?? (Es raro que sea único para cada producto). |
| SKU ID                          | String         | Identificador único adicional del producto. |
| Visitas a producto              | Número entero  | Nº de visitas que se han realizado al producto. |
| Visitas a página de producto    | Número entero  | Nº de visitas que se han realizado a la página donde se encuentra el producto. |
| Valor medio por comprador       | Número decimal | Importe medio que cada comprador ha gastado en el producto. |
| Usuarios con productos en cesta | Número entero  | Nº de usuarios que han tenido este producto en la cesta a lo largo del mes. |
| Unidades añadidas a la cesta    | Número entero  | Nº de unidades de este producto añadidas a la cesta a lo largo del mes. |
| Ratio de conversión de la cesta | Porcentaje     | Nº de unidades vendidas en comparación con el nº de unidades añadidas a la cesta. |
| 'Mis Favoritos'                 | Número entero  | Nº de unidades añadidas a favoritos. |
| Mis favoritos                   | Número entero  | (No sé la diferencia con el de arriba). | 
| Compradores                     | Número entero  | Nº de usuarios diferentes que han comprado el producto. | 
| Pedidos                         | Número entero  | Nº de pedidos diferentes en los que se encontraba este producto. | 
| Unidades vendidas               | Número entero  | Nº de unidades totales vendidas del producto en un mes. |
| Ingresos (Revenue)                       | Número decimal | Importe total que se ha recibido con las ventas de este producto. |
| Ratio de conversión             | Porcentaje     | Creo que es el número de productos vendidos en comparación con las visitas. |
| Valor por comprador medio       | Número decimal | Ingresos/Compradores. Importe medio recibido por cada comprador. |
| Media de ingresos               | Porcentaje     | Ingresos que ha generado el producto en comparación con el total (mensual). |

Si nos fijamos en la estructura de la tabla, hay dos filas por cada producto. Una de estas está referida al SKU y la otra para el resto de campos.

## Metainformación

### Frecuencia de actualización 

Todos los meses se recibirá un nuevo archivo .xls con los datos de ventas del mes.

### Se modifican registros a pasado

Todavía no tenemos información.

### Se necesita tener registro de todos los cambios

No, no es necesario guardar el registro de todos los cambios, se dará por bueno siempre el último valor actualizado.

### Volumen de datos

Todavía no tenemos información.
