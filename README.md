# Surco — Mastifal

## Contenido
- `index.html`: interfaz, reproductor Bandcamp, visor de letras, modo noche, temporizador para dormir, wake lock y reconexión automática.
- `letras/`: nueve archivos JSON (uno por álbum) con el catálogo de temas y las letras cuando están disponibles públicamente.
## Instalación
Subí el proyecto completo (`index.html` + carpeta `letras/`) a GitHub Pages o cualquier hosting estático. Abrí `index.html` desde el navegador de la TV.
## Funciones
- Biblioteca de 9 discos de Mastifal con portadas.
- Reproductor oficial de Bandcamp embebido (con `autoplay=true`).
- Visor de letras a pantalla completa con navegación por control remoto.
- Modo noche: pantalla negra, salir con cualquier tecla del control.
- Temporizador para dormir: 0, 30, 60 y 90 minutos.
- Wake Lock + video fantasma para evitar que la TV entre en reposo.
- Reconexión automática: si se corta Internet más de 30 segundos, recarga el disco cuando vuelve la red.
- Marca `noindex,nofollow` para que Google no indexe el sitio.
## Letras
Algunos temas no tienen letra publicada en fuentes oficiales. En esos casos el visor muestra «Letra no disponible para este tema». Los campos vacíos se pueden completar manualmente editando el JSON correspondiente en `letras/`.
## Notas
- Bandcamp requiere conexión a Internet.
- No se ha probado en un televisor físico.
