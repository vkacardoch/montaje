# Montaje

Editor de fotos por capas que funciona en el navegador. Se abre en https://vkacardoch.github.io/montaje/

- **Capas**: añadir fotos, ordenar, bloquear, ocultar, combinar, 16 modos de fusión, opacidad, sombra y recorte con la capa de abajo
- **Recortar**: tocar un objeto o detectar personas, lazo, pincel, rectángulo, elipse y color. Conservar, borrar o separar en otra capa
- **Deformar**: perspectiva, malla y licuar
- **Quitar** objetos con relleno, **clonar**, **borrar y restaurar**, **desvanecer**, **encuadrar**, ajustes de luz y color, efectos (ruido, brillo alrededor, contorno, resplandor, viñeta), texto, pincel y formas
- **Descargar** en PNG, JPG o WebP al tamaño original o mayor. El proyecto con capas se guarda solo en el navegador y también como archivo `.montaje`

No hay servidor ni compilación: las fotos se procesan en el dispositivo. Pruebas: `node --test tests/*.test.mjs`.

| Archivo (`js/`) | Qué hace |
| --- | --- |
| `doc.js` | Capas, historial y composición |
| `view.js`, `tools.js`, `selection.js` | Vista y gestos, herramientas, selección |
| `brush.js`, `gl.js`, `inpaint-core.js` | Pinceladas, deformaciones en WebGL2, relleno (PatchMatch) |
| `ai.js`, `pixels.js` | Segmentación con MediaPipe y ajuste al borde real |
| `store.js` | Guardado automático y archivos de proyecto |

Para probar en local: `python3 -m http.server` y abrir `http://localhost:8000`.

Incluye MediaPipe con los modelos MagicTouch y selfie segmenter, iconos de Lucide (ISC) y tipografías de Google Fonts (OFL).
