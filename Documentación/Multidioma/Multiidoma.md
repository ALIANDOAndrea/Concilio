
## 🧩 Problemática de Informes Power BI Multidioma

### 🎯 Objetivo
Permitir que los informes en Power BI se adapten dinámicamente al idioma del usuario, mostrando títulos, descripciones, etiquetas y formatos de fecha correctamente traducidos.

---
## Requerimientos iniciales de la infraestructura del modelo semántico
### 📚 Estructura de Tablas

#### 1. `dim_Glosario`
Tabla que contiene los términos traducibles.
![dim_Glosario](image.png)

| Campo              | Descripción |
|--------------------|-------------|
| Usado en           | (Opcional) Categoría del término para agrupar traducciones. |
| Término            | Nombre de la variable. Se repite por cada idioma. |
| Mostrar en glosario| Flag para incluir en el diccionario. |
| Orden              | (Opcional) Orden común para todos los idiomas. No se repite. |
| ID Idioma          | Clave del idioma (FK). |
| Traducción         | Título visible en el idioma. |
| Descripción        | Subtítulo o definición en el idioma. |

---

#### 2. `dim_Idiomas`
Tabla que define los idiomas disponibles.
![dim_Idiomas](image-1.png)

| Campo     | Descripción |
|-----------|-------------|
| Idioma    | Nombre descriptivo del idioma. |
| Orden     | (Opcional) Para ordenar visualmente. |
| ID Idioma | Clave del idioma (PK). |
| Cultura   | Formato cultural para fechas y medidas. |



## 🧠 Modelo Semántico
![Modelo Semántico](image-2.png)
- <span style="color: darkblue;">**dim_Idioma**</span>: Controla el idioma de visualización.

- Se requieren <span style="color: darkorange;">**parámetros de campo**</span> para segmentadores y visuales multidioma. 
<br> 
![parámetros](image-3.png) ![tabla parametros](image-4.png) ![ejemplo es](image-5.png) ![ejemplo en](image-6.png)

- <span style="color: darkgreen;">**dim_Glosario**</span>: Se usa con medidas como:

```DAX
TITULOS = MAX(dim_Glosario[Traducción])
SUBTITULO = MAX(dim_Glosario[Descripción])
```

Ejemplo con filtro:

```DAX
Etiquetas Origen =
CALCULATE(
  MAX(dim_Glosario[Traducción]),
  dim_Glosario[Término] = MAX(dim_Tipo_origen[Tipo_origen])
)
```

---

## 🧩 Peculiaridades de Visuales

### 🔘 Segmentadores tipo botón
![Segmentadores boton](image-7.png)

- Se recomienda crear medidas específicas para etiquetas:

```DAX
Etiqueta seleccion Mercado Ciudad =
SWITCH(
  MAX(fp_Mercado[fp_Mercado]),
  "Mercado", CALCULATE([TITULOS], dim_Glosario[Categoría] = "Mercado"),
  "Ciudad", CALCULATE([TITULOS], dim_Glosario[Categoría] = "Ciudad"),
  2
)
```

- Truco: colocar la medida como etiqueta **encima del valor** y reducir el tamaño del segmentador.
![truco etiqueta](image-8.png) ![truco etiqueta2](image-9.png)

- Para botones con imágenes:

```DAX
Imagen Variable bus Def = MAX('viz_Imagenes_variables'[Default])
```
![segmentador imagen](image-10.png)
⚠️ Este visual puede perder configuración tras guardar el informe, aunque funcione bien, replicarlo o modificarlo puede ser constoso.

---

### 📂 Segmentadores tipo menú desplegable

Para visualizar listas desplegables lo ideal es evitar parámetros de campo. Usar directamente la columna `Traducción`, pero nos va a arrojar un comportamiento indeseado: se queda seleccionado el valor del idioma anterior.
Esto siempre va a pasar con los segmentadores de este tipo. Aun así puede ser nuestra mejor opcion.

El visual no está preparado a priori para utilizarse con parámetros de campo...

**Problema**: puede mostrar el parámetro en lugar de los valores.

![alt text](image-12.png)

**Solución**: crear una tarjeta con el valor de nuestro parámetro de campo (segunda columna). Se mostrará vacia y luego, luego **convertirla en segmentador**.
![alt text](image-14.png)
![alt text](image-13.png)

---


### 📅 Formato de Fechas Multidioma

```DAX
Fecha con formato según idioma =
FORMAT(
  SELECTEDVALUE(dim_Calendario[Fecha]),
  "d MMMM yyyy",
  SELECTEDVALUE(dim_Idiomas[Cultura])
)
```
![alt text](image-11.png)
⚠️ No funciona directamente con segmentadores. Se recomienda crear una tabla asociada a `dim_Calendario` y `dim_Idiomas`.

---