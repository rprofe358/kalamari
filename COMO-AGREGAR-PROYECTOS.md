# Cómo agregar un proyecto a Kalamarí

Todo el portafolio sale de dos cosas que están en el repositorio:

```
index.html
lab.html
proyectos.json          ← la lista de proyectos (textos)
proyectos/
  renova/
    portada.webp        ← la imagen de la tarjeta
    01.webp, 02.webp…   ← la galería del detalle
    loop.mp4            ← opcional: video corto que se mueve en la tarjeta
  zoe/
  …
```

## Pasos

1. Crea una carpeta nueva dentro de `proyectos/`, con nombre corto, en minúsculas y sin espacios ni tildes. Ejemplo: `proyectos/cafe-del-mar/`.
2. Dentro pon las imágenes exportadas para web:
   - Formato `.webp` (o `.jpg`), con el lado largo de 1600 px y un peso de 150 a 400 KB cada una.
   - `portada.webp`: la imagen de la tarjeta, con el lado largo de 900 px. Se recorta al centro, así que deja lo importante en el medio.
   - Nombres sin espacios: `01.webp`, `02.webp`…
3. Si quieres movimiento en la tarjeta, agrega `loop.mp4`: entre 4 y 6 segundos, sin audio, de 540 px en su lado corto y menos de 3 MB.
4. Abre `proyectos.json` y copia un bloque existente. Cambia los textos y pon la lista de imágenes.
5. Sube los cambios a GitHub. La página se actualiza sola en uno o dos minutos.

## Campos de cada proyecto

| Campo | Qué es | Ejemplo |
|---|---|---|
| titulo | Nombre visible | "Renova · identidad y contenido" |
| disciplina | Uno de los 8 brazos | identidad, editorial, web, apps, foto, video, marketing, formacion |
| año | Año del proyecto | 2026 |
| cliente | Para quién fue | "Renova" |
| resumen | Una o dos frases para la tarjeta | |
| detalle | Texto largo del detalle (usa \n para saltar de línea) | |
| etiquetas | Separadas por comas | "Logo, Manual, Redes" |
| carpeta | Dónde están sus archivos | "proyectos/renova" |
| portada | Imagen de la tarjeta | "portada.webp" |
| imagenes | Lista de la galería | ["01.webp", "02.webp"] |
| loop | Video corto de la tarjeta (opcional) | "loop.mp4" |
| video | Video largo: enlace de YouTube, Vimeo o Drive (opcional) | "https://youtu.be/XXXXXXXXXXX" |
| formato | "vertical" si el video es 9:16 | "vertical" |
| pdf | Enlace al PDF completo en Drive (opcional) | |
| enlace | Sitio o publicación externa (opcional) | |
| destacado | "si" para que salga grande y primero | "si" |
| estado | "borrador" para ocultarlo sin borrarlo | "borrador" |

El orden en que aparecen los proyectos es el orden del archivo: primero los destacados y luego el resto.

## Qué va dónde

- **Imágenes y loops cortos** → en el repositorio, dentro de `proyectos/<nombre>/`.
- **Videos largos** (reels completos, bodas, animaciones de más de 10 s) → súbelos a YouTube (puede ser "no listado") o a Vimeo y pega el enlace en `video`.
- **PDF pesados** (brochures, manuales) → en Drive, compartidos como "cualquiera con el enlace", y pega el enlace en `pdf`.
- **Originales** (.ai, .psd, .aep, RAW) → se quedan en tu disco. Nunca van al repositorio.

GitHub rechaza archivos de más de 100 MB y el repositorio conviene mantenerlo por debajo de 1 GB.
