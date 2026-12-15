# III Torneo Local de Frontenis · Invierno 2027 — traspaso del proyecto

Web del torneo del **8, 9 y 10 de enero de 2027** en el Frontón Retegui de Cortes. Lo lleva **Jorge** con su Claude
desde diciembre de 2026; lo empezó Álvaro. **Responde siempre en castellano.**

Hoy la web es un **formulario de disponibilidad**: cada pareja pone sus nombres y dice cuándo **no** puede jugar el
viernes y el sábado. Lo siguiente es el **cuadrante** (partidos, horarios y resultados).

| | |
|---|---|
| URL pública | <https://frontenis-cortes.github.io/frontenis-invierno/> |
| Repositorio | `frontenis-cortes/frontenis-invierno`, rama `main`, raíz, GitHub Pages (tarda 1-2 min en publicar) |
| Firebase | Proyecto `frontenis-cortes`, Realtime Database (europe-west1), ruta **`frontenisInvierno`** |
| Organización | «Acceso organización», al pie de la página, pide **una contraseña compartida** (Jorge la da a quien mete resultados). Es la cuenta Email/Password de Firebase `ORG_LOGIN` (alias de Jorge), uid `T05B57RstHQ0I0XlxA6lg6a9UeF3` en las reglas. Se cambia en Ajustes → «Contraseña de la organización». De reserva, la cuenta de Google de Jorge (`ORG_EMAILS`) sigue valiendo en las reglas, pero la web ya no ofrece el botón de Google. El 15/12/2026 Jorge pidió quitar el correo de Álvaro de la organización (Álvaro sigue siendo dueño del proyecto de Firebase y de la cuenta de GitHub) |

## Ficheros

| Fichero | Qué es |
|---|---|
| `index.html` | **La web entera**: HTML, CSS y JS en un solo fichero, sin build. Firebase compat por CDN |
| `firebase-rules.json` | Copia de las reglas publicadas en Realtime Database. Si cambias una, cambia la otra |
| `cartel.jpg`, `grupos.jpg` | Imágenes de los botones «Ver cartel» y «Ver grupos» |
| `og.jpg` | Vista previa al compartir por WhatsApp (1200×630). Si cambia, añade `?v=2` al enlace: WhatsApp la cachea |
| `.nojekyll` | Para que Pages sirva el fichero tal cual |

## Datos en Firebase

```
frontenisInvierno/
  config            → ajustes de la pestaña Ajustes (lectura pública; escribe solo la organización)
  parejas/p01…p36   → listado de inscritos: num, j1, j2, cabeza (solo la organización)
  respuestas/<id>   → j1, j2, notas, creado, actualizado,
                      dias: { d1: {modo: todo|limites|nada, no: [{de:"18:00", a:"21:00"}]}, d2: … }
  matches           → CUADRANTE (lectura pública; escribe solo la organización)
    grupos/g1…g5    → { parejas: [8 nombres «Nombre Apellido – Nombre Apellido»] } (orden de grupos.jpg)
    partidos/<hueco> → { a, b, sa, sb }: a/b = clave de pareja "g3-0" (grupo 3, 1.ª pareja); sa/sb = tantos
    normas          → { texto, publicado, actualizado } (texto con «# » títulos y «- » puntos)
```

### Cuadrante (pestañas Horarios, Grupos, Cuadro final, Normas)

- El horario es fijo en el código (`SESIONES`): un frontón, 140 huecos de 15 min para grupos (S001…S140) y
  eliminatorias el domingo por la tarde: octavos O1…O8 (20 min), cuartos C1…C4 (25), semis SF1-SF2 (35) y final F.
- Los ganadores pasan solos al siguiente cruce (`FEED`): C1 = ganador O1 contra ganador O2, etc. Los octavos
  (`OCTAVOS`, cruces decididos por Jorge el 15/12/2026; A-E = grupos 1-5) se rellenan solos con la clasificación
  cuando termina el grupo; el mejor 4.º, cuando terminan todos. La organización puede forzar una pareja a mano.
- Clasificación de grupo: ganados, luego diferencia de tantos, luego tantos a favor (`standings`).
- La organización edita cada partido (parejas y tantos), los nombres de cada grupo y las normas con el botón
  «Editar». Las normas no se ven hasta que se marcan como publicadas, y no se pueden publicar con [COMPLETAR].
- **Oculto al público** hasta que la organización marca en Ajustes «Enseñárselos a todo el mundo»
  (`config.cuadroPublico`). Mientras tanto el público solo ve el formulario (sin barra de pestañas) y la
  organización ve las pestañas con un aviso 🔒. Ojo: `matches` sigue siendo de lectura pública en Firebase.
- Pestaña por defecto: Disponibilidad mientras el plazo esté abierto; después, Horarios. `?ver=horarios` abre esa.

- Hasta que se guardan los Ajustes por primera vez se usa `DEFAULT_CONFIG` del código.
- Las horas van de 30 en 30 min (`STEP`). Las de madrugada cuentan como final del mismo día (`dayRange`, `abs`).
- `frontenisCortes` es el torneo de verano (otro repositorio): **no lo toques**.

## Reglas (lo que hay que respetar)

- Cualquiera puede **crear** una respuesta y leer, cambiar o borrar **la suya** si conoce su id (enlace `?editar=<id>`).
- **Listar** respuestas o leer el listado de parejas sin ser organización devuelve 401. Pruébalo desde fuera tras
  cada cambio de reglas (`curl …/frontenisInvierno/respuestas.json` tiene que dar 401).
- Solo se aceptan los campos de arriba; cualquier otro da 401. Si añades un campo a `respuestas`, añádelo a las reglas.
- **Añadir a alguien a la organización** = darle la contraseña. Para quitar a alguien, cambiar la contraseña.
- La condición de organización en las reglas (5 apariciones) es `auth.uid == '<uid de ORG_LOGIN>' || (email de Google
  verificado de ORG_EMAILS)`. Si se borra y se recrea la cuenta de contraseña, cambia el uid: actualizar las reglas.
- Claude no escribe contraseñas: la cuenta y su contraseña las crea Jorge en Firebase → Authentication.

## Privacidad: el repositorio es público

- **Ningún nombre de jugador en el código ni en el historial de Git.** El listado vive solo en Firebase (`parejas`).
  El repositorio se recreó el 9/12/2026 precisamente para borrar una versión antigua que los llevaba.
- Los datos de prueba (`makeLocal`) usan nombres inventados («Ana Prueba», «Carlos Demo»…). Mantenlo así.
- La clave `apiKey` de Firebase está en el código a propósito (es pública por diseño). Está **limitada por
  referer** en Google Cloud a `frontenis-cortes.github.io`, `frontenis-cortes.firebaseapp.com`, `localhost:5860`
  y `127.0.0.1:5860`. Si pruebas en otro puerto u otro dominio, el login fallará: usa el 5860 o pide que se añada.

## Probar

- **`?demo=1`**: todo se guarda en el navegador (localStorage), sin tocar la base de datos. «Acceso organización»
  entra sin Google y hay tres parejas inventadas. Úsalo para desarrollar el cuadrante.
- Servidor local: `python -m http.server 5860 --bind 127.0.0.1` en la carpeta y abre `http://localhost:5860/?demo=1`.
- Debe seguir funcionando en iPhone (Safari desde iOS 12), Android (Chrome) y el navegador interno de WhatsApp:
  - nada de `confirm()`/`alert()`: hay un diálogo propio (`ask()`);
  - campos de 16 px para que el iPhone no haga zoom;
  - JS sin sintaxis demasiado nueva (nada de `?.`/`??` si quieres iOS 12).

## Siguiente

- Repartir los 140 partidos de grupos en los huecos cruzando las disponibilidades (`canPlay(r, d, t)`) y guardarlos
  en `matches/partidos`. Las respuestas repetidas: vale la más reciente (`matchAll()`).
- Completar las normas con Jorge (tantos por partido, no presentados, comidas).
