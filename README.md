# Valkyr Play (Android)

Cliente personalizado de GeForce NOW para Android (`com.opencloudgaming.opennow.custom`) basado en OpenNOW, con identidad **Valkyr Play**, motor táctil avanzado por juego, VSync adaptable a 120 Hz y **actualizador integrado dentro de la app**.

## Última versión: `v2.7.3-valkyr-play` (`versionCode: 230`)

- **APK firmado (universal):** [`Valkyr-Play-2.7.3-Android.apk`](./Valkyr-Play-2.7.3-Android.apk) (92.3 MiB)
- **SHA-256:** `9209549b4c68d8d830a06e5a111527da61ab48ea4c97094939dcf70e47edcac7`
- **Auto-actualización:** Si ya tienes `v2.6.8`–`v2.7.2` instalada, abre la app y te avisará automáticamente para descargar e instalar `v2.7.3-valkyr-play` con verificación SHA-256 sin perder sesión ni layouts.

### Novedades de `v2.7.3-valkyr-play`
- **Aislamiento estricto por juego (arquitectura escalable):**
  - Cada diseño guardado por juego (`GameTouchLayout`) es ahora **100% autónomo**: controla su propio modo de entrada (`Mando` vs. `Teclado + Ratón`), `aimMode` (`Rueda ARPG`, `Arrastre → Stick Der.`, `Clásico`), `joystickMode`, ratón táctil, botones y tema **sin escribir ni contaminar nunca el perfil global `androidTouch`**.
  - Abrir *Path of Exile 2*, *THE FINALS*, *WoW* o *The Witcher 3* ya **nunca afecta** a juegos sin perfil propio como **Valheim** o cualquier otro juego de tu biblioteca.
  - Si modificas controles o aplicas una plantilla estando dentro de un juego que usaba el diseño predeterminado, Valkyr Play **crea automáticamente un perfil aislado para ese juego** manteniendo limpio el predeterminado global.
  - **Auto-reparación única al actualizar:** limpia automáticamente el perfil global que había quedado con la Rueda ARPG de PoE 2 en `v2.7.0`–`v2.7.2`, devolviendo de inmediato el mando estándar a Valheim y demás juegos mientras conserva intacto el perfil de PoE 2.
- **Corrección visual:** eliminadas las insignias duplicadas (`A`+`A`, `RB`+`RB`) y los textos internos `extra1`/`extra2` cuando un botón no usa íconos personalizados.
