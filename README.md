# Mi SAN 21 — proyecto Android

Aplicación local para administrar un SAN semanal. Datos guardados en el almacenamiento local de la aplicación.

## Configuración inicial
- 20 participantes
- RD$1,500 por participante por semana
- RD$30,000 recaudación semanal
- 21 semanas desde el 12 de diciembre de 2026
- Turno 21 reservado para administración

## Crear el APK desde el teléfono
1. Crea un repositorio nuevo en GitHub llamado `mi-san-21`.
2. Sube todos los archivos y carpetas de este proyecto al repositorio (puedes usar GitHub en Chrome y activar "Sitio de escritorio").
3. Abre la pestaña **Actions** del repositorio.
4. Selecciona **Build Android APK** y pulsa **Run workflow** (o espera que compile tras subir los archivos).
5. Cuando termine, abre la ejecución y descarga el artefacto **Mi-SAN-21-APK**.
6. Descomprime el ZIP descargado y abre `app-debug.apk` en tu Android. Autoriza la instalación desde esa fuente si Android lo solicita.

El APK es una compilación de prueba (debug). No compartas el APK públicamente sin revisar seguridad y privacidad.

## Importante
La aplicación guarda los datos en el teléfono. Usa la sección **Respaldo** para exportar periódicamente un archivo JSON. La fecha y el orden de turnos pueden revisarse antes de iniciar el SAN real.
