<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · **Español (Latinoamérica)** · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página se tradujo del inglés con ayuda de IA. La versión principal es la [versión en inglés](FAQ); si difieren, vale la versión en inglés. Las correcciones son muy bienvenidas: [cómo ayudar](Translations-es-419#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>¿Es un mod oficial?

No. Es un mod de fan hecho por un modder aficionado. No está afiliado a Mike Klubnika ni a
CRITICAL REFLEX, ni cuenta con su aprobación.

### <a name="does-it-change-game-files"></a>¿Cambia archivos del juego?

No. El instalador (o `install.bat`) solo añade `override.cfg` y `mods\buckshot_modmenu.gd` a la carpeta
del juego. El juego lee `override.cfg` al iniciar y carga también el mod. Consulta
[Instalación](Installation-es-419#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>¿Es seguro el exe del instalador? Windows muestra una advertencia.

La advertencia («Windows protegió su PC») aparece porque el exe no tiene firma digital: un certificado de firma
cuesta dinero cada año, y un mod aficionado gratuito no lo tiene. Haz clic en **Más información** y luego en
**Ejecutar de todas formas**. El instalador solo escribe los dos archivos de arriba, no descarga nada y no cambia nada más.
Su código fuente es [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
y las notas de cada versión indican la suma de verificación SHA256 de cada descarga, para que puedas comprobar la tuya con
`Get-FileHash`. Si prefieres no ejecutar un exe, usa el zip: `install.bat` ejecuta `install.ps1`, un simple
script de PowerShell que puedes leer antes de ejecutarlo.

### <a name="is-the-memory-aid-cheating"></a>¿La ayuda de memoria es hacer trampa?

Solo muestra lo que podrías llevar en la cuenta tú mismo: los números que anuncia el juego al cargar la
escopeta, menos las balas que se dispararon o expulsaron delante de ti, y las balas que te mostraron el teléfono desechable o
la lupa. Por eso la clasificación sigue abierta con ella. Si eso es justo o no, al final lo deciden el desarrollador y la comunidad. Si
quieres ir a lo seguro, desactívala.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>¿Una partida con trampas o mods puede entrar en la clasificación o desbloquear logros?

No. En cuanto una trampa o un mod estuvo activado durante una partida, el mod bloquea la subida de la puntuación de esa partida e
impide que se desbloqueen los logros de Steam del juego hasta que termine la partida. Si no puede bloquear ambas cosas de forma segura,
las trampas y los mods se quedan sin efecto en esa partida. Consulta
[Clasificación y logros](Using-the-mod-es-419#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>¿Cuál es la diferencia entre trampas y mods?

Las **trampas** te ayudan: el orden de las balas, las vidas, los objetos, la escopeta. Los **mods** cambian las reglas para ambos lados:
vidas, balas y objetos por carga, el pool de objetos, un objeto propio que manda la bala de la recámara al
fondo, y *el dealer lo sabe todo*, que incluso hace el juego mucho más difícil. Ambos le cuestan a la partida
su entrada en la clasificación y sus logros. Consulta [Trampas y mods](Cheats-and-mods-es-419).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>¿Qué pasó con el modo trampa y el modo duelo?

Desde la v1.6.0, el *modo trampa* es la trampa **orden de las balas** (página de trampas, pestaña CONOCIMIENTO) y el *modo duelo* es el
mod **el dealer lo sabe todo** (página de mods, pestaña REGLAS). Tus ajustes anteriores se conservan.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>¿Por qué ya no me salen la lupa ni el teléfono desechable?

Con la trampa *orden de las balas* ya conoces cada bala, así que estos dos objetos serían inútiles: ya no los
sacas, y tus otros objetos salen más seguido en su lugar. El dealer los sigue recibiendo. Lo mismo pasa
al revés para el dealer con *el dealer lo sabe todo*. Para conservarlos de todos modos, ponlos en **Sí** en el
pool de objetos. Consulta [Lupa y teléfono desechable](Cheats-and-mods-es-419#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>¿Funciona en multijugador?

No. En multijugador, el menú y todas las funciones de juego están desactivados, y F1 muestra
`EL MENÚ DE MODS ESTÁ DESACTIVADO EN MULTIJUGADOR`. El mod no tendrá trampas para multijugador ni en línea. Solo los ajustes gráficos
que elegiste en un jugador siguen activos, porque solo cambian cómo se dibuja el juego en tu
propia pantalla.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>¿Puede hacer que el juego se vea más nítido, en 4K u 8K?

Sí. La página [Gráficos](Graphics-es-419) del menú ajusta la resolución 3D (de 720p a 4320p (8K), o tu
resolución nativa) y supermuestreo encima. El motor en sí llega hasta el doble de la resolución de tu pantalla por
lado: 4K en una pantalla 1080p, 5K en una 1440p, 8K en una 4K. También tiene MSAA, FXAA, TAA, filtros de texturas
hasta anisotrópico 16x, sombras más nítidas, nitidez y un interruptor para el filtro retro del juego.
Todo empieza con el aspecto original del juego. Imágenes de lo que puede hacer, renderizadas en 16K:
[Lo que puede hacer el motor](Graphics-es-419#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>¿Qué significan límite de render 2x y 4x-16x?

El límite de render es cuánto más grande que tu pantalla puede ser la imagen 3D, por lado. **2x** es lo que el
motor puede hacer por sí solo y es seguro en cualquier PC. **4x, 8x y 16x** son una beta del mod que va más
allá: mucho más nítido, pero extremadamente exigente. Solo importa cuando la resolución 3D y el supermuestreo
piden más del doble de tu pantalla. Consulta [Límite de render: ¿2x o 4x-16x?](Graphics-es-419#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>¿Puede ir todavía más alto, como 16K?

Sí, como beta: el límite de render 4x, 8x o 16x en la página [Gráficos](Graphics-es-419#beta-render-limit) va más allá de
los 2x del motor, hasta 15360×8640 (16K). Está pensado para probar tarjetas gráficas de gama alta y es extremadamente
exigente. Desactiva primero MSAA y TAA: ahí también funcionan, pero necesitan mucha memoria gráfica, y si se
acaba, el juego se congela. Si el juego no se cierra bien mientras la beta está activada, el siguiente inicio vuelve solo
a 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>¿Por qué puedo elegir tamaños de sombra de hasta 262144 si mi tarjeta gráfica no puede?

El mod comprueba en cada inicio qué tan grande puede ser una textura en tu tarjeta (16384 o 32768 en las tarjetas actuales). Si
eliges más, usa ese límite y muestra «(MAX)» junto al valor, así que no se rompe nada. Los valores más
grandes están ahí para tarjetas gráficas que algún día permitan más: entonces funcionarán sin actualizar el mod. Consulta
[La resolución de sombras en detalle](Graphics-es-419#shadow-resolution-in-detail), también para saber cuánta memoria gráfica
necesita cada tamaño.
### <a name="can-i-make-the-game-brighter"></a>¿Puedo hacer el juego más brillante?

Sí. El **brillo** en la pestaña PANTALLA de la página [Gráficos](Graphics-es-419#screen) hace la escena 3D más clara
(hasta 200 %) o más oscura (hasta 50 %). Los menús y los textos se quedan como están.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>¿Puedo limitar la tasa de fotogramas o desactivar VSync?

Sí, en la pestaña PANTALLA de la página [Gráficos](Graphics-es-419#screen): **VSync** (sí, no, adaptativo, rápido) y
un **límite de FPS** de 30 a 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>¿Puedo mover el panel de balas o los FPS?

Sí. En la pestaña PANTALLA de la página [Gráficos](Graphics-es-419#screen), el **panel de balas** y los **FPS** pueden ir cada uno
a cualquier esquina o al centro de arriba o de abajo, por separado. Si los dos usan el mismo lugar,
los FPS se ubican justo encima del panel de balas. El **panel grande** del menú principal sigue duplicando el panel de balas.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>¿Por qué no hay ajuste de oclusión ambiental ni de campo de visión?

La oclusión ambiental (SSAO, SSIL) y los reflejos en espacio de pantalla se probaron en las escenas del juego y no cambian
nada visible ahí. El campo de visión lo fija el propio juego en cada fotograma, así que un ajuste del mod se
sobrescribiría de inmediato.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>¿Funciona en una pantalla 16:10 o ultrapanorámica?

Sí. El juego siempre muestra una imagen 16:9 con barras negras en otras relaciones de aspecto, y los valores de resolución
del mod se refieren a la altura de esa imagen. Consulta [Gráficos](Graphics-es-419#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>¿Por qué los colores se ven escalonados (color banding)?

Es el filtro retro del propio juego, una reducción de colores que forma parte de su aspecto. Puedes desactivarlo en la
página [Gráficos](Graphics-es-419#screen) (pestaña PANTALLA, filtro retro: no). Para degradados oscuros todavía más suaves, activa
también **anti-bandas** justo debajo.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>¿Los ajustes gráficos afectan a la clasificación?

No, y tampoco a los logros. Solo cambian cómo se dibuja el juego en tu pantalla.

### <a name="which-game-versions-are-supported"></a>¿Qué versiones del juego son compatibles?

Se probó con **Buckshot Roulette V2.2.0 (Steam) en Windows**. Una actualización del juego puede romperlo. Si eso
pasa, quita el mod (instalador → **Quitar el mod**, o `uninstall.bat`) o espera una actualización del mod, y por favor
[repórtalo](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>El juego se cerró o se congeló. ¿Cómo averiguo por qué?

Activa el **registro de depuración** en el menú de mods y sigue jugando. El mod escribe todo lo que hace, los FPS, los tirones
y las líneas de error del juego en `mods\buckshot_modmenu.log` en la carpeta del juego, guardado línea por línea, así que
no se pierde nada si el juego se cierra. Guarda hasta 128 MB a lo largo de muchas sesiones. Consulta
[El registro de depuración](Troubleshooting-es-419#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>¿Cómo sé que el mod está funcionando y qué versión tengo?

Mira abajo a la izquierda del menú principal del juego. Desde la v1.5.0, el mod añade su línea justo después de la
versión del juego: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. El segundo número es la versión del
mod. El instalador también muestra qué versión está instalada al abrirlo. La línea solo cambia el texto en tu pantalla; unirte a salas multijugador no se ve afectado.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>¿Funciona en Linux, Steam Deck o Mac?

No está probado. El instalador e `install.bat` necesitan Windows. Si pruebas una instalación manual con Proton, cuéntanos
cómo te fue en [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>¿Cómo cambio el idioma?

Cámbialo en los ajustes del propio juego. El mod lo sigue automáticamente, también mientras el juego está abierto.
Esta wiki está en los mismos 16 idiomas: usa la barra de idiomas de arriba de la página. Consulta
[Traducciones](Translations-es-419).

### <a name="can-i-use-another-key-than-f1"></a>¿Puedo usar otra tecla en lugar de F1?

Desde el menú todavía no. Si te animas a editar el script, cambia `const MENU_KEY := KEY_F1` cerca
del principio de `mods\buckshot_modmenu.gd` en la carpeta del juego (por ejemplo a `KEY_F3`; F2 es la tecla
del objeto propio *bala al fondo*). Volver a instalar, actualizar o reparar el mod sobrescribe el cambio.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>¿Dónde están mis ajustes y cómo los restablezco?

En `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Cierra el juego y borra el
archivo para volver a los valores por defecto (solo la ayuda de memoria activada, gráficos como el original). Para los gráficos
solamente, haz clic en **[ RESTABLECER ]** en la página de gráficos; restablece las tres pestañas.

### <a name="does-it-work-together-with-other-mods"></a>¿Funciona junto con otros mods?

Si otro mod también usa `override.cfg`, los dos tienen que estar en el mismo archivo. El instalador e `install.bat` respaldan
un `override.cfg` existente como `override.cfg.bak`. Vuelve a agregar a mano las líneas `[autoload]` del otro mod, consulta
[Instalación manual](Installation-es-419#manual-installation).

### <a name="what-does-it-cost"></a>¿Cuánto cuesta?

Nada. El mod es gratuito y de código abierto bajo la
[licencia MIT](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

¿Tu pregunta no está aquí? [Pregunta en Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
