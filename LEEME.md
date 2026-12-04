# Pacto Rojo para Android

Proyecto Capacitor listo para generar el APK. La app está en `www/index.html`.

## Opción A: sin instalar nada (GitHub)
1. Crea un repositorio en github.com y sube todo el contenido de esta carpeta (incluida `.github`).
2. Entra en la pestaña **Actions**, abre la ejecución «Compilar APK» y espera 3-5 minutos.
3. Descarga el artefacto **pacto-rojo-apk**: dentro está `app-debug.apk`.

## Opción B: en tu computadora
Requisitos: Node 20+, JDK 17 y Android Studio (o el SDK de Android).
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.
También puedes hacer `npx cap open android` y usar Build > Build APK(s).

## Instalar en el celular
Pasa el APK al teléfono, ábrelo y permite «instalar apps de origen desconocido» cuando Android lo pida.

## Notas
- Los datos se guardan en el almacenamiento local de la app y no se sincronizan entre dispositivos.
- Este APK es de depuración. Para publicar en Google Play hace falta generar un AAB firmado.
- Las fuentes se cargan de Google Fonts; sin internet se usan fuentes del sistema.
