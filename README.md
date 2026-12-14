# Valkyr Play (Android)

Cliente personalizado de GeForce NOW para Android (`com.opencloudgaming.opennow.custom`) basado en OpenNOW, con identidad **Valkyr Play**, **Valkyr Duo** (juego compartido en vivo), motor táctil avanzado por juego, VSync adaptable a 120 Hz y **actualizador integrado dentro de la app**.

## Última versión: `v2.8.0-valkyr-play` (`versionCode: 231`)

- **APK firmado (universal):** [`Valkyr-Play-2.8.0-Android.apk`](./Valkyr-Play-2.8.0-Android.apk) (92.3 MiB)
- **SHA-256:** `eaa726cd32ece46332ce3746563bc6ece662e1691bac5a67f06a7855a9b71a42`
- **Auto-actualización:** Si ya tienes `v2.6.8`–`v2.7.3` instalada, abre la app y te avisará automáticamente para descargar e instalar `v2.8.0-valkyr-play` con verificación SHA-256 sin perder sesión ni layouts.

### Novedades de `v2.8.0-valkyr-play` — **Valkyr Duo**
- **Invitado sin cuenta de GeForce NOW:** Nuevo botón **💜 Unirse con Valkyr Duo (sin cuenta GFN)** desde la pantalla inicial (y en Ajustes Generales). Solo pega el enlace `/join/<CÓDIGO>` o ingresa el código de 6 caracteres para ver la partida por WebRTC con audio y controlar el juego desde Android con mando Bluetooth/USB o el gamepad táctil Xbox integrado.
- **Host completo desde Android:** Nuevo botón **💜 Valkyr Duo** dentro del stream para abrir una sala, compartir el enlace por WhatsApp con el menú nativo de Android y retransmitir tu video por WebRTC al invitado.
- **3 modos de juego compartido:**
  - **Relevo (Pasa el mando):** Un jugador controla a la vez; ideal para *Detroit: Become Human* o *Resident Evil 2*.
  - **Copiloto:** Ambos mandos se fusionan en el Jugador 1 (puedes ayudarla en tiempo real en jefes o persecuciones).
  - **Jugador 2:** El invitado entra como segundo mando para juegos cooperativos locales (*It Takes Two*, *Overcooked*, etc.).
- **Mecánicas diseñadas para jugar en pareja:**
  - **✋ Pedir mando** con notificación interactiva para aceptar o rechazar en el Host.
  - **🆘 ¡Sálvame! (Botón de Pánico):** Devuelve el control instantáneamente al Host en momentos tensos.
  - **Etiquetas de personaje y turno** (ej. *Connor* / *Kara* / *Markus*).
  - **👆 Puntero Láser / Ping** para señalar objetos o puertas en pantalla sin quitar el mando.
  - **Modo Solo Mando** para usar Valkyr Duo junto a Discord si prefieres ver el video allí.
  - **Seguridad:** Guardián de desconexión automática (1.5 s) y filtro de atajos peligrosos.
- **Compatibilidad LAN directa:** Activado soporte de tráfico local (`ws://<IP-LAN>:47820`) para conectar directo a tu Mac en la misma red o por Tailscale.
