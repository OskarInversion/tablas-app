# Tablas de multiplicar

App web instalable (PWA) para que niños de 8 a 12 años aprendan las tablas de multiplicar del 0 al 10. Funciona sin conexión y guarda el progreso solo en el dispositivo.

**Dirección de la app:** https://oskarinversion.github.io/tablas-app/

## Instalarla en Android
1. Abre la dirección de arriba con **Chrome** en el móvil o la tableta.
2. Toca **Instalar la app** en la pantalla de inicio, o el menú ⋮ > **Instalar aplicación** (en algunas versiones: **Añadir a pantalla de inicio**).
3. Ábrela una vez con internet. Después funciona sin conexión.

## Datos
- El progreso se guarda solo en ese dispositivo (localStorage). Desinstalar la app o borrar los datos de Chrome lo elimina.
- En Zona de adultos > Copia de seguridad puedes descargar una copia y restaurarla.

## Actualizar
Cuando cambies archivos, sube en `sw.js` el valor de `VERSION` (por ejemplo `tablas-v2`). GitHub Pages publica los cambios de la rama `main` en uno o dos minutos y la app se actualiza la siguiente vez que se abra con internet.
