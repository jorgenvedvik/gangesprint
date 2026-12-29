# Gangesprint

Løpespill i 3D som lærer deg den lille gangetabellen. Ren HTML og JavaScript uten byggesteg.

- `index.html`: hele spillet
- `three.min.js`: Three.js r160 (MIT)
- `sw.js`: gjør at spillet virker uten nett
- `manifest.webmanifest` og `icons/`: app på hjemskjermen

Rekorder, mynter og fremgang lagres i nettleseren på enheten (localStorage). Behold nøkkelen `gangesprint1` ved endringer, ellers forsvinner de.

Kjør lokalt: `python3 -m http.server`
