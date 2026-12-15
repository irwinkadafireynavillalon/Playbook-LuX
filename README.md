# Playbook LuX

Aplicación Android nativa Kotlin/Jetpack Compose para biblioteca y bóveda de textos/libros, reproducción de audio, listas, marcadores, estadísticas de escucha, traducción y conversión de texto a voz. Incluye servicios de reproducción, widgets/tiles y tareas de mantenimiento.

## Requisitos
- Android Studio y JDK 17.
- Android SDK Platform 36 / Build Tools 36.
- Android 10 (API 29) o superior, según `app/build.gradle.kts`.
- Internet para descargar dependencias Gradle.

## Compilar
El repositorio incluye Gradle Wrapper:
```bash
chmod +x gradlew
./gradlew --version
./gradlew clean assembleDebug
./gradlew test
./gradlew lint
``
APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Android Studio
Abre la carpeta raíz, espera la sincronización de Gradle y selecciona la variante `debug`. Para instalar en un dispositivo conectado: `./gradlew installDebug`.

## Release
La variante Release requiere un keystore de publicación. Configura `KEYSTORE_PATH`, `STORE_PASSWORD` y `KEY_PASSWORD` como variables/secretos seguros. No guardes el keystore ni contraseñas en Git. Mantén el mismo certificado para actualizaciones de instalaciones existentes.

## Funciones
Revisa `app/src/main/java/com/example`: almacenamiento local/Room, biblioteca, carpetas, listas, reproductor, servicio multimedia, widgets, traducción, TTS, conversión, ajustes y papelera. Consulta `FEATURES.md`, `ARCHITECTURE.md`, `DEPENDENCIES.md` y `EXTERNAL_TODO.md` para el estado técnico detallado.

## Diagnóstico
`./gradlew test lint --stacktrace`. Si falla una dependencia, comprueba JDK, SDK instalado y repositorios Google/Maven Central. Las funciones que dependan de permisos, servicios o proveedores externos deben probarse también en dispositivo.
