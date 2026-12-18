# Surco

Reproductor liviano para escuchar los discos de **Mastifal** desde Bandcamp, sin anuncios,
pensado para una Android TV modesta (navegador TV Bro) y control remoto con cruceta.

## Contenido
- `index.html`: toda la aplicación (un solo archivo).
- `letras/`: un JSON por disco (nombre = id de Bandcamp) con los temas y sus letras.

## Instalación
Publicar el repositorio con GitHub Pages (rama `main`, carpeta raíz).

## Funciones
- Biblioteca de 9 discos con portada y año, sin scroll en pantallas de 960×540 a 1920×1080.
- Reproductor de Bandcamp con autoplay y reconexión automática si internet se corta más de 30 s.
- Visor de letras a pantalla completa: ◀ ▶ cambia de tema, ▲ ▼ desplaza, A−/A+ (o PageUp/PageDown) cambia el tamaño, Atrás cierra.
- Modo noche: pantalla negra; se sale con cualquier tecla o con el sol.
- Temporizador para dormir (30/60/90 min).
- Anti-salvapantallas: Wake Lock + video fantasma, siempre los dos juntos.
- `noindex`: no aparece en buscadores.

## Letras
Todos los campos `letra` están vacíos; el visor muestra "Letra no disponible para este tema".
Para agregar una, editá el `.json` del disco y pegá el texto en `letra` (saltos de línea con `\n`).
Usá solo letras que tengas derecho a publicar.

## Notas
- Requiere internet (Bandcamp).
- Probado en navegador de escritorio simulado; no se probó en un televisor físico.
