# Cómo crear e instalar Mi Pixel Art (desde el celular)

## 1. Subir el proyecto
1. Entra en github.com con el navegador y crea una cuenta.
2. Toca **+ > New repository**. Nombre: `mi-pixel-art`. Marca **Add a README file** y créalo.
3. Toca **Add file > Upload files**, elige `proyecto.zip` (sin descomprimir) y toca **Commit changes**.

## 2. Crear el compilador
1. Toca **Add file > Create new file**.
2. Como nombre escribe exactamente: `.github/workflows/apk.yml`
3. Abre el archivo `apk.yml`, copia todo su texto y pégalo.
4. Toca **Commit changes**.

## 3. Descargar el APK
1. Abre la pestaña **Actions** (si no la ves, pide "sitio de escritorio").
2. Espera a que "Crear APK" tenga una marca verde.
3. Entra en esa ejecución y, en **Artifacts**, descarga `MiPixelArt-apk`.
4. Se descarga un zip. Descomprímelo: dentro está `app-debug.apk`.

## 4. Instalar
1. Toca `app-debug.apk`.
2. Android pedirá permiso para instalar apps desconocidas. Actívalo solo para la app desde la que lo abres.
3. Toca **Instalar**. Al terminar puedes desactivar el permiso.

Necesitas Android 10 o superior.

## Si sale una marca roja
Entra en la ejecución, abre el paso que falló, copia el error y envíamelo.

## Notas
- Es un APK de prueba. Para publicarlo en Google Play hace falta otra firma y otro formato (AAB).
- La clave de firma incluida es de prueba y no es secreta.
- Antes de desinstalar, usa **Guardar proyecto**: al desinstalar se borra la galería.
