# Valkyr Play (Android)

Cliente personalizado de GeForce NOW para Android (`com.opencloudgaming.opennow.custom`) basado en OpenNOW, con identidad **Valkyr Play**, **Valkyr Duo** (juego compartido en vivo), motor táctil avanzado por juego, VSync adaptable a 120 Hz y **actualizador integrado dentro de la app**.

## Última versión: `v2.8.1-valkyr-play` (`versionCode: 232`)

- **APK firmado (universal):** [`Valkyr-Play-2.8.1-Android.apk`](./Valkyr-Play-2.8.1-Android.apk) (92.3 MiB)
- **SHA-256:** `4b31b6927e43d4043da10e5f088872ee8c72c6ba565286ed429b83c4b0654751`
- **Auto-actualización:** Si ya tienes `v2.6.8`–`v2.8.0` instalada, abre la app y te avisará automáticamente para descargar e instalar `v2.8.1-valkyr-play` con verificación SHA-256 sin perder sesión ni layouts.

### Novedades de `v2.8.1-valkyr-play` — **Valkyr Duo Accesible**
- **Acceso directo arriba en Inicio:** Nuevo ícono limpio de 2 jugadores en la barra superior de la pantalla principal (sin corazones ni emojis decorativos) para entrar a **Valkyr Duo** en un toque.
- **Unirse en 1 toque sin tecnicismos:** El campo técnico de servidor queda oculto en el desplegable **Opciones**. La pantalla principal solo muestra el **código de 6 letras**, **`Pegar enlace`** (interpreta incluso mensajes completos copiados de WhatsApp y guarda el servidor en silencio), **`Escanear QR`** con la cámara (Google ML Kit integrado) y **`Unirme a la partida`**.
- **Anfitrión con QR escaneable:** Al crear una sala en Android ahora se genera un **código QR escaneable** junto al código de 6 letras y el botón **`Compartir invitación`** directo a WhatsApp/Telegram.
- **Deep links nativos:** Soporta `valkyrplay://duo/<CÓDIGO>?relay=...` para abrir invitaciones directo en la app.
- **HUD limpio con íconos vectoriales:** Todos los controles en vivo (`Pedir`, `¡Sálvame!`, `Láser`, `Táctil`, `Cerrar`) usan íconos limpios de Material Rounded.
