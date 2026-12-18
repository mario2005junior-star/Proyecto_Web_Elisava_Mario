# Referencia visual: paleta y tipografía

Referencia principal: loket.design (estudio de diseño de producto). Captura guardada en `referencia-visual/loket-design-paleta.png`.

## Paleta de la referencia

| Nombre en la web | Hex | Variable en `style.css` | Uso |
|---|---|---|---|
| Rojo | `#E43D12` | `--rojo` | Titulares grandes, acentos, gráfica |
| Rosa | `#D6536D` | `--rosa` | Acentos secundarios |
| Rosa claro | `#FFA2B6` | `--rosa-claro` | Acentos suaves |
| Amarillo | `#EFB11D` | `--amarillo` | Acentos y gráfica |
| Crema | `#EBE9E1` | `--crema` | Fondo general |

Colores de texto añadidos para cumplir contraste (WCAG, 4,5:1 en texto pequeño):

| Hex | Variable | Contraste sobre crema |
|---|---|---|
| `#2a1206` | `--tinta` | texto principal |
| `#B92E0E` | `--rojo-texto` | 4,99:1 |
| `#6B6259` | `--gris-texto` | 4,91:1 |

## Tipografía

- Titulares, menú, etiquetas y botones: `"BBH Bartle", Impact, sans-serif`. Es la grotesca de palo seco de la referencia, en mayúsculas muy grandes.
- Cuerpo de texto: `"IBM Plex Serif", Georgia, serif`, tamaño base de 22 px.
- Frases de cada apartado (`.frase`): `"Archivo"` expandida (125 %) en semi negrita (600), en línea con los titulares.
- Las fuentes están en la carpeta `fonts/` y se cargan desde `fonts.css` (`@font-face`), sin servicios externos. Archivo está en `fonts/Archivo-latin-wdth.woff2`. Si no se cargan, el navegador usa la letra de respaldo (Impact o Georgia).

## Notas

- La paleta de la web sale directamente de la referencia. Los dos colores de texto son una excepción para cumplir el contraste.
- Si cambian los colores, actualizar `:root` en `style.css` y esta tabla a la vez.
