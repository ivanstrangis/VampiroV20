# Vampiro Folder: app de jugadores

App de jugadores de Vampiro: la Mascarada (reglas de la edición 20º aniversario, V20), hecha para la crónica *Buenos Aires by Night*. Es una página web propia que se instala en el celular como una app (PWA). Funciona sin Claude.

## Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app entera (mismas reglas, dados, creación y estética que la versión de Claude). |
| `plataforma.js` | Guarda todo en el propio teléfono (IndexedDB) y maneja descargas. |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Nombre e ícono para instalarla en la pantalla de inicio. |
| `sw.js` | Hace que abra rápido y que funcione sin conexión (salvo el Narrador IA). |
| `informe-groq.md` | Por qué Groq se cortaba antes y qué cambió. |
| `.gitignore` | Evita subir por error personajes o respaldos exportados. |

## Publicarla gratis en GitHub Pages (una sola vez)

1. Entrá a github.com con tu cuenta (si no tenés, creala; es gratis).
2. Arriba a la derecha: **+ → New repository**. Nombre: `bbn`. Marcá **Public**. Tocá **Create repository**.
3. En la página del repositorio tocá **uploading an existing file** (o **Add file → Upload files**).
4. Arrastrá **todos** los archivos de esta carpeta (incluido `.gitignore` si tu sistema lo muestra; si no, no pasa nada). No subas este informe si no querés, es opcional.
5. Abajo, **Commit changes**.
6. Entrá a **Settings → Pages**. En *Build and deployment* elegí **Deploy from a branch**, rama **main**, carpeta **/(root)**, y **Save**.
7. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/bbn/`. Ese es el link para tus amigos. No lo cambies, porque cada link guarda sus propios personajes.

Para actualizarla después: **Add file → Upload files**, subís los archivos nuevos encima y **Commit changes**. Los personajes de cada jugador no se tocan, viven en su teléfono.

### Si ya la tenías publicada (actualizar)
1. Entrá a tu repositorio en github.com.
2. **Add file → Upload files** y arrastrá todos los archivos de esta carpeta. Los que tienen el mismo nombre se reemplazan.
3. Abajo, **Commit changes**. En uno o dos minutos la web ya tiene la versión nueva.
4. En el celular cerrá la app del todo y volvé a abrirla (a veces hace falta dos veces). Sabés que es la nueva porque el menú muestra **Jugar con Claude**.

Los personajes de la versión anterior pueden no aparecer, porque esta guarda en otro lugar del teléfono: se recuperan con **Menú → Importar personaje** y el respaldo.

## Instalarla en el celular

- **Android (Chrome):** abrí el link, menú ⋮ → **Instalar app** (o **Agregar a pantalla principal**).
- **iPhone (Safari):** abrí el link, botón **Compartir** → **Agregar a inicio**.

## Narrador IA con Groq (gratis)

1. Cada jugador entra a https://console.groq.com/keys con su propia cuenta y crea una clave (empieza con `gsk_`).
2. En la app, en la pantalla **Juego** toca **Jugar con Narrador IA → Groq** (o **Menú → Motor del Narrador**), pega la clave y toca **Probar y guardar**.
3. La app ofrece pasar el personaje al Narrador IA: se elige o se crea una crónica y empieza la partida.
4. La clave queda **solo en ese teléfono**. No va en el código, ni en los respaldos, ni hay que mandarla por chat a nadie.

Sin clave la app funciona igual en **modo mesa** (ficha, tiradas, sangre, FV, salud, notas, chat de mesa); solo falta el Narrador IA.

## Jugar con Claude

Quien prefiera que narre Claude con su propia cuenta (como antes) toca **Menú → Jugar con Claude**:
1. **Bajar mi personaje** guarda el personaje en un archivo.
2. **Abrir en Claude** abre la versión de la app que corre dentro de Claude. Hay que entrar con la cuenta de Claude.
3. Allá: **Menú → Importar personaje** y elegir el archivo.

Viajan la ficha, el inventario, las notas y la crónica; la charla de la partida no. Para guardar partidas allá, el dueño de esa app tiene que sumar al jugador en **Compartir** como colaborador.

## Respaldos

- **Menú → Respaldar todo** descarga un archivo con todos los personajes, partidas, chats y notas del teléfono (sin la clave).
- **Importar personaje** acepta ese respaldo o un personaje suelto (`bbn-personaje`), también los exportados desde la versión de Claude.
- Si cambiás de teléfono o borrás los datos del navegador, sin respaldo se pierde todo. Conviene respaldar después de cada sesión.

### Pasar personajes desde la versión de Claude
En la app de Claude: ficha del personaje → **Exportar**. En la app nueva: **Menú → Importar personaje** y elegís ese archivo.

## Licencia de Vampiro

Vampiro: La Mascarada y el Mundo de Tinieblas son de Paradox Interactive. Su política de contenido de fans permite proyectos **sin fines de lucro**. Mientras la app sea gratis y sin publicidad está dentro de ese uso; cobrar, poner publicidad o subirla a las tiendas necesita revisar la licencia antes.
