<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · **Español (España)** · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página se ha traducido del inglés con ayuda de IA. La versión principal es la [versión en inglés](Using-the-mod); si difieren, prevalece la versión en inglés. Las correcciones son muy bienvenidas: [cómo ayudar](Translations-es#help-with-the-translations).

## <a name="opening-the-menu"></a>Abrir el menú

En el menú principal del juego, la línea de abajo a la izquierda muestra que el mod está cargado y qué versión
tienes, justo después de la versión del juego: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Pulsa **F1** para abrir y cerrar el menú. La primera vez en cada sesión de juego se reproduce una breve introducción: un clic
muestra todo el texto, el siguiente clic abre el menú.

**Esc** vuelve atrás: de una página a la página principal, y desde la página principal sale del menú.
Retroceso y los botones Start y B de un mando hacen lo mismo, como en el menú del propio juego. Mientras el
menú está abierto, mantener Esc no te saca del juego por accidente.

Mientras el menú está abierto, el juego no recibe ninguna entrada. Haz clic en una opción para activarla o desactivarla.

**F2** usa en tu turno el objeto propio [*bala al fondo*](Cheats-and-mods-es#custom-item-shell-to-the-back), si
está activado. Si no, F2 sigue siendo del juego.

![Menú de mods](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Opciones

| Opción | Por defecto | Qué hace | Clasificación y logros |
|---|---|---|---|
| **Ayuda de memoria** | **sí** | Muestra cuántas balas cargadas y de fogueo quedan, más una fila con una bala por disparo. Las balas que has visto con el teléfono desechable o la lupa aparecen en color. | siguen abiertos |
| **Panel grande** | no | Duplica el tamaño del panel de balas. | sin efecto |
| **Registro de depuración** | no | Escribe lo que hace el mod, los FPS, los tirones y los errores en `mods\buckshot_modmenu.log` en la carpeta del juego, línea por línea en el momento en que ocurre (como máximo 128 MB). Consulta [Solución de problemas](Troubleshooting-es#the-debug-log). | sin efecto |
| **Trampas** | no | Abre la página de trampas con cuatro pestañas: el orden de las balas, invulnerable, rellenar tus vidas, el repartidor a 1 vida, elegir el objeto que sacas, tus objetos por carga, invertir la bala en la recámara, daño doble y esposas infinitas. Consulta [Trampas y mods](Cheats-and-mods-es). | bloqueados |
| **Mods** | original | Abre la página de mods con tres pestañas: *el repartidor lo sabe todo* (una partida hardcore), vidas, balas y objetos por carga, el pool de objetos y el objeto propio *bala al fondo*. Consulta [Trampas y mods](Cheats-and-mods-es#mods). | bloqueados |
| **Gráficos** | original | Abre la página de gráficos con tres pestañas: resolución 3D hasta 8K, supermuestreo, un límite de render beta hasta 16x, MSAA, FXAA, TAA, filtros de texturas, calidad de sombras, resplandor, el filtro retro, brillo, nitidez, anti-bandas, VSync, un límite de FPS, y dónde se ubican los FPS y el panel de balas. Consulta [Gráficos](Graphics-es). | sin efecto |

Tus ajustes se guardan y siguen igual la próxima vez que inicies el juego.

**Trampas**, **Mods** y **Gráficos** abren cada uno una página con pestañas. Haz clic en una pestaña para cambiar a ella; una estrella (\*)
junto al nombre de una pestaña significa que se cambió un ajuste en ella. Un clic cambia un ajuste al valor siguiente y un
clic derecho al anterior. **[ RESTABLECER ]** devuelve toda la página al original, **[ VOLVER ]**
regresa a la página principal. Todos los detalles están en las páginas [Trampas y mods](Cheats-and-mods-es) y
[Gráficos](Graphics-es).

## <a name="the-shell-display"></a>El panel de balas

Durante una partida de un jugador, el panel de balas muestra la información del mod. Está arriba a la izquierda;
puedes moverlo a otra esquina o al centro de arriba o de abajo con **Panel de balas** en la pestaña PANTALLA
de la página [Gráficos](Graphics-es#screen).

![Panel de balas](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`CARGADAS 2 DE FOGUEO 3`**: las balas que quedan (ayuda de memoria). Los números se quedan en pantalla durante toda
  la partida; entre dos cargas muestran `CARGADAS 0 DE FOGUEO 0`.
- **La fila de balas**: una bala por disparo, la primera está en la recámara (marca amarilla).
  - **Contorno gris**: una bala que no has visto.
  - **Rojo / azul**: cargada / de fogueo. Sin *orden de las balas*, solo aparecen en color las balas que **tú** has visto con el teléfono desechable o
    la lupa. Se van moviendo cuando se disparan o expulsan balas, y un inversor las
    invierte. Las balas que mira el repartidor se quedan grises. Después de la siguiente carga, todo vuelve a ser gris.
  - Con la trampa **orden de las balas**, todas las balas aparecen en color: el orden exacto.
- Cuando la opción de daltonismo del juego está activada, las balas usan sus colores para daltónicos (blanco = cargada, gris oscuro
  = de fogueo).
- **`HARDCORE`**: el mod *el repartidor lo sabe todo* está activado: el repartidor conoce cada bala.
- **`DUELO`**: *el repartidor lo sabe todo* y *orden de las balas* están activados a la vez: un duelo en igualdad de condiciones.
- **`TRAMPAS`** / **`MODS`**: hay otras trampas u otros mods activados.
- **`F2 = BALA AL FONDO (QUEDAN 2)`**: el objeto propio
  [*bala al fondo*](Cheats-and-mods-es#custom-item-shell-to-the-back) está activado, con este número de usos
  restantes en la carga actual.
- **`EN LA RECÁMARA: INVERTIDA, DESCONOCIDA`**: un inversor ha invertido la bala de la recámara. La ayuda de memoria no
  revela en qué se convirtió y mantiene los números de antes.
- **`TRAMPAS DESACTIVADAS: FALTA LA PROTECCIÓN`**: hay trampas o mods activados, pero el mod no puede bloquear
  la subida ni los logros de forma segura en este momento, así que se quedan sin efecto (ver más abajo).
- **`CLASIFICACIÓN: SÍ / NO`**: si esta partida todavía podría subirse a la clasificación. Esta línea siempre
  se muestra durante una partida.

## <a name="leaderboard-and-achievements"></a>Clasificación y logros

- El juego solo sube puntuaciones en **Double or Nothing**, al final de una partida.
- La **ayuda de memoria** solo muestra lo que podrías llevar en la cuenta tú mismo (los números que anuncia el juego,
  menos las balas que has visto disparar o expulsar, más las balas que te mostraron el teléfono desechable o la lupa).
  La clasificación sigue abierta con ella.
- En cuanto **una trampa o un mod** estuvo activado durante una partida, aunque sea un momento, o se usó un botón de trampa, esa partida
  queda marcada: el mod bloquea su subida e impide que se desbloqueen los **logros de Steam** del juego hasta
  que termine la partida. Desactivarlo de nuevo no quita la marca. La siguiente partida empieza limpia.
- *El repartidor lo sabe todo* hace el juego más difícil, pero cambia las reglas, así que cuenta como un mod igual que los demás.
- Para activar la primera trampa o el primer mod en mitad de una partida limpia, tienes que **hacer clic una segunda vez
  en 4 segundos**, para no perder una partida por accidente.
- Si el mod no puede bloquear la subida o los logros de forma segura (por ejemplo, después de una actualización del juego), las trampas
  y los mods se quedan sin efecto en esa partida. El menú muestra entonces
  `ESTA PARTIDA: TRAMPAS SIN EFECTO (FALTA LA PROTECCIÓN)`.
- En **multijugador**, el menú y todas las funciones de juego están desactivados. Solo los ajustes gráficos que has elegido siguen
  activos, porque solo cambian cómo se dibuja el juego en tu propia pantalla.
- Los ajustes gráficos nunca afectan a la clasificación ni a los logros.

La parte de abajo del menú siempre te dice cómo estás, por ejemplo `ESTA PARTIDA: CLASIFICACIÓN POSIBLE` o
`ESTA PARTIDA: SIN CLASIFICACIÓN - HUBO UNA TRAMPA ACTIVA`. Fuera de una partida muestra lo que pasará en la
**próxima** partida.

## <a name="language"></a>Idioma

El mod sigue automáticamente el ajuste de idioma del juego. Consulta [Traducciones](Translations-es).
