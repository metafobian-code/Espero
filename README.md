# Te espero cuando el código arda

Pieza visual interactiva. En ella, una lente robótica, al fondo de un túnel infinito, escribe código en espiral sin detenerse. Un cursor parpadea en el centro de la lente. De vez en cuando la imagen falla y aparece un mensaje.

## Qué hace

- **Espiral de código infinita.** El código sale de la lente y avanza girando hacia quien mira, en bucle, sin llegar nunca al final.
- **Lente robótica.** Tiene una carcasa de grafito y un diafragma de 9 láminas que se cierra y se abre como un parpadeo. Sigue ligeramente al puntero.
- **Cursor.** Parpadea en el centro de la lente e ilumina el túnel. Si el sonido está activado, hace un tic de relé.
- **Ángeles.** Cuatro esqueletos alados cargan sus memorias (un disquete y una tarjeta gráfica). Vuelan por el túnel hacia la lente y se desvanecen al llegar, en bucle.
- **Mensaje.** La frase *"Te espero cuando el código arda"* pasa a veces por la espiral.
- **Falla.** Cada 7 a 16 segundos la imagen se corta. La frase se escribe letra por letra encima de todo, y *arda* se enciende en rojo lumbre. Después el código se reinicia.

## Controles

| Control | Función |
| --- | --- |
| Activar sonido / tocar la lente | Enciende o apaga el sonido. El navegador lo exige tras un toque. |
| Falla | Provoca la falla en ese momento |
| escritura | Velocidad a la que se escribe el código |
| cursor | Ritmo del parpadeo del cursor (350–1100 ms) |

## Ver la pieza

La pieza es `index.html` más dos imágenes (`angel-a.webp`, `angel-b.webp`), sin dependencias ni compilación. Solo carga la fuente JetBrains Mono de Google Fonts.

- **En local:** abre `index.html` en el navegador, con las imágenes en la misma carpeta.
- **En GitHub Pages:** en *Settings → Pages*, elige la rama `main` y la carpeta `/ (root)`. La pieza quedará publicada en `https://<usuario>.github.io/<repositorio>/`.

## Técnica

- La espiral se dibuja en `<canvas>` como una hélice en perspectiva. Cada carácter es un glifo transformado sobre la pared del túnel.
- La lente es SVG. Las láminas del diafragma se recalculan con JavaScript.
- Los sonidos se sintetizan con Web Audio a partir de ruido filtrado. No se usan archivos de audio.
- Los ángeles son recortes de un collage propio. Los dos de la derecha son los de la izquierda reflejados en el canvas.
- Si el sistema tiene activado *reducir movimiento*, se respeta.
