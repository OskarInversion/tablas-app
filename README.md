# Mates jugando

App web instalable (PWA) para que niños de 8 a 12 años practiquen tablas de multiplicar (0 a 10), divisiones exactas, sumas y restas hasta 100, por separado o mezcladas. Temas: dragones, baloncesto y lagartija. Funciona sin conexión y guarda el progreso solo en el dispositivo.

**Dirección de la app:** https://oskarinversion.github.io/tablas-app/

## Instalarla en Android
1. Abre la dirección de arriba con **Chrome** en el móvil o la tableta.
2. Toca **Instalar la app** en la pantalla de inicio, o el menú ⋮ > **Instalar aplicación** (en algunas versiones: **Añadir a pantalla de inicio**).
3. Ábrela una vez con internet. Después funciona sin conexión.

## Puntos
Solo puntúan los aciertos: 100 puntos de base y hasta 100 más por rapidez (todo el extra si responde en 1,5 s o menos, y baja hasta 0 a los 8 s). Con teclado hay 1,5 s más de margen, y en sumas y restas de dos cifras, 2 s más. Máximo por ronda: 2.000 puntos.

## Datos
- El progreso se guarda solo en ese dispositivo (localStorage). Desinstalar la app o borrar los datos de Chrome lo elimina.
- En Zona de adultos > Copia de seguridad puedes descargar una copia y restaurarla.

## Actualizar
Cuando cambies archivos, sube en `sw.js` el valor de `VERSION` (por ejemplo `tablas-v5`). GitHub Pages publica los cambios de la rama `main` en uno o dos minutos y la app se actualiza la siguiente vez que se abra con internet.
