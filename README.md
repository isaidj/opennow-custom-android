# OpenNOW Custom Android

Builds personalizados de **OpenNOW** (`com.opencloudgaming.opennow.custom`) para GeForce NOW con controles táctiles avanzados por juego y **actualizador integrado**.

## Última versión: `v2.6.8-auto-updater` (`versionCode: 225`)

- **APK firmado (universal):** [`OpenNOW-Custom-2.6.8-AutoUpdater.apk`](./OpenNOW-Custom-2.6.8-AutoUpdater.apk) (92.3 MiB)
- **SHA-256:** `5a972aa40a815726baffd232f8d84983b450acdd89b62a7fac0520265a5de059`
- **Actualizador integrado:** A partir de esta versión la app consulta automáticamente `latest.json` en este repositorio, verifica el SHA-256 y muestra la opción de **Actualizar** dentro de la propia app para futuras versiones (`v2.6.9+`).

### Qué incluye `v2.6.8-auto-updater`
1. **Actualizador nativo integrado dentro de la app** (Ajustes / aviso automático al abrir) apuntando a `latest.json` con barra de progreso y verificación SHA-256.
2. **Arrastre → Stick Derecho (`DragToRightStick`) con Aim Assist real** en modo Gamepad:
   - Arrastra en la mitad derecha → gira la cámara como mando Xbox real (THE FINALS mantiene el Aim Assist 100% activo).
   - Al detener el dedo (sin levantarlo), el stick vuelve a `(0, 0)` al instante (`<28 ms`).
   - Mantener y arrastrar el botón **`ADS+Fire` (`LT+RT`)** controla el **Stick Derecho** sin fugas de mouse.
3. **Joystick dinámico estilo Minecraft (mitad izquierda amplia `44% × 80%`)** en todos los presets (tanto Teclado+Mouse como Gamepad) + **Auto-Sprint**.
4. **Zona central-derecha de cámara 100% despejada** (`x = 0.45..0.77, y = 0.20..0.78`).
5. **Layouts curados por juego:**
   - **THE FINALS (4):** `2 Dedos Pro (ADS+Fire)`, `3 Dedos Claw`, `4 Dedos Claw Pro` y `2 Dedos Gamepad (Aim Assist)`.
   - **World of Warcraft: Forever (2):** `MMO Cámara RMB` automática y `Modo Cursor` libre.
   - **The Witcher 3: Wild Hunt (2):** `Touch (Cámara Drag)` con Ataque Fuerte 1-Tap (`Shift+LMB`) y `Gamepad (Arrastre Stick)`.
