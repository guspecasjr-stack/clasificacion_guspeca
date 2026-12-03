# Cambios en esta versión

## Errores corregidos
1. **Galería sin clics.** El patrón de tablero del encabezado (`.hero::before`) quedaba encima de la galería y bloqueaba las flechas y los puntitos. Se agregó `pointer-events:none` y `position:relative` a `.event-showcase`.
2. **Búsqueda con acentos.** La función `norm` solo quitaba el acento grave. Buscar "garcia" no encontraba "García". Ahora quita todos los acentos (`/[̀-ͯ]/g`).
3. **Patrocinadores en celular.** La franja inferior se quedaba vacía después de unos segundos porque la pista tenía `overflow:hidden` y se recortaba a sí misma al moverse.
4. **Patrocinadores en escritorio.** Los logos se subían encima del título "Patrocinadores" y dejaban un hueco vacío abajo. Ahora hay una ventana (`.sponsor-viewport`) que recorta, y se clona la lista completa para un bucle sin huecos. El paso se mide con la posición real de cada logo, así funciona aunque los nombres ocupen 1 o 2 renglones.
5. **Logo del club en tablet.** Con 220 px fijos tapaba el texto del encabezado. Ahora usa `clamp(72px, 15vw, 220px)`.
6. **Visor de fotos.** Ya no abre una pantalla negra al tocar una foto que no existe.
7. **Texto de respaldo encima de la foto** en la galería ("Fotografía 1 · ...").

## Limpieza
- Se eliminaron ~540 líneas de CSS con 6 bloques "FIX" que se pisaban entre sí con `!important`. Quedó un solo bloque ordenado.
- CSS inválido o sin uso: `width:360x`, `background:#0`, `var(--cream)` (no existe), clases `.section`, `.sidecard`, `.scoregrid`.
- El logo principal de la barra ya no tiene doble borde.
- Textos alternativos con el nombre de cada patrocinador, y "Plaza  y Tecnología" con doble espacio.

## Pendiente (requiere decisión o archivos del organizador)
- Faltan `FOTOS/evento-02.jpg`, `evento-03.jpg` y `evento-04.jpg`. La foto 1 de la galería es el mismo logo del club.
- Ver la revisión de datos que acompaña este archivo.
