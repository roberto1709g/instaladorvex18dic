# INSTALADOR ORVEX — proyecto Android

**Aplicación:** `com.orvex.instalador`
**Versión:** `1.0.0`
**Java:** 17 · **Compile/Target SDK:** 35 · **Min SDK:** 23

## Funciones implementadas en este proyecto

- Pantalla propia de INSTALADOR ORVEX y entrada de licencia de seis dígitos.
- Activación HTTPS contra `/api/activation/challenge` y `/api/activation/complete`.
- Clave ECDSA P-256 generada y protegida por Android Keystore; la clave privada no sale del teléfono.
- Descarga autorizada mediante `/api/download/challenge`, `/api/download/token` y `/api/download/apk`.
- Firma del desafío de descarga, token temporal y de un solo uso, verificación SHA-256 del APK recibido.
- Comprobación del paquete y versión esperados de ORVEX 1.7.8 y apertura del instalador oficial de Android.
- Tráfico HTTP sin cifrar deshabilitado. No hay instalación silenciosa: Android solicita la confirmación del usuario.

El servidor de producción ya tiene integradas las rutas de descarga protegida. El APK original permanece privado en el VPS en `/srv/orvex/apk/orvex-1.7.8.apk`. Este proyecto Android no debe volver a desplegar módulos de servidor ni ejecutar migraciones de base de datos.

## Compilación de prueba con GitHub Actions

1. Mantén este repositorio **privado**.
2. Coloca el contenido de este proyecto directamente en la raíz del repositorio, de modo que `.github/workflows/build.yml` quede en esa ruta exacta.
3. Confirma los archivos en la rama `main` o ejecuta manualmente el workflow **Build INSTALADOR ORVEX** desde la pestaña **Actions**.
4. Espera a que la ejecución termine correctamente.
5. Descarga el artefacto **`instalador-orvex-downloadtest`**. Contiene el APK debug de prueba.

La compilación debug añade el sufijo `.downloadtest`, por lo que su identificador es `com.orvex.instalador.downloadtest`. Se utiliza para validar el flujo sin confundirse con otras instalaciones. No distribuir esta compilación debug como versión pública.

## Activación y vinculación

Al activar una licencia, el servidor la vincula al dispositivo y Android Keystore conserva la clave privada. Si se desinstala la aplicación, Android puede eliminar esa clave y los datos locales. La licencia no se libera automáticamente; cualquier recuperación debe hacerse mediante el procedimiento administrativo autorizado.

## Antes de la distribución final

- Completar la compilación debug y probarla en el teléfono.
- Validar activación real, descarga autenticada, SHA-256 e instalación de ORVEX 1.7.8.
- Preparar una firma release protegida (keystore y secretos de GitHub Actions).
- Compilar el APK release firmado y probar la actualización/instalación final.
- Solo después generar las 100 licencias finales y verificar que queden disponibles en el panel del VPS.

No guardar claves privadas, contraseñas ni códigos de licencia dentro del repositorio.
