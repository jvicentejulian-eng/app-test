# Plantilla de app de test

Una app web para estudiar con preguntas tipo test. Funciona en el móvil y en el ordenador, se puede instalar en el iPhone como si fuera una app y no necesita servidor propio ni base de datos.

Qué trae:

- **Inicio** con el repaso del día (repaso espaciado), tus fallos, el modo «Al revés» y los simulacros.
- **Camino**: una casilla por tema con estrellas al 40, 70 y 90 % de dominio, y la «Patata caliente» (preguntas contra reloj).
- **Practicar** con filtros (parte, tema, tipo, examen real o de práctica, solo falladas…).
- **Tacos**: mazos de preguntas que haces tú. El taco «Repaso» se llena solo con tus fallos y las que marcas con ★.
- **Simulacros** corregidos al final, guardados con tu nota y tu evolución.
- **Píldoras**: resúmenes cortos de cada tema, enlazados con sus preguntas.
- **Audio**: lee en voz alta preguntas, respuestas y píldoras con la voz del propio móvil. Tiene «Modo coche».
- **Perfil** con estadísticas, temas de color (claro, oscuro, cyberpunk, rosa) y sorpresas que se desbloquean.

El contenido que trae es solo un ejemplo (4 temas de cultura general). Lo cambias por tu temario editando unos archivos de texto.

---

## 1. Qué hay en la carpeta

```
index.html              ← la app (no hace falta tocarla)
manifest.webmanifest    ← nombre e icono al instalarla en el móvil
sw.js                   ← hace que funcione sin conexión (no tocar)
icons/                  ← iconos de la app
data/
  config.json           ← título, partes del temario, tamaño del simulacro…
  temario.json          ← la lista de temas
  preguntas.json        ← las preguntas
  pildoras.json         ← los resúmenes (opcional)
ejemplos-excel/         ← los mismos formatos en CSV, por si prefieres Excel
```

Para poner tu temario solo tienes que tocar los archivos de `data/`.

---

## 2. Poner tu propio temario

Los archivos `.json` son texto. Puedes abrirlos con el Bloc de notas, TextEdit o, mejor, directamente en la web de GitHub (lo verás en el paso 3). Copia uno de los ejemplos y cambia el texto, sin borrar las comillas, comas ni llaves.

### 2.1 `config.json`, los datos generales

```json
{
  "id": "mi-test",
  "titulo": "Mi app de test",
  "subtitulo": "Temario de ejemplo",
  "idioma": "es-ES",
  "colorAcento": "#d71920",
  "partes": [
    { "n": 1, "nombre": "Ciencias", "corto": "Ciencias" },
    { "n": 2, "nombre": "Geografía e historia", "corto": "Geo e historia" }
  ],
  "tipos": { "D": "Dato", "F": "Concepto", "K": "Caso práctico" },
  "nombreExamen": "Examen real",
  "nombrePractica": "De práctica",
  "metaDiaria": 50,
  "simulacro": { "preguntas": 40, "penalizacion": 3 }
}
```

- **id**: un nombre corto sin espacios. El progreso se guarda con este nombre. **Elígelo al principio y no lo cambies después**, porque si lo cambias la app empieza de cero. Si publicas dos apps distintas, ponles un id distinto a cada una.
- **titulo** y **subtitulo**: lo que se ve arriba.
- **partes**: los bloques del temario. Si no tienes bloques, deja una sola parte.
- **tipos**: opcional. Sirve para filtrar preguntas por tipo en «Practicar». Puedes inventarte los que quieras o borrar la línea.
- **simulacro**: cuántas preguntas tiene y cuánto resta cada fallo (3 quiere decir que cada fallo resta 1/3 de acierto; pon 0 si no resta).
- **colorAcento**: el color principal, en formato `#rrggbb`.

### 2.2 `temario.json`, los temas

```json
[
  { "numero": 1, "parte": 1, "titulo": "El sistema solar", "descripcion": "Planetas, el Sol y distancias." },
  { "numero": 2, "parte": 1, "titulo": "El cuerpo humano", "descripcion": "" }
]
```

### 2.3 `preguntas.json`, las preguntas

```json
[
  {
    "id": "t1-001",
    "tema": 1,
    "tipo": "D",
    "pregunta": "¿Cuál es el planeta más grande del sistema solar?",
    "opciones": ["Saturno", "Júpiter", "Neptuno", "La Tierra"],
    "correcta": "b",
    "explicacion": "Júpiter es el mayor…",
    "referencia": "Astronomía básica",
    "examen": "Examen 2024"
  }
]
```

| Campo | ¿Obligatorio? | Qué es |
|---|---|---|
| `id` | Muy recomendable | Un código único que no cambie nunca (por ejemplo `t1-001`). Tu progreso se guarda por este código. |
| `tema` | Sí | El número del tema, tal como está en `temario.json`. |
| `pregunta` | Sí | El enunciado. |
| `opciones` | Sí | Entre 2 y 6 respuestas. |
| `correcta` | Sí | La letra de la buena: `a`, `b`, `c`… Si la pregunta está anulada, pon `anulada` y no saldrá. |
| `explicacion` | No | Por qué es la correcta. Se muestra tras responder y se lee en el audio. |
| `referencia` | No | La ley, el artículo, el libro o la página de donde sale. |
| `examen` | No | Si salió en un examen real, pon cuál, como `"Examen 2024"`. La app la etiqueta y te deja hacer simulacros solo con esas. Si no la pones, cuenta como pregunta de práctica. |
| `tipo` | No | Una de las letras de `tipos` del `config.json`. |
| `pildoras` | No | Los `id` de las píldoras que la explican, por ejemplo `["p-t1-01"]`. |
| `cae` | No | Si es de práctica pero trata un punto que ya cayó en examen, indica cuál, como `"2023"`. Sale marcada con 🎯. |

Si tienes muchas preguntas, puedes repartirlas en varios archivos y ponerlos todos en `config.json`:

```json
"archivos": {
  "temario": "data/temario.json",
  "preguntas": ["data/preguntas-bloque1.json", "data/preguntas-bloque2.json"],
  "pildoras": ["data/pildoras.json"]
}
```

Cuando añadas preguntas nuevas, la app las detecta sola y te avisa en Inicio («X preguntas nuevas»).

### 2.4 `pildoras.json`, los resúmenes (opcional)

```json
[
  {
    "id": "p-t1-01",
    "tema": 1,
    "titulo": "Los 8 planetas en orden",
    "texto": "Primera línea.\nSegunda línea.",
    "referencia": "Astronomía básica",
    "preguntas": ["t1-001", "t1-002"]
  }
]
```

`\n` es un salto de línea. En `preguntas` van los `id` de las preguntas que la píldora explica: así, cuando fallas una, la app te enseña su píldora.

### 2.5 ¿Prefieres Excel o Google Sheets?

En `ejemplos-excel/` tienes `temario.csv`, `preguntas.csv` y `pildoras.csv`. Ábrelos con Excel o súbelos a Google Sheets, rellénalos y guárdalos como **CSV** (en Google Sheets: Archivo › Descargar › CSV). Las opciones van en las columnas `a`, `b`, `c`, `d` (puedes añadir `e` y `f`) y la buena en `correcta`.

Después, copia los archivos a `data/` y cambia los nombres en `config.json`, por ejemplo `"preguntas": ["data/preguntas.csv"]`. La app acepta separadores con punto y coma o con coma.

### 2.6 Si algo no carga

La app no se rompe por una pregunta mal escrita: se la salta y te avisa. En Inicio sale un aviso rojo y en **Perfil › Contenido cargado** ves qué pregunta falla y por qué (falta la correcta, el tema no existe…). Si el error es de formato (una coma o unas comillas de más), te dice la línea y la columna.

Truco: pega el contenido del archivo en [jsonlint.com](https://jsonlint.com) y te marca el error exacto.

Para pasar tus apuntes o un PDF de preguntas a este formato, puedes pedírselo a Claude: «convierte estas preguntas al formato de preguntas.json de mi plantilla».

---

## 3. Publicarla gratis en GitHub Pages (recomendado)

Así tendrás una dirección del tipo `https://tu-usuario.github.io/mi-test/` que abres desde cualquier móvil. No hace falta instalar nada ni usar la terminal: todo se hace desde la web. Necesitas un ordenador para la primera subida.

### Paso 1. Crear la cuenta
Entra en [github.com](https://github.com) y pulsa **Sign up**. Es gratis.

### Paso 2. Crear el repositorio (la «carpeta» en GitHub)
1. Arriba a la derecha, pulsa **+** › **New repository**.
2. En **Repository name** escribe un nombre corto, por ejemplo `mi-test`. Será parte de la dirección.
3. Marca **Public**. Con la cuenta gratuita, GitHub Pages solo funciona con repositorios públicos: cualquiera que tenga el enlace podrá ver las preguntas, pero tu progreso no, porque ese se queda en tu móvil.
4. Pulsa **Create repository**.

### Paso 3. Subir los archivos
1. En la página del repositorio recién creado, pulsa el enlace **uploading an existing file**.
2. Abre en tu ordenador la carpeta de la plantilla, selecciona **todo su contenido** (`index.html`, `sw.js`, `manifest.webmanifest`, `README.md` y las carpetas `data`, `icons` y `ejemplos-excel`) y arrástralo a la ventana. Arrastra lo que hay *dentro* de la carpeta, no la carpeta entera, para que `index.html` quede en la raíz.
3. Abajo, pulsa **Commit changes**.

### Paso 4. Activar la web
1. En el repositorio, entra en **Settings** (pestaña de arriba) › **Pages** (menú de la izquierda).
2. En **Build and deployment › Source**, elige **Deploy from a branch**.
3. En **Branch**, elige `main` y la carpeta `/ (root)`. Pulsa **Save**.
4. Espera uno o dos minutos y recarga. Arriba aparecerá **Your site is live at https://tu-usuario.github.io/mi-test/**. Esa es tu app.

### Paso 5. Cambiar preguntas más adelante
- En el repositorio, abre `data/preguntas.json`, pulsa el lápiz ✏️ (**Edit this file**), haz los cambios y pulsa **Commit changes**.
- Para cambiar un archivo entero: **Add file › Upload files**, súbelo con el mismo nombre y **Commit changes**. Se reemplaza solo.
- En uno o dos minutos la web se actualiza. En el móvil, cierra la app y vuelve a abrirla.

Esto también se puede hacer desde el móvil, en la web de GitHub, aunque es más cómodo en el ordenador.

### Alternativa: Netlify Drop
Si no quieres cuenta de GitHub, entra en [app.netlify.com/drop](https://app.netlify.com/drop) y arrastra la carpeta entera de la plantilla. Te da un enlace al momento. Para que no caduque, crea una cuenta gratuita cuando te lo pida. Para actualizarla, vuelves a arrastrar la carpeta en tu proyecto de Netlify.

> **Importante:** no funciona abriendo `index.html` con doble clic, porque los navegadores no dejan leer la carpeta `data/` así. Tiene que estar publicada en una web, como en los pasos anteriores. Si sabes usar la terminal, en tu ordenador puedes probarla con `python3 -m http.server` dentro de la carpeta y abrir `http://localhost:8000`.

---

## 4. Instalarla en el iPhone

1. Abre tu enlace en **Safari**. Tiene que ser Safari, no la app de Instagram ni la de WhatsApp.
2. Pulsa el botón **Compartir** (el cuadrado con la flecha hacia arriba).
3. Pulsa **Añadir a pantalla de inicio** › **Añadir**.

Aparece un icono como el de cualquier app. Se abre a pantalla completa y funciona sin conexión una vez cargada.

En Android: abre el enlace en Chrome › menú ⋮ › **Instalar aplicación** o **Añadir a pantalla de inicio**.

Para cambiar el nombre y el icono que salen al instalarla, edita `manifest.webmanifest` (los campos `name` y `short_name`) y sustituye las imágenes de `icons/` por las tuyas, con el mismo nombre y tamaño (192×192, 512×512 y 180×180 la de iPhone).

---

## 5. Tu progreso: dónde se guarda y cómo no perderlo

- Se guarda **en el navegador del dispositivo** donde estudias. No sale de ahí ni lo ve nadie más.
- Cada persona que abre el enlace tiene su propio progreso.
- **Haz copias de seguridad.** En **Perfil › Tu progreso › Descargar copia** se descarga un archivo con todo (aciertos, fallos, tacos, simulacros, racha). Con **Cargar copia** lo recuperas en otro móvil o navegador, y se combina con lo que ya hubiera.
- En iPhone, si usas la app desde Safari sin instalarla y pasas varias semanas sin abrirla, el sistema puede borrar sus datos. Instalada en la pantalla de inicio está más protegida, pero haz una copia de vez en cuando.
- Si cambias el `id` de `config.json` o el `id` de una pregunta, el progreso de esa app o de esa pregunta empieza de cero.

---

## 6. Audio

Usa la voz del propio dispositivo (no necesita internet ni cuentas). Si no suena en el iPhone:

1. Quita el modo silencio y sube el volumen.
2. Pulsa **Probar voz** en el Perfil.
3. Revisa que tengas una voz en español: Ajustes › Accesibilidad › Contenido leído › Voces.

Para otro idioma, cambia `"idioma"` en `config.json` (por ejemplo `"en-GB"` o `"ca-ES"`).
