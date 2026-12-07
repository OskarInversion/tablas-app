# Tablas de multiplicar: cómo instalarla en Android

Una PWA solo se puede instalar si se abre desde una dirección **https**. Abrir el index.html desde la carpeta del móvil no sirve (no funciona el modo sin conexión ni la instalación).

## 1. Publicarla (una sola vez, gratis)
1. En el ordenador, descomprime `tablas-app.zip`.
2. Entra en https://app.netlify.com/drop y arrastra la carpeta `tablas-app`.
3. Crea una cuenta gratuita (o entra) para "reclamar" el sitio: sin reclamarlo, la dirección queda protegida con una contraseña temporal.
4. Si el sitio aparece como privado, hazlo público en sus ajustes. Te queda una dirección del tipo `https://algo.netlify.app`.

## 2. Instalarla en el móvil o la tableta
1. Abre esa dirección en **Chrome** en el Android.
2. Toca el botón **Instalar la app** de la pantalla de inicio, o el menú ⋮ > **Instalar aplicación** (en algunas versiones: **Añadir a pantalla de inicio**).
3. Abre la app una vez con internet. A partir de ahí funciona sin conexión.

## Datos
- El progreso se guarda solo en ese dispositivo. Desinstalar la app o borrar los datos de Chrome lo elimina.
- En Zona de adultos > Copia de seguridad puedes descargar una copia y restaurarla.

## Actualizar
Si cambias archivos, sube en `sw.js` el valor de `VERSION` (por ejemplo `tablas-v2`) y vuelve a arrastrar la carpeta en Netlify. La app se actualiza la siguiente vez que se abra con internet.
