# Charts de sellos y artistas (versión web)

Escribes el nombre de un sello o de un artista y ves todo lo que ha publicado, con información de MusicBrainz, ListenBrainz y Wikipedia (oyentes, escuchas, etiquetas, canciones, textos y artistas similares, sin clave) y vídeos de YouTube. Funciona solo en el navegador, sin servidor: lo que buscas se guarda en su IndexedDB.

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/charts-web/)

Es la versión para GitHub Pages de dos servicios con servidor, `charts_sellos` y `charts_artistas`. Aquellos son más rápidos y buscan los vídeos por adelantado con `yt-dlp`.

Forma parte de [tumtumpa](https://volteret4.github.io/tumtumpa-web/). Para instalar las versiones con servidor, [mira su instalación](https://github.com/volteret4/tumtumpa-web#instalación).

## Uso

**Versión pública:** [sellos](https://volteret4.github.io/charts-web/sellos/) y [artistas](https://volteret4.github.io/charts-web/artistas/). Escribe un nombre y elige la coincidencia correcta.

Pulsa ⚙ y añade tus claves (todas opcionales). Se quedan en este navegador y solo se envían a la API de cada servicio.

| Clave | Para qué | Si no la pones |
|---|---|---|
| [Token de Discogs](https://www.discogs.com/settings/developers) | Segunda fuente de catálogo | Solo se usa MusicBrainz |
| [API key de YouTube](https://console.cloud.google.com/apis/library/youtube.googleapis.com) | Buscar vídeos al pulsar un disco | Pegas los enlaces a mano |

Last.fm cerró su API gratuita en diciembre de 2026; desde entonces los datos de cada disco salen de MusicBrainz y ListenBrainz y no hace falta ninguna clave.

La API key de YouTube conviene restringirla en Google Cloud a la API de YouTube Data y a la dirección de esta web.

## Instalación

No hace falta instalar nada: usa la versión pública. Para tener tu propia copia:

```bash
git clone https://github.com/volteret4/charts-web.git && cd charts-web
```

```bash
python3 -m http.server 8000
```

Se abre en <http://localhost:8000>. También puedes hacer un fork y activar GitHub Pages.

## Diferencias con la versión con servidor

- **Vídeos**: se buscan al pulsar cada disco, no por adelantado, porque cada búsqueda gasta 101 unidades de una cuota gratuita de 10 000 al día: unas 100 búsquedas. Lo encontrado queda guardado y no se vuelve a gastar.
- **Trabajos**: solo avanzan con una pestaña abierta. Si la cierras, siguen al volver a abrir sin repetir lo guardado. Con varias pestañas trabaja una sola, para respetar los límites de cada API.
- **Datos**: están en este navegador. No se comparten entre dispositivos, y borrar los datos del sitio los elimina.
- No hay iconos de «ya lo tengo», que dependen de un servicio privado.

## Limitaciones

- Dos ediciones con títulos distintos («Beat» y «Beat (Remastered)») cuentan como discos distintos.
- Un catálogo muy grande tarda: MusicBrainz y Discogs admiten una petición por segundo.
- En `usuario.github.io`, todas las páginas de un mismo usuario comparten el almacenamiento del navegador: cualquier otra página publicada en ese dominio podría leer estas claves. Por eso importa restringirlas.

## Desarrollo

No hay compilación ni dependencias:

```bash
python3 -m http.server 8000
```

```bash
node --test test/
```

- `shared/core.js`: normalizar, clasificar, juntar catálogos y puntuar vídeos. Sin navegador ni red.
- `shared/net.js`: clientes de MusicBrainz, Discogs, ListenBrainz, Wikipedia y YouTube, con ritmo y reintentos.
- `shared/store.js`: IndexedDB.
- `shared/backend.js`: las rutas `/api/*` del servidor, dentro del navegador, y los trabajos.
- `shared/app.js`: la interfaz. La misma de los servicios con servidor.
- `sellos/` y `artistas/`: una página para cada uno, sobre el código de `shared/`.
