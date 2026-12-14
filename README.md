# Valkyr Play (Android)

Cliente personalizado de GeForce NOW para Android (`com.opencloudgaming.opennow.custom`) basado en OpenNOW, con identidad **Valkyr Play**, motor táctil avanzado por juego, VSync adaptable a 120 Hz y **actualizador integrado dentro de la app**.

## Última versión: `v2.7.1-valkyr-play` (`versionCode: 228`)

- **APK firmado (universal):** [`Valkyr-Play-2.7.1-Android.apk`](./Valkyr-Play-2.7.1-Android.apk) (92.2 MiB)
- **SHA-256:** `4aa0cdb509d4d396008a48e045a362672a3dddd3f1a15f18b517ac7188d03a51`
- **Auto-actualización:** Si ya tienes `v2.6.8`, `v2.6.9` o `v2.7.0` instalada, abre la app y te avisará automáticamente para descargar e instalar `v2.7.1-valkyr-play` con verificación SHA-256 sin perder sesión ni layouts.

### Novedades de `v2.7.1-valkyr-play`
- **Insignias Xbox a color en botones de mando + selector de estilo:** cada botón con ícono muestra ahora su botón real de mando en una píldora inferior con los colores oficiales (`A` verde, `X` azul, `Y` amarillo, `B` rojo, `RB`/`RT`/`LB`/`LT`, `L3`/`R3`, `VIEW`/`MENU`, `▲`/`▼`/`◀`/`▶`). Configurable en Ajustes › Controles táctiles › **Insignia de botón de mando** (`Ícono + botón Xbox`, `Solo botón Xbox` o `Solo ícono`).
- **Path of Exile 2 · Mejoras de HUD y legibilidad:**
  - **Indicadores `LT+` dinámicos:** el botón de barra secundaria muestra `LT · SET 2 / LT · BAR 2` y al activarlo todas las habilidades y frascos pasan a mostrar `LT+RB`, `LT+A`, `LT+X`, `LT+Y`, `LT+RT`, `LT+LB`, `LT+◀` y `LT+▶`.
  - **Sin solapamientos con el HUD de PoE 2:** `Vida (◀)` y `Maná (▶)` ahora están elevados sobre la barra inferior de habilidades (dejando `RB`/`RT` y cooldowns 100% visibles), y el abanico derecho se compactó para dejar más visible el orbe azul de Maná y la lista de misiones.
  - **Portal corregido en `D-Pad ↑` (`▲`) + botón `L3` (Comparar)** añadidos en la barra superior derecha (sin mover su posición).
  - **Modo Menú / Inventario en 1 toque (`INV / UI`):** alterna al instante a un panel de menús con cruceta D-Pad completa, pestañas `LB`/`RB`, `LT`, `L3 Comparar`, botones `A/X/Y/B` con color y acción (`Aceptar`, `Usar`, `Alijo`, `Cerrar`) y mini-pad **`RS · Scroll`** para leer descripciones y pasivas con el centro 100% despejado.
- **Migración automática:** las instalaciones existentes de PoE 2 en `v2.7.0` se actualizan automáticamente al nuevo preset `v2` conservando cualquier layout personalizado del usuario.
