<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · **Español (España)** · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página se ha traducido del inglés con ayuda de IA. La versión principal es la [versión en inglés](Troubleshooting); si difieren, prevalece la versión en inglés. Las correcciones son muy bienvenidas: [cómo ayudar](Translations-es#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>¿Está cargado el mod?

Mira abajo a la izquierda del menú principal del juego. Cuando el mod está cargado, la versión del juego va
seguida de la línea del mod, por ejemplo `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (desde la
v1.5.0). También te dice qué versión del mod tienes. Si falta la línea, el juego no ha cargado el mod: consulta [F1 no hace nada](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Revisar el registro del juego

Muchos problemas se pueden acotar con el registro del juego:

1. **Cierra el juego.** El registro solo se escribe completo cuando el juego se cierra.
2. Abre `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (pega la ruta en la
   barra de direcciones del Explorador).
3. Busca `[ModMenu]`.

Si ves una línea como `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: ES LATAM)`, el mod está funcionando.
Si no hay ninguna línea `[ModMenu]`, el juego no ha cargado el mod. Si has cambiado ajustes gráficos,
una segunda línea como `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` los enumera.
Mientras el límite de render beta está activado, también aparece `[ModMenu] graphics: beta render on`.

> [!WARNING]
> El registro puede contener tu **nombre de Steam y tu ID de Steam**. Si lo publicas en algún lado, copia solo las
> líneas `[ModMenu]` y las líneas de error, y quita todo lo personal.

## <a name="the-debug-log"></a>El registro de depuración

Para problemas difíciles de atrapar (cierres, congelamientos, tirones, algo que solo pasa de vez en cuando),
activa el **registro de depuración** en el menú de mods. Desde ese momento el mod escribe en
`mods\buckshot_modmenu.log` en la carpeta del juego, también en sesiones posteriores, hasta que lo desactives.
Cada línea tiene una marca de tiempo y se guarda de inmediato, así que no se pierde nada cuando el juego se cierra o se congela.

Contiene:

- líneas `=== start` y `=== end` alrededor de cada sesión. Un inicio sin final significa que el juego se cerró,
  se congeló o se cerró a la fuerza. La sesión siguiente lo dice entonces en sus primeras líneas.
- Tu sistema: versión de Windows, CPU, tarjeta gráfica, la versión del controlador (solo se lee al iniciar el juego,
  porque Windows tarda unos segundos en darla), la textura más grande que permite tu tarjeta, el tamaño de la pantalla
  y de la ventana, y todos los ajustes del mod y de los gráficos.
- Todo lo que hace el mod (`[mod]`), el menú y la ventana (`[ui]`), y lo que todos en la mesa ven
  de todos modos (`[game]`: cada carga nueva con sus números, cada bala disparada o expulsada). El orden oculto solo aparece
  mientras *orden de las balas* o *el repartidor lo sabe todo* está activado, cuando la partida ya no cuenta de todos modos.
- Los FPS, la resolución 3D, la memoria de vídeo y los tirones cada 10 segundos (`[perf]`), y cada momento en que el juego
  se quedó quieto un segundo o más.
- Las líneas de error del propio registro del juego de tu última sesión de juego (`[engine]`), con las repeticiones contadas.
  Otras ejecuciones del exe del juego entre medio (por ejemplo, pruebas del mod o herramientas) se omiten, así que sus errores
  nunca aparecen como tuyos.

El registro guarda hasta 128 MB: a los 64 MB, `buckshot_modmenu.log` pasa a ser `buckshot_modmenu.old.log`
(reemplazando el anterior) y empieza un archivo nuevo. Los ID de Steam y tu nombre de usuario de Windows se ocultan, así que
puedes publicar partes en un issue. El nombre se convierte en `<user>` donde sea un nombre de carpeta en una ruta, también
fuera de `C:\Users` (por ejemplo `D:\<user>\SteamLibrary`). Si no se puede escribir en la carpeta del juego, el registro va junto a los ajustes
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) y el mod te lo dice.

## <a name="f1-does-nothing"></a>F1 no hace nada

- Si el menú principal no muestra `MOD MENU LOADED` junto a la versión del juego, el mod no se ha cargado.
  Los puntos de abajo te ayudan.
- **Reinicia el juego** si estaba abierto mientras instalabas el mod.
- Comprueba que la carpeta del juego contenga `override.cfg` y `mods\buckshot_modmenu.gd`. Si no, vuelve a ejecutar
  el instalador (entonces ofrece **Reparar**) o `install.bat` y lee sus mensajes.
- **¿Has movido el juego** a otra unidad o biblioteca de Steam? `override.cfg` guarda la ruta completa del
  archivo del mod y sigue nombrando la carpeta antigua. Vuelve a ejecutar el instalador (desde v1.8.0 lo
  detecta y ofrece **Reparar**) o `install.bat`.
- Si `override.cfg` existe pero no menciona `BuckshotModMenu`, otro mod o una herramienta lo ha reemplazado. Vuelve a ejecutar
  el instalador o `install.bat`, o añade la línea a mano ([Instalación manual](Installation-es#manual-installation)).
- Revisa el [registro del juego](#checking-the-game-log) en busca de líneas `[ModMenu]`.
- En multijugador el menú está desactivado a propósito. F1 entonces solo muestra `EL MENÚ DE MODS ESTÁ DESACTIVADO EN MULTIJUGADOR`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows dice «Windows protegió su PC»

El instalador no tiene firma digital, así que SmartScreen lo detiene la primera vez. Haz clic en **Más información** y luego en
**Ejecutar de todas formas**. Para comprobar que el archivo es el auténtico, compara su suma de verificación SHA256 con las notas
de la versión, consulta [Instalación](Installation-es#windows-protected-your-pc). O usa el zip con `install.bat`
en su lugar.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>El instalador dice «No se ha encontrado Buckshot Roulette automáticamente.»

Haz clic en **Cambiar...** y elige `Buckshot Roulette.exe` en la carpeta del juego. En Steam: clic derecho en el juego,
luego **Administrar** → **Explorar archivos locales**. Con `install.bat`, indica la carpeta a mano, consulta
[Instalación](Installation-es#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>«No hay permiso de escritura en la carpeta del juego.»

Steam en `C:\Program Files (x86)` necesita permisos de administrador. En el instalador, haz clic en
**Ejecutar como administrador**. Con el zip, haz clic derecho en `install.bat` y elige **Ejecutar como administrador**.

## <a name="the-installer-says--is-a-link"></a>El instalador dice «... es un enlace»

La carpeta del juego, su carpeta `mods`, `override.cfg` u otro archivo que el instalador tocaría es un enlace
simbólico, una unión o un enlace físico (por ejemplo, creado por una herramienta que mueve juegos a otra unidad). Por seguridad,
el instalador e `install.bat` nunca escriben a través de enlaces, porque un enlace podría apuntar a cualquier lugar de tu PC.
Reemplaza el enlace por la carpeta o el archivo real (o indica al instalador la carpeta real del juego) e inténtalo de nuevo.

Un enlace en una carpeta *por encima* de la carpeta del juego no es problema: los instaladores escriben entonces la ruta real
de la carpeta del juego en `override.cfg`.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>El instalador dice «Está instalada la versión ..., más nueva que este instalador»

Has abierto un instalador más antiguo. Descarga el más reciente de la
[última versión](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Si de verdad
quieres la versión anterior, haz clic en **Instalar ... de todos modos**; tus ajustes se conservan.

## <a name="the-setup-is-in-the-wrong-language"></a>El instalador está en el idioma equivocado

El instalador se abre en el idioma configurado en el juego, o en el idioma de Windows si todavía no has iniciado el juego. Haz clic en el botón con el globo arriba a la derecha de la ventana para elegir otro. El instalador
no recuerda la elección y no cambia nada en el juego.

## <a name="the-shell-display-doesnt-show-up"></a>El panel de balas no aparece

El panel solo aparece durante una **partida de un jugador**. La línea de la clasificación siempre está. Los
números de las balas y la fila de balas solo aparecen cuando la ayuda de memoria o *orden de las balas* está activado; entonces se quedan
durante toda la partida (`CARGADAS 0 DE FOGUEO 0` entre dos cargas). Abre el menú con F1 y revisa las opciones.

Está arriba a la izquierda a menos que lo hayas movido: revisa **Panel de balas** en la pestaña PANTALLA de la página
[Gráficos](Graphics-es#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Una bala que he visto con el teléfono desechable o la lupa sigue gris

El mod reconoce el teléfono por el texto que muestra el juego y la lupa por la animación del jugador. Una
actualización del juego puede cambiar ambas cosas. Revisa el [registro del juego](#checking-the-game-log): la línea
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` significa que el mod encontró ambos, y
cada revelación añade una línea como `[ModMenu] burner phone showed shell 4` o
`[ModMenu] magnifier showed shell 1`. Si dice `false` o faltan las líneas de revelación,
por favor [avísanos](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) con tu
versión del juego y tu idioma.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>La línea de la clasificación dice NO, pero he desactivado las trampas

Es intencional. En cuanto una trampa o un mod estuvo activado durante una partida, esa partida queda marcada, aunque lo desactives
otra vez: sin clasificación, sin logros. Tu siguiente partida empieza limpia.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Ya no me salen la lupa ni el teléfono desechable

Es intencional mientras la trampa *orden de las balas* está activada: de todos modos conoces cada bala. Consulta
[Lupa y teléfono desechable](Cheats-and-mods-es#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Un botón [ USAR ] dice «SOLO EN TU TURNO» o «AHORA NO ES POSIBLE»

**Rellenar vidas**, **repartidor a 1 vida** e **invertir bala en la recámara** solo funcionan en una partida de un jugador, en
tu turno, cuando hay algo que hacer (por ejemplo, no con las vidas llenas, ni cuando al repartidor solo le queda 1
vida).

## <a name="cheats-inactive-no-leaderboard-protection"></a>«TRAMPAS SIN EFECTO (FALTA LA PROTECCIÓN)»

En el panel de balas aparece como `TRAMPAS DESACTIVADAS: FALTA LA PROTECCIÓN`. El mod no encontró una forma
segura de bloquear la subida de la puntuación o los logros de Steam, por ejemplo porque una actualización del juego ha cambiado
algo. Para proteger ambas cosas, las trampas y los mods se quedan sin efecto en esa partida. La ayuda de memoria sigue funcionando. Por favor [avísanos](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
con tu versión del juego.

## <a name="the-game-looks-different"></a>El juego se ve distinto

Algo está cambiado en la página [Gráficos](Graphics-es). Abre el menú con F1: la fila **Gráficos** dice entonces
`PERSONALIZADO` en lugar de `ORIGINAL`. Ábrela: una estrella (\*) junto al nombre de una pestaña muestra qué pestañas tienen ajustes
cambiados. Haz clic en **[ RESTABLECER ]** para volver al aspecto original del juego en todas las pestañas.

¿Demasiado oscuro o demasiado claro? Revisa el **brillo** en la pestaña PANTALLA; 100 % es el original.

Si usabas los **gráficos nítidos** en las versiones v0.9.9 a v1.0.5, el mod lo ha pasado a resolución 3D **Nativa**.

## <a name="the-game-runs-slowly-or-stutters"></a>El juego va lento o da tirones

Los ajustes gráficos más altos cuestan rendimiento, y el juego en sí ya es exigente en algunas habitaciones.

1. Activa los **FPS** en la página de gráficos para ver la tasa de fotogramas.
2. Si el **límite de render** está por encima de 2x, vuelve a ponerlo primero en 2x. La beta es extremadamente exigente.
3. Luego baja la **resolución 3D** (por ejemplo 720p o 1080p con FSR 1.0), luego **MSAA**.
4. En la pestaña DETALLES, vuelve a poner la **resolución de sombras** en 4096 y el **filtro de sombras** en bajo.
5. FXAA y la nitidez casi no cuestan nada y aun así hacen que los bordes se vean más limpios.
6. Comprueba que el **límite de FPS** de la pestaña PANTALLA esté desactivado o por encima de la tasa de fotogramas que quieres.
7. **[ RESTABLECER ]** te devuelve el rendimiento original del juego.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>La imagen se corta, o la tasa de fotogramas se queda en 60

Ambas cosas vienen de los ajustes **VSync** y **límite de FPS** en la pestaña PANTALLA de la página [Gráficos](Graphics-es#screen).

- **Tearing** (un corte horizontal en la imagen cuando la cámara se mueve): pon VSync en **Sí**, o en
  **Rápido** si tu controlador gráfico lo admite.
- **Tasa de fotogramas pegada a la de tu monitor** (por ejemplo 60): eso es VSync en **Sí**, como en el original.
  Ponlo en **No** o **Rápido** para más FPS. Si la tasa de fotogramas se queda en un valor más bajo, revisa el **límite de FPS**.
- **Rápido** se comporta como **Sí** cuando el controlador gráfico no lo admite.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>El juego se congeló después de cambiar un ajuste gráfico

Lo más probable es que se haya agotado la memoria gráfica, normalmente con el [límite de render beta](Graphics-es#beta-render-limit)
(4x, 8x o 16x) junto con MSAA o TAA. El juego no puede evitarlo y deja de responder.

1. Pulsa **Ctrl+Alt+Supr**, abre el **Administrador de tareas** y cierra Buckshot Roulette desde ahí.
2. Vuelve a iniciar el juego. Si la beta estaba activada, el mod vuelve solo al límite de render 2x y muestra
   `LÍMITE DE RENDER DE VUELTA A 2X: LA ÚLTIMA PARTIDA NO SE CERRÓ BIEN`. Todos los demás ajustes se conservan.
3. Antes de volver a probar la beta, **desactiva MSAA y TAA**, y prueba primero una resolución 3D más baja o 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>«LÍMITE DE RENDER DE VUELTA A 2X: LA ÚLTIMA PARTIDA NO SE CERRÓ BIEN»

El juego se ha cerrado o ha fallado mientras el límite de render beta estaba activado, así que el mod lo ha vuelto a poner en 2x por
seguridad. Todo lo demás se queda como lo has configurado. Puedes volver a activar la beta en la página [Gráficos](Graphics-es).
Si sigue pasando, consulta [la sección de arriba](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>El mod muestra el idioma equivocado

El mod usa el idioma configurado en los ajustes del propio juego. Cámbialo ahí y el mod lo sigue al instante.
Si un texto en tu idioma suena mal, consulta [Traducciones](Translations-es).

## <a name="the-mod-stopped-working-after-a-game-update"></a>El mod ha dejado de funcionar después de una actualización del juego

Quita el mod para jugar sin él (instalador → **Quitar el mod**, o `uninstall.bat`), y por favor
[abre un issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) con la nueva
versión del juego.

---

¿Sigues atascado? [Pregunta en Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
e incluye tu versión del mod, tu versión del juego y las líneas `[ModMenu]` del registro.
