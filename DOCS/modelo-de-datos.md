# PAW · Modelo de datos

**Trabajo Práctico Intermedio — Bases de Datos: Diseño de Esquema**
Curso de Backend Developer

Base de datos: **MongoDB**. Implementación prevista: **Mongoose + Express** (a partir del Módulo 4).

---

## 1. Elección del dominio

> **PAW es una plataforma de encuestas internas y anónimas con la que una empresa consulta a su personal si incorporar un animal (perro o gato) a la oficina. La usan los empleados, que responden sin identificarse, y el equipo de PAW o de RR.HH., que desde un panel de administración arma las preguntas y descarga los resultados.**

El proyecto parte de un front que ya existe y está publicado (una encuesta de 11 preguntas, en 5 secciones). Hoy no guarda las respuestas. Este modelo es la base de la API que va a recibir esas respuestas y alimentar el panel de administración.

### Entidades obligatorias

| Entidad pedida | En PAW | Colección |
|---|---|---|
| Usuarios (con roles) | Las personas que entran al panel. El campo `rol` distingue al `admin` (crea y edita encuestas, secciones, preguntas y usuarios) del `lector` (solo ve y descarga los resultados). | `usuarios` |
| Entidad Principal | **La pregunta**: es lo que el panel gestiona (crear, editar, ordenar, activar) y lo que el front muestra. | `preguntas` |
| Entidad Referenciada | **La sección**: agrupa preguntas ("Tu posición", "Convivencia y espacios"…). Cada pregunta guarda el `_id` de su sección. | `secciones` |

### Colecciones adicionales

| Colección | Para qué |
|---|---|
| `encuestas` | Cada consulta que se lanza (título, link público, estado, texto de consentimiento). Permite tener más de una encuesta. |
| `respuestas` | Cada envío del formulario. Es anónima: **no** guarda ningún dato de quién respondió. |

> Quien responde la encuesta **no es un usuario** del sistema: no tiene cuenta ni login, y la encuesta promete anonimato. Por eso `respuestas` no tiene ninguna referencia a `usuarios`.

---

## 2. Diagrama del modelo

`PK` = clave primaria (`_id`), `FK` = referencia a otra colección (ObjectId), `UK` = valor único (índice único).

```mermaid
erDiagram
    usuarios ||--o{ encuestas : "crea (creadaPor)"
    encuestas ||--|{ secciones : "se divide en (encuesta)"
    secciones ||--|{ preguntas : "agrupa (seccion)"
    encuestas ||--o{ respuestas : "recibe (encuesta)"
    preguntas }o--o{ respuestas : "se responde en (items.pregunta)"
    preguntas |o--o{ preguntas : "condiciona (mostrarSi.pregunta)"

    usuarios {
        ObjectId _id PK
        String nombre "required"
        String email UK "required, lowercase"
        String passwordHash "required, nunca la contraseña en texto plano"
        String rol "enum: admin | lector, default lector"
        Boolean activo "default true"
        Date ultimoAcceso
        Date createdAt "timestamps"
        Date updatedAt "timestamps"
    }

    encuestas {
        ObjectId _id PK
        String titulo "required"
        String slug UK "parte del link publico"
        String descripcion
        String organizacion "empresa donde se hace la consulta"
        String estado "enum: borrador | activa | cerrada"
        Object consentimiento "embebido: texto, version"
        String mensajeFinal
        ObjectId creadaPor FK "ref usuarios"
        Date createdAt "timestamps"
        Date updatedAt "timestamps"
    }

    secciones {
        ObjectId _id PK
        ObjectId encuesta FK "ref encuestas, required"
        String nombre "required"
        String nota "texto de ayuda de la seccion"
        String etiqueta "badge sobre la foto"
        Number orden "required, min 1"
    }

    preguntas {
        ObjectId _id PK
        ObjectId seccion FK "ref secciones, required"
        String codigo "P1, P2, P8b..."
        String titulo "required"
        String ayuda
        String tipo "enum: unica | multiple | abierta | tarjetas"
        Array opciones "embebido: texto, imagen, exclusiva"
        Boolean permiteOtro "default false"
        Boolean opcional "default false"
        Object mostrarSi "embebido: pregunta FK, opciones, o null"
        Number orden "required"
        Boolean activa "default true"
    }

    respuestas {
        ObjectId _id PK
        ObjectId encuesta FK "ref encuestas, required"
        String codigo UK "id al azar generado por el front"
        Boolean consentimiento "required, debe ser true"
        String versionConsentimiento "required"
        String origen "whatsapp, mail, qr..."
        Array items "embebido: pregunta FK, codigo, textoPregunta, valor"
        Date enviadaEn "default Date.now"
    }
```

### Relaciones

| Relación | Cardinalidad | Dónde vive la referencia |
|---|---|---|
| Sección → Preguntas (**obligatoria del TP**) | **1:N**: una sección agrupa muchas preguntas; cada pregunta pertenece a una sola sección | `preguntas.seccion` |
| Encuesta → Secciones | 1:N | `secciones.encuesta` |
| Encuesta → Respuestas | 1:N | `respuestas.encuesta` |
| Usuario → Encuestas | 1:N: un admin crea muchas encuestas | `encuestas.creadaPor` |
| Pregunta ↔ Respuestas | **N:M**: una respuesta contesta muchas preguntas y una pregunta se contesta en muchas respuestas | `respuestas.items[].pregunta` (array de referencias) |
| Pregunta → Pregunta (condicional) | 1:N opcional: la P3 solo aparece según lo que se marcó en la P2 | `preguntas.mostrarSi.pregunta` |

En las relaciones 1:N la referencia está **del lado "muchos"**, igual que la clave foránea en SQL. Así ningún documento acumula una lista de IDs que crece sin límite.

La relación N:M entre preguntas y respuestas se resuelve como vimos en la Clase 9: con un **array de referencias** dentro de la respuesta (`items`), sin tabla intermedia. Ese array tiene un tamaño acotado (como mucho, las 11 preguntas de la encuesta) y cada ítem guarda además el valor elegido, que es el dato propio de la relación (como la `nota` en la tabla `Inscripciones` de la Clase 6).

> **Por qué `preguntas` no guarda también la encuesta:** la encuesta ya se obtiene a través de la sección (`pregunta → seccion → encuesta`). Guardarla dos veces permitiría que quede inconsistente (una pregunta en una sección de la encuesta A, pero marcada como de la encuesta B). Para mostrar la encuesta, el front pide primero sus secciones y después las preguntas de esas secciones, y las dos consultas usan índices.

### Estructura de los campos embebidos

```text
encuestas.consentimiento   { texto: String, version: String }
preguntas.opciones[]       { texto: String, imagen: String, exclusiva: Boolean }
preguntas.mostrarSi        { pregunta: ObjectId (ref preguntas), opciones: [String] }  o null
respuestas.items[]         { pregunta: ObjectId (ref preguntas), codigo: String,
                             textoPregunta: String, valor: [String] }
```

---

## 3. Justificación: embeber vs. referenciar

La regla que usamos es la de la Clase 9: **"embebé lo que se lee junto; referenciá lo que tiene vida propia"**.

### Por qué `secciones` es una colección aparte (referencia) y no va embebida en `preguntas`

1. **Evita duplicar datos (normalización, Clase 6).** Una sección agrupa varias preguntas: "Tu situación personal" tiene 3. Si el nombre y la nota de la sección estuvieran copiados dentro de cada pregunta, el mismo texto quedaría repetido en 3 documentos.
2. **Se actualiza en un solo lugar.** Si en el panel alguien corrige la nota de una sección o la cambia de orden, se modifica **un** documento. Con la sección embebida habría que actualizar todas sus preguntas, y si una queda sin actualizar la encuesta muestra dos versiones distintas de la misma sección (una *anomalía de actualización*).
3. **Tiene vida propia.** El panel lista, crea, renombra y reordena secciones por separado de las preguntas. También puede existir una sección todavía vacía mientras se arma la encuesta.
4. **Es una relación 1:N.** El ObjectId va en el lado "muchos" (`preguntas.seccion`) y con `ref: "Seccion"` Mongoose puede traer los datos de la sección con `populate` cuando hagan falta.

Por las mismas razones también se referencian:

- **`secciones.encuesta`, `respuestas.encuesta`**: una encuesta tiene muchas secciones y muchas respuestas. Las respuestas pueden ser cientos, así que meterlas dentro de la encuesta haría crecer ese documento sin control.
- **`encuestas.creadaPor`**: el usuario es otra entidad con vida propia (cambia su nombre, se da de baja), así que no se copian sus datos.

### Qué decidimos embeber y por qué

| Dato embebido | Por qué se embebe |
|---|---|
| `preguntas.opciones` | Las opciones pertenecen a esa pregunta y a ninguna otra, son pocas (de 3 a 7) y **siempre** se leen junto con la pregunta para mostrarla. |
| `preguntas.mostrarSi` | Es la regla de cuándo se muestra la pregunta: un dato chico y propio. Adentro **sí** guarda una referencia (`pregunta: ObjectId`), porque la pregunta de la que depende es otro documento. Como guarda los textos de las opciones, si el admin renombra una opción de la pregunta de origen, el panel tiene que actualizar también esta regla. |
| `encuestas.consentimiento` | Es un texto propio de cada encuesta, con su versión, y se lee siempre junto con la encuesta. |
| `respuestas.items` | Cada respuesta es un envío completo: se guarda una sola vez, nunca se edita y se lee entera (para mostrarla o exportarla a Excel). No tiene sentido separar cada ítem en otra colección. |

### El caso especial: copiar el texto de la pregunta dentro de la respuesta

Cada ítem de una respuesta guarda **las dos cosas**: la referencia (`pregunta: ObjectId`) y una **copia** del texto (`textoPregunta`), además de los valores elegidos como texto.

- **El problema:** el panel permite editar preguntas. Si en marzo se cambia "¿Qué animal te parece más adecuado?" por otra redacción, las respuestas de febrero quedarían mostrando una pregunta que esas personas nunca leyeron.
- **La solución:** la copia es una "foto" de cómo era la pregunta **en el momento de responder**, igual que un pedido guarda el precio con el que se compró aunque después el producto cambie de precio. La referencia se mantiene para agrupar y contar todas las respuestas de una misma pregunta.
- **Es la misma idea que ya usaba el front:** guarda la versión del texto de consentimiento (`versionConsentimiento: "v2 - 2026-10"`) para saber qué aceptó cada persona.

Esta duplicación es intencional. No es un error de normalización, porque esos datos **no deben** cambiar cuando cambia el original.

---

## 4. Índices propuestos

| Colección | Índice | Para qué sirve |
|---|---|---|
| `usuarios` | `{ email: 1 }` **único** | No permitir dos cuentas con el mismo email, y buscar rápido al usuario cuando inicia sesión. (Con `unique: true` en Mongoose; si se repite, MongoDB devuelve el error 11000.) |
| `encuestas` | `{ slug: 1 }` **único** | El slug es la parte del link (`/encuesta/mascota-oficina-2026`): no puede haber dos encuestas con la misma dirección, y el front busca la encuesta por ese campo cada vez que alguien abre el link. |
| `secciones` | `{ encuesta: 1, orden: 1 }` | Traer las secciones de una encuesta ya ordenadas en una sola consulta. |
| `preguntas` | `{ seccion: 1, orden: 1 }` | Es el índice del campo de referencia: acelera traer las preguntas de cada sección (el filtro "por categoría" de este dominio), ya ordenadas. |
| `respuestas` | `{ codigo: 1 }` **único** | El front reintenta solo el envío si falla la conexión. Con este índice, si la misma respuesta llega dos veces, la base rechaza el duplicado. |
| `respuestas` | `{ encuesta: 1, enviadaEn: -1 }` | La consulta principal del panel: "las respuestas de esta encuesta, de la más nueva a la más vieja, entre tal y tal fecha" (para listar y descargar el Excel). |
| `respuestas` | `{ "items.pregunta": 1 }` | Contar y agrupar todas las respuestas de una pregunta para los resultados del panel (por ejemplo, cuántos eligieron "Un perro"). |

No se indexan campos que casi nunca se usan como filtro (como `nota` o `ayuda`): cada índice ocupa espacio y hace un poco más lenta cada escritura.

---

## 5. Documentos de ejemplo

Los documentos están en **MongoDB Extended JSON** (`$oid` para ObjectId y `$date` para fechas), el formato que acepta MongoDB Compass para importar. Los `_id` siguen un patrón para que se lea fácil a qué colección pertenecen:

| Colección | Prefijo de `_id` |
|---|---|
| usuarios | `665000000000000000000a0…` |
| encuestas | `665000000000000000000b0…` |
| secciones | `665000000000000000000c0…` |
| preguntas | `665000000000000000000d0…` |
| respuestas | `665000000000000000000e0…` |

> La encuesta real tiene 11 preguntas. Para no extender el documento se muestran 5 (P1, P2, P3, P7 y P9), y las respuestas de ejemplo contestan solo esas.

### `usuarios`

```json
[
  {
    "_id": { "$oid": "665000000000000000000a01" },
    "nombre": "Admin PAW",
    "email": "admin@paw.example",
    "passwordHash": "$2b$10$EjemploDeHashNoEsUnaClaveReal000000000000000000000000",
    "rol": "admin",
    "activo": true,
    "ultimoAcceso": { "$date": "2026-12-07T14:30:00.000Z" },
    "createdAt": { "$date": "2026-10-01T12:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T14:30:00.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000a02" },
    "nombre": "Lucía Fernández",
    "email": "lucia.rrhh@empresa.example",
    "passwordHash": "$2b$10$OtroHashDeEjemploNoEsUnaClaveReal11111111111111111111",
    "rol": "lector",
    "activo": true,
    "ultimoAcceso": { "$date": "2026-12-05T10:15:00.000Z" },
    "createdAt": { "$date": "2026-10-10T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-05T10:15:00.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000a03" },
    "nombre": "Martín Gómez",
    "email": "martin.gomez@empresa.example",
    "passwordHash": "$2b$10$TercerHashDeEjemploNoEsUnaClaveReal2222222222222222222",
    "rol": "lector",
    "activo": false,
    "ultimoAcceso": null,
    "createdAt": { "$date": "2026-10-10T09:05:00.000Z" },
    "updatedAt": { "$date": "2026-11-20T16:00:00.000Z" }
  }
]
```

### `encuestas`

```json
[
  {
    "_id": { "$oid": "665000000000000000000b01" },
    "titulo": "¿Sumamos un animal a la oficina?",
    "slug": "mascota-oficina-2026",
    "descripcion": "Consulta interna y anónima sobre la incorporación de un perro o un gato al edificio.",
    "organizacion": "Empresa Ejemplo S.A.",
    "estado": "activa",
    "consentimiento": {
      "texto": "Presto mi conformidad para que mis respuestas, incluida la información sobre condiciones de salud, se utilicen de forma anónima con la finalidad indicada.",
      "version": "v2 - 2026-10"
    },
    "mensajeFinal": "Tu respuesta quedó registrada de forma anónima. Vamos a compartir un resumen con todo el equipo antes de tomar cualquier decisión.",
    "creadaPor": { "$oid": "665000000000000000000a01" },
    "createdAt": { "$date": "2026-10-13T13:00:00.000Z" },
    "updatedAt": { "$date": "2026-10-16T13:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000b02" },
    "titulo": "Prueba piloto: convivencia con el animal",
    "slug": "piloto-convivencia-2027",
    "descripcion": "Seguimiento a los tres meses de la incorporación.",
    "organizacion": "Empresa Ejemplo S.A.",
    "estado": "borrador",
    "consentimiento": {
      "texto": "Presto mi conformidad para que mis respuestas se utilicen de forma anónima con la finalidad indicada.",
      "version": "v1 - 2026-12"
    },
    "mensajeFinal": "¡Gracias! Tu opinión nos ayuda a mejorar la convivencia.",
    "creadaPor": { "$oid": "665000000000000000000a01" },
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000b03" },
    "titulo": "Encuesta de prueba interna PAW",
    "slug": "prueba-interna",
    "descripcion": "Versión usada para probar el envío antes del lanzamiento.",
    "organizacion": "PAW",
    "estado": "cerrada",
    "consentimiento": {
      "texto": "Presto mi conformidad para que mis respuestas se utilicen de forma anónima.",
      "version": "v1 - 2026-09"
    },
    "mensajeFinal": "Gracias por probar la encuesta.",
    "creadaPor": { "$oid": "665000000000000000000a01" },
    "createdAt": { "$date": "2026-09-20T18:00:00.000Z" },
    "updatedAt": { "$date": "2026-10-01T12:00:00.000Z" }
  }
]
```

### `secciones`

```json
[
  {
    "_id": { "$oid": "665000000000000000000c01" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "nombre": "Tu situación personal",
    "nota": "Empezamos por tu día a día en el trabajo y por cualquier condición de salud a tener en cuenta.",
    "etiqueta": "Consulta interna",
    "orden": 1
  },
  {
    "_id": { "$oid": "665000000000000000000c02" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "nombre": "Tu posición",
    "nota": "Queremos tu opinión real sobre la propuesta, sea cual sea. Nadie va a saber quién respondió qué.",
    "etiqueta": "Tu opinión cuenta",
    "orden": 2
  },
  {
    "_id": { "$oid": "665000000000000000000c03" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "nombre": "Convivencia y espacios",
    "nota": "Definir los límites de circulación es lo que hace que la convivencia funcione para todos.",
    "etiqueta": "Convivencia",
    "orden": 3
  },
  {
    "_id": { "$oid": "665000000000000000000c04" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "nombre": "El cuidado",
    "nota": "El animal necesita gente que colabore con algunas tareas en particular.",
    "etiqueta": "El cuidado",
    "orden": 4
  },
  {
    "_id": { "$oid": "665000000000000000000c05" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "nombre": "Cierre",
    "nota": "",
    "etiqueta": "Casi terminamos",
    "orden": 5
  }
]
```

### `preguntas`

```json
[
  {
    "_id": { "$oid": "665000000000000000000d01" },
    "seccion": { "$oid": "665000000000000000000c01" },
    "codigo": "P1",
    "titulo": "¿Con qué frecuencia trabajás de forma presencial?",
    "ayuda": "Opción única",
    "tipo": "unica",
    "opciones": [
      { "texto": "Todos los días", "imagen": null, "exclusiva": false },
      { "texto": "3 o 4 días por semana", "imagen": null, "exclusiva": false },
      { "texto": "1 o 2 días por semana", "imagen": null, "exclusiva": false },
      { "texto": "Rara vez / trabajo remoto", "imagen": null, "exclusiva": false }
    ],
    "permiteOtro": false,
    "opcional": false,
    "mostrarSi": null,
    "orden": 1,
    "activa": true
  },
  {
    "_id": { "$oid": "665000000000000000000d02" },
    "seccion": { "$oid": "665000000000000000000c01" },
    "codigo": "P2",
    "titulo": "¿Tenés alguna condición de salud que podría verse afectada por la presencia permanente de un animal en el edificio?",
    "ayuda": "Podés elegir más de una",
    "tipo": "multiple",
    "opciones": [
      { "texto": "Tengo alergias u otras afecciones", "imagen": null, "exclusiva": false },
      { "texto": "Tengo fobia / miedo", "imagen": null, "exclusiva": false },
      { "texto": "Tengo síntomas cuando estoy cerca de animales, aunque no tenga diagnóstico", "imagen": null, "exclusiva": false },
      { "texto": "No tengo problemas de salud", "imagen": null, "exclusiva": true },
      { "texto": "No estoy seguro", "imagen": null, "exclusiva": false }
    ],
    "permiteOtro": false,
    "opcional": false,
    "mostrarSi": null,
    "orden": 2,
    "activa": true
  },
  {
    "_id": { "$oid": "665000000000000000000d03" },
    "seccion": { "$oid": "665000000000000000000c01" },
    "codigo": "P3",
    "titulo": "¿Qué condiciones necesitarías para trabajar con comodidad?",
    "ayuda": "Respuesta abierta opcional · aparece porque marcaste una condición de salud",
    "tipo": "abierta",
    "opciones": [],
    "permiteOtro": false,
    "opcional": true,
    "mostrarSi": {
      "pregunta": { "$oid": "665000000000000000000d02" },
      "opciones": [
        "Tengo alergias u otras afecciones",
        "Tengo fobia / miedo",
        "Tengo síntomas cuando estoy cerca de animales, aunque no tenga diagnóstico"
      ]
    },
    "orden": 3,
    "activa": true
  },
  {
    "_id": { "$oid": "665000000000000000000d04" },
    "seccion": { "$oid": "665000000000000000000c02" },
    "codigo": "P7",
    "titulo": "Si la propuesta avanzara, ¿qué animal te parece más adecuado para este edificio?",
    "ayuda": "Opción única",
    "tipo": "tarjetas",
    "opciones": [
      { "texto": "Un gato", "imagen": "/img/card-gato.webp", "exclusiva": false },
      { "texto": "Un perro", "imagen": "/img/card-perro.webp", "exclusiva": false },
      { "texto": "Cualquiera de los dos", "imagen": "/img/card-ambos.webp", "exclusiva": false }
    ],
    "permiteOtro": false,
    "opcional": false,
    "mostrarSi": null,
    "orden": 4,
    "activa": true
  },
  {
    "_id": { "$oid": "665000000000000000000d05" },
    "seccion": { "$oid": "665000000000000000000c04" },
    "codigo": "P9",
    "titulo": "¿Te interesaría formar parte del grupo de cuidado del animal?",
    "ayuda": "Opción única",
    "tipo": "unica",
    "opciones": [
      { "texto": "Sí, me gustaría participar", "imagen": null, "exclusiva": false },
      { "texto": "Tal vez, dependería del momento", "imagen": null, "exclusiva": false },
      { "texto": "No", "imagen": null, "exclusiva": false }
    ],
    "permiteOtro": false,
    "opcional": false,
    "mostrarSi": null,
    "orden": 1,
    "activa": true
  }
]
```

### `respuestas`

```json
[
  {
    "_id": { "$oid": "665000000000000000000e01" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "codigo": "r-mgx1k2p0-a7f3k9",
    "consentimiento": true,
    "versionConsentimiento": "v2 - 2026-10",
    "origen": "mail",
    "items": [
      { "pregunta": { "$oid": "665000000000000000000d01" }, "codigo": "P1", "textoPregunta": "¿Con qué frecuencia trabajás de forma presencial?", "valor": ["Todos los días"] },
      { "pregunta": { "$oid": "665000000000000000000d02" }, "codigo": "P2", "textoPregunta": "¿Tenés alguna condición de salud que podría verse afectada por la presencia permanente de un animal en el edificio?", "valor": ["No tengo problemas de salud"] },
      { "pregunta": { "$oid": "665000000000000000000d04" }, "codigo": "P7", "textoPregunta": "Si la propuesta avanzara, ¿qué animal te parece más adecuado para este edificio?", "valor": ["Un perro"] },
      { "pregunta": { "$oid": "665000000000000000000d05" }, "codigo": "P9", "textoPregunta": "¿Te interesaría formar parte del grupo de cuidado del animal?", "valor": ["Sí, me gustaría participar"] }
    ],
    "enviadaEn": { "$date": "2026-10-20T13:12:45.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000e02" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "codigo": "r-mgx3q8z1-k2m8d1",
    "consentimiento": true,
    "versionConsentimiento": "v2 - 2026-10",
    "origen": "whatsapp",
    "items": [
      { "pregunta": { "$oid": "665000000000000000000d01" }, "codigo": "P1", "textoPregunta": "¿Con qué frecuencia trabajás de forma presencial?", "valor": ["1 o 2 días por semana"] },
      { "pregunta": { "$oid": "665000000000000000000d02" }, "codigo": "P2", "textoPregunta": "¿Tenés alguna condición de salud que podría verse afectada por la presencia permanente de un animal en el edificio?", "valor": ["Tengo alergias u otras afecciones"] },
      { "pregunta": { "$oid": "665000000000000000000d03" }, "codigo": "P3", "textoPregunta": "¿Qué condiciones necesitarías para trabajar con comodidad?", "valor": ["Que el animal no entre a mi sector y tener ventilación cerca de mi puesto."] },
      { "pregunta": { "$oid": "665000000000000000000d04" }, "codigo": "P7", "textoPregunta": "Si la propuesta avanzara, ¿qué animal te parece más adecuado para este edificio?", "valor": ["Un gato"] },
      { "pregunta": { "$oid": "665000000000000000000d05" }, "codigo": "P9", "textoPregunta": "¿Te interesaría formar parte del grupo de cuidado del animal?", "valor": ["No"] }
    ],
    "enviadaEn": { "$date": "2026-10-21T09:40:03.000Z" }
  },
  {
    "_id": { "$oid": "665000000000000000000e03" },
    "encuesta": { "$oid": "665000000000000000000b01" },
    "codigo": "r-mgx7c4n5-q9w2e6",
    "consentimiento": true,
    "versionConsentimiento": "v2 - 2026-10",
    "origen": "qr",
    "items": [
      { "pregunta": { "$oid": "665000000000000000000d01" }, "codigo": "P1", "textoPregunta": "¿Con qué frecuencia trabajás de forma presencial?", "valor": ["3 o 4 días por semana"] },
      { "pregunta": { "$oid": "665000000000000000000d02" }, "codigo": "P2", "textoPregunta": "¿Tenés alguna condición de salud que podría verse afectada por la presencia permanente de un animal en el edificio?", "valor": ["No estoy seguro"] },
      { "pregunta": { "$oid": "665000000000000000000d04" }, "codigo": "P7", "textoPregunta": "Si la propuesta avanzara, ¿qué animal te parece más adecuado para este edificio?", "valor": ["Cualquiera de los dos"] },
      { "pregunta": { "$oid": "665000000000000000000d05" }, "codigo": "P9", "textoPregunta": "¿Te interesaría formar parte del grupo de cuidado del animal?", "valor": ["Tal vez, dependería del momento"] }
    ],
    "enviadaEn": { "$date": "2026-10-22T17:05:31.000Z" }
  }
]
```

### Cómo verificar la consistencia de las referencias

| Referencia | Apunta a | ¿Existe? |
|---|---|---|
| `encuestas.creadaPor` = `…a01` | Admin PAW | ✔ |
| `secciones[*].encuesta` = `…b01` | "¿Sumamos un animal a la oficina?" | ✔ |
| `preguntas.seccion` = `…c01`, `…c02`, `…c04` | Tu situación personal, Tu posición, El cuidado | ✔ |
| `preguntas[P3].mostrarSi.pregunta` = `…d02` | P2 (condición de salud) | ✔ |
| `respuestas[*].encuesta` = `…b01` | la encuesta activa | ✔ |
| `respuestas[*].items[*].pregunta` = `…d01` a `…d05` | P1, P2, P3, P7, P9 | ✔ |

Cada `valor` coincide con una de las `opciones` de su pregunta (salvo en P3, que es abierta). La P3 aparece solo en la respuesta `…e02`, que es la única que marcó una condición de salud en la P2, tal como indica su `mostrarSi`.
