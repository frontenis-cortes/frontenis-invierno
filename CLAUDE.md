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
| Organización | Entra con Google desde «Acceso organización», al pie de la página. Solo los correos de `ORG_EMAILS` (Álvaro y Jorge) |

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
  matches           → RESERVADO PARA EL CUADRANTE (lectura pública; escribe solo la organización)
```

- Hasta que se guardan los Ajustes por primera vez se usa `DEFAULT_CONFIG` del código.
- Las horas van de 30 en 30 min (`STEP`). Las de madrugada cuentan como final del mismo día (`dayRange`, `abs`).
- `frontenisCortes` es el torneo de verano (otro repositorio): **no lo toques**.

## Reglas (lo que hay que respetar)

- Cualquiera puede **crear** una respuesta y leer, cambiar o borrar **la suya** si conoce su id (enlace `?editar=<id>`).
- **Listar** respuestas o leer el listado de parejas sin ser organización devuelve 401. Pruébalo desde fuera tras
  cada cambio de reglas (`curl …/frontenisInvierno/respuestas.json` tiene que dar 401).
- Solo se aceptan los campos de arriba; cualquier otro da 401. Si añades un campo a `respuestas`, añádelo a las reglas.
- **Añadir a alguien a la organización** = su correo de Google en `ORG_EMAILS` (index.html) **y** en las reglas:
  `auth.token.email == 'a@…'` pasa a `(auth.token.email == 'a@…' || auth.token.email == 'b@…')` en las 5 apariciones.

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

## Siguiente: el cuadrante

Ideas de partida, sin decidir:
- Fase de grupos (la imagen está en `grupos.jpg`) y luego eliminatorias, en `frontenisInvierno/matches`.
- Repartir horarios cruzando las respuestas: en la pestaña Respuestas ya están las barras de cuántas parejas pueden
  en cada media hora (`canPlay(r, d, t)`) y la exportación a CSV.
- Las respuestas repetidas de una misma pareja: vale la más reciente (`matchAll()`), las otras salen como «Superada».
- Vista pública del cuadrante y resultados, y edición solo para la organización.
