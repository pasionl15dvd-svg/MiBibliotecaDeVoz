# Mi Biblioteca de Voz — prototipo Android v0.1

Proyecto fuente para Android Studio (Java, Android Gradle Plugin 8.7.3, JDK 17).

## Instalar
1. Instala Android Studio en una computadora y abre esta carpeta como proyecto.
2. Permite la sincronización de Gradle (necesita internet para dependencias).
3. Conecta tu Android por USB con depuración USB activada, o usa un emulador.
4. Pulsa Run para instalar. Para generar un APK, usa Build > Build APK(s).

## Funciones implementadas
- Seleccionar PDF mediante selector de archivos de Android.
- Extraer texto seleccionable usando PDFBox Android.
- Lectura TTS local, reproducción, pausa, continuación y detención.
- Ajustar velocidad de 0.5x a 2.0x.
- Recordar progreso por URI de documento y velocidad.

## Límites actuales
- No se ha compilado ni probado en un dispositivo en este entorno: es código fuente, no APK verificado.
- No admite todavía EPUB, DOCX, OCR, voces en la nube, resaltado sincronizado, biblioteca persistente ni preguntas con IA.
- La lectura no continúa con pantalla apagada: requiere implementar un servicio de medios en primer plano.
- Los PDF grandes pueden consumir memoria; conviene extraer por páginas en una siguiente versión.
- La calidad y disponibilidad de voces depende del motor TTS instalado en Android.
