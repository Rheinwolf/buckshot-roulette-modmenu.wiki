<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · **Español (España)** · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página se ha traducido del inglés con ayuda de IA. La versión principal es la [versión en inglés](Graphics); si difieren, prevalece la versión en inglés. Las correcciones son muy bienvenidas: [cómo ayudar](Translations-es#help-with-the-translations).

La fila **Gráficos** del menú de mods (F1) abre una página propia. Puede hacer que el juego se vea mucho más nítido,
hasta una imagen 8K y más, o mantener su aspecto original. Disponible desde la versión **v1.1.0** del mod,
1440p, 2160p y el ajuste de supermuestreo separado desde la **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
y el límite de render desde la **v1.3.0**, las tres pestañas con sombras, resplandor, brillo, nitidez,
anti-bandas, VSync y el límite de FPS desde la **v1.4.0**, resolución de sombras de 32 a 262144, paneles de FPS y de balas movibles y el registro de depuración desde la **v1.5.0**.
Desde la **v1.6.0**, las trampas y los mods tienen páginas propias ([Trampas y mods](Cheats-and-mods-es)); la página de
gráficos no ha cambiado.

![Página de gráficos, pestaña CALIDAD](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Las pestañas DETALLES y PANTALLA</summary>

![Página de gráficos, pestaña DETALLES](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Página de gráficos, pestaña PANTALLA](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Valores de ejemplo. Las imágenes muestran el menú en inglés; en tu juego aparece en tu idioma.*

## <a name="what-the-engine-can-do"></a>Lo que puede hacer el motor

El motor del propio juego con estos ajustes al máximo, renderizado a **15360×8640 (16K)**. Ni una
sola textura ni un solo modelo nuevo: solo lo que trae el juego instalado.

[![La mesa del repartidor, renderizada a 15360x8640 y reducida a 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![Izquierda: la imagen de 960x540 del propio juego. Derecha: la misma vista, renderizada a 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![La cara del repartidor: 192x108 píxeles en el original, 3072x1728 píxeles con el mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Más renders</summary>

![La vista del jugador sobre la mesa](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![La vista del jugador: original y mod lado a lado](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![El repartidor de cerca](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![El aseo](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![El desfibrilador y la radiocasete](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![El club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Un cliente del club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Cómo se hicieron:

- Cada imagen es **un solo fotograma de 15360×8640**, renderizado en una GeForce RTX 3050 (6 GB, perfil bajo) a aproximadamente
  1 fotograma por segundo y luego reducido a 4K o 1080p, así que cada píxel que ves es el promedio de 16 o 64
  píxeles renderizados.
- Ajustes: filtro de texturas anisotrópico 16x, resolución de sombras 16384, filtro de sombras Ultra, FXAA, anti-bandas,
  filtro retro desactivado, resplandor desactivado (el resplandor no habría cabido en 6 GB a este tamaño). MSAA y TAA estaban desactivados, como
  pide la [beta](#beta-render-limit).
- Memoria gráfica: hasta unos 4,6 GB para el render, además de lo que ya usaban Windows y otros programas:
  5,6 de los 6 GB de la tarjeta en el pico.
- La cámara está en las posiciones de cámara del propio juego. Para estas imágenes, la escena se ejecutó sin los scripts del juego,
  así que no hay nada sobre la mesa y las marcas de clic `[ ]` siempre se ven.
- El lado «original» es la imagen de 960×540 del propio juego con su filtro retro, ampliada sin suavizado.
- En el juego, el mismo tamaño es la resolución 3D **4320p** con supermuestreo **200 %** y límite de render
  **8x** en una pantalla 1080p o 1440p (4x en una pantalla 4K). Cuenta con unos 1 FPS en una tarjeta como esta.

## <a name="how-to-use-it"></a>Cómo usarla

- La página tiene tres pestañas: **CALIDAD**, **DETALLES** y **PANTALLA**. Haz clic en una pestaña para cambiar a ella. Una estrella
  (\*) junto al nombre de una pestaña significa que al menos un ajuste de esa pestaña es distinto del original.
- **Haz clic** en un ajuste para pasar al valor siguiente, **clic derecho** para volver al anterior. Los
  valores se repiten en círculo, así que solo con el botón izquierdo llegas a todos los valores.
- Cada cambio se aplica de inmediato, sin reiniciar.
- **[ RESTABLECER ]** devuelve todo, en las tres pestañas, al aspecto original del juego. **[ VOLVER ]** regresa
  a la página principal.
- La parte de abajo de la página siempre muestra la tasa de fotogramas actual y la resolución 3D.
- Los ajustes se guardan y se vuelven a aplicar en el próximo inicio.

## <a name="settings"></a>Ajustes

**Negrita** = el aspecto original del juego y el valor por defecto.

### <a name="quality"></a>CALIDAD

| Ajuste | Valores | Qué hace |
|---|---|---|
| **Resolución 3D** | **Original**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Nativa | La resolución a la que se renderiza la escena 3D. *Original* son los 960×540 del juego. *Nativa* es tu pantalla. Los valores por encima de tu pantalla también funcionan: la escena se renderiza más grande y se reduce. En cuanto no es *Original*, los textos y los menús también se dibujan nítidos a la resolución de la ventana. |
| **Supermuestreo** | **No**, 125 %, 150 %, 200 % | Multiplica la resolución 3D que has elegido, la renderiza y la reduce, para los bordes más limpios. Muy exigente. También funciona con *Original*: 200 % renderiza a 1920×1080 y mantiene el aspecto pixelado. |
| **Límite de render** | **2x**, 4x (beta), 8x (beta), 16x (beta) | Cuánto puede superar la resolución 3D a tu pantalla, por lado. 2x es el límite propio del motor. 4x, 8x y 16x son una beta que va más allá, consulta [Límite de render: ¿2x o 4x-16x?](#render-limit-2x-or-4x-16x). **Desactiva primero MSAA y TAA**, o el juego puede congelarse. Solo tiene efecto cuando la resolución 3D no es *Original*. |
| **Escalado** | **Bilineal**, FSR 1.0 | Cómo se amplía la imagen 3D cuando es más pequeña que la ventana (por ejemplo, 720p en un monitor 1440p). FSR 1.0 es más nítido. Sin efecto a resolución nativa o superior. |
| **MSAA** | **No**, 2x, 4x, 8x | Suaviza los bordes de los objetos 3D. Cuesta mucho rendimiento y memoria gráfica. |
| **FXAA** | **No**, Sí | Suaviza los bordes como efecto posterior. Casi no cuesta nada; la imagen se vuelve un poco más suave. |
| **TAA** | **No**, Sí | Suaviza los bordes y el parpadeo a lo largo de varios fotogramas. Puede emborronar en movimiento. |

### <a name="details"></a>DETALLES

| Ajuste | Valores | Qué hace |
|---|---|---|
| **Filtro de texturas** | **Original**, Bilineal, Trilineal, Anisotrópico 2x, 4x, 8x, 16x | *Original* mantiene la mezcla del juego de texturas nítidas al píxel y texturas suaves. Los demás valores aplican un solo filtro a todas las texturas 3D. El filtrado anisotrópico mantiene las texturas nítidas en ángulos planos, por ejemplo la mesa. |
| **Resolución de sombras** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | El tamaño del mapa de sombras de las luces. Los valores más altos dan bordes de sombra más nítidos, pero necesitan más memoria gráfica y cuestan fotogramas. A 2048 los bordes se vuelven visiblemente dentados; por debajo, la mayoría de las sombras se desvanecen. El mod comprueba la textura más grande que permite tu tarjeta gráfica (16384 o 32768 en las tarjetas actuales): por encima, usa ese límite y añade «(MAX)» al valor. Consulta [La resolución de sombras en detalle](#shadow-resolution-in-detail). |
| **Filtro de sombras** | Duro, Muy bajo, **Bajo**, Medio, Alto, Ultra | Qué tan suaves son los bordes de las sombras. *Duro* no suaviza nada. Alto y Ultra cuestan muchos fotogramas. |
| **Resplandor** | **No**, Bajo, Alto | Un brillo suave alrededor de las luces y superficies claras. No forma parte del aspecto original. |

### <a name="screen"></a>PANTALLA

| Ajuste | Valores | Qué hace |
|---|---|---|
| **Brillo** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Hace la escena 3D más clara o más oscura. Los menús, los textos y el panel del mod se quedan como están. Los fundidos propios del juego siguen funcionando encima. |
| **Nitidez** | **No**, 25 %, 50 %, 75 %, 100 % | Un filtro de enfoque sobre la imagen 3D, para bordes y texturas más definidos, también después de FXAA o TAA. Los menús y los textos no se enfocan. Casi no cuesta fotogramas. |
| **Filtro retro** | **Sí**, No | La reducción de colores del propio juego. Está activado por defecto, como en el original. Desactívalo para degradados de color suaves. Está justo encima de anti-bandas, que funciona mejor con él desactivado. |
| **Anti-bandas** | **No**, Sí | Suaviza los escalones de color visibles en los degradados oscuros. Mejor junto con el filtro retro desactivado, porque el filtro retro añade sus propios escalones de color a propósito. |
| **VSync** | **Sí**, No, Adaptativo, Rápido | *Sí* sincroniza con tu monitor, sin tearing. *No* permite más FPS, pero la imagen puede cortarse. *Adaptativo* solo se corta cuando la tasa de fotogramas baja de la del monitor. *Rápido* (mailbox) no tiene tearing y tiene menos retraso de entrada; no todos los controladores gráficos lo admiten. |
| **Límite de FPS** | **No**, 30, 60, 90, 120, 144, 165, 240 | Limita la tasa de fotogramas. Menos calor y ruido de ventiladores, sobre todo con VSync desactivado. |
| **Mostrar FPS** | **No**, Arriba a la derecha, Abajo a la derecha, Abajo al centro, Abajo a la izquierda, Arriba a la izquierda, Arriba al centro | Muestra la tasa de fotogramas y la resolución 3D actual en el lugar elegido, también mientras juegas, por ejemplo `60 FPS - 1920X1080`. |
| **Panel de balas** | **Arriba a la izquierda**, Arriba al centro, Arriba a la derecha, Abajo a la derecha, Abajo al centro, Abajo a la izquierda | Dónde se ubica el [panel de balas](Using-the-mod-es#the-shell-display) (números, fila de balas y línea de la clasificación) durante una partida. A la derecha o en el centro, su texto se alinea con ese lado. Si los FPS usan el mismo lugar, se ubican justo encima del panel de balas en lugar de taparlo. |

## <a name="shadow-resolution-in-detail"></a>La resolución de sombras en detalle

Cada lámpara del juego dibuja su sombra en una textura compartida, el **mapa de sombras** (Godot lo llama el
atlas de sombras). El valor que eliges es la longitud de su lado en píxeles. El juego divide ese mapa en cuatro
cuartos y los cuartos en espacios: una luz grande y cercana recibe un espacio grande, las luces pequeñas y lejanas
comparten un cuarto en hasta 8 × 8 espacios. Con el 4096 original, ese espacio pequeño mide 64 × 64 píxeles; con
16384 mide 256 × 256.

Lo que ves (probado en la mesa del juego, filtro de sombras *Duro*):

| Valor | Qué pasa |
|---|---|
| 32 - 1024 | La mayoría de las sombras se desvanecen. A 64 y 128 aparecen patrones de anillos («shadow acne») en la mesa. |
| 2048 | Las sombras vuelven, con bordes claramente dentados y en bloques. |
| **4096** | El original. |
| 8192, 16384 | Bordes de sombra más nítidos y limpios. |
| 32768 o más | Solo más nítido en una tarjeta gráfica que permita una textura tan grande (ver más abajo). Si no, se ve exactamente igual que el límite de la tarjeta. |

No se ofrecen valores por debajo de 32: un espacio tendría menos de 2 píxeles, el motor falla entonces en cada
fotograma y la imagen se pone negra.

### <a name="the-automatic-check-max"></a>La comprobación automática: «(MAX)»

Una tarjeta gráfica solo puede crear texturas hasta un tamaño determinado por lado. En cada inicio, el mod le pregunta
ese límite a la tarjeta:

| Tarjetas gráficas (en 2026) | Textura más grande |
|---|---|
| Intel (integradas y Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, hasta la RTX 5090 | 32768 |

Ninguna tarjeta gráfica para PC permite hoy más de 32768 (fuente:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Si eliges más de lo que permite tu tarjeta, el mod usa el límite de la tarjeta y añade **(MAX)** al valor,
por ejemplo `65536 PX (MAX)`. No se rompe nada. Y si algún día sale una tarjeta que permita texturas más grandes,
los valores más grandes simplemente funcionarán en ella, sin actualizar el mod.

### <a name="graphics-memory"></a>Memoria gráfica

El mapa de sombras necesita 2 bytes por píxel. El mod le da el mismo tamaño al mapa de las luces de tipo sol (direccionales);
si una escena lo usa, la memoria se duplica:

| Valor | Un mapa de sombras | Ambos mapas |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Así que 131072 ya necesitaría una tarjeta gráfica de servidor con mucha memoria, y 262144 más memoria de la que tiene hoy
cualquier tarjeta gráfica. Si una tarjeta permite un tamaño pero se queda sin memoria, las sombras pueden romperse o el
juego puede colgarse, como con el [límite de render beta](#beta-render-limit). En ese caso, vuelve a poner un valor más bajo.

## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Qué significa la resolución 3D en tu monitor

| Monitor | 2160p | 4320p | Lo más alto con límite de render 2x | Lo más alto en la beta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) con 2x, 7680×4320 con 4x | 3840×2160 (4K) | 15360×8640 (16K) con 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) con 2x, 7680×4320 con 4x | 5120×2880 (5K) | 15360×8640 (16K) con 8x |
| 3840×2160 | 3840×2160 (= Nativa) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) con 4x |

El juego funciona con Godot 4.1, que renderiza la escena 3D como máximo al **doble de la resolución de tu pantalla por
lado** (cuatro veces los píxeles). Con el límite de render 2x, eso es lo máximo que obtienes, alcanzado por ejemplo con
*Nativa* y supermuestreo 200 %. Si la resolución y el supermuestreo juntos piden más de lo que permite el límite
de render, el mod renderiza todo lo que permite y los FPS añaden **(MAX)**, por ejemplo con
2160p y supermuestreo 150 % en una pantalla 1440p. La columna *Lo más alto en la beta* es 4320p con
supermuestreo 200 % y el límite de render que necesita. Godot 4.1 no tiene SMAA; para bordes todavía más suaves, añade
MSAA, FXAA o TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Límite de render: ¿2x o 4x-16x?

El límite de render decide cuánto más grande que tu pantalla puede ser la imagen 3D, **por lado**. Solo
importa cuando la resolución 3D y el supermuestreo juntos piden más del doble de tu pantalla. La página muestra
la misma explicación debajo del ajuste.

- **2x** (por defecto) es lo que puede hacer el motor del juego por sí solo: hasta el doble del ancho y el doble del alto
  de tu pantalla, o sea cuatro veces los píxeles. Seguro y estable en cualquier PC.
- **4x, 8x y 16x** son una **beta** del mod: hasta 4, 8 o 16 veces por lado. El mod renderiza la escena
  en una imagen oculta mucho más grande y la reduce a la ventana. Los bordes y los detalles finos quedan aún más
  limpios, pero es **extremadamente exigente** y está pensado para tarjetas gráficas potentes. Desactiva primero MSAA y TAA.

Ejemplo en una **pantalla 1080p** (1920×1080):

| Límite de render | Imagen 3D más grande | Necesario para |
|---|---|---|
| **2x** | 3840×2160 (4K) | hasta 2160p, o 1080p con supermuestreo 200 % |
| 4x (beta) | 7680×4320 (8K) | 4320p, o 2160p con supermuestreo 200 % |
| 8x (beta) | 15360×8640 (16K) | 4320p con supermuestreo 200 %, lo más alto que ofrece el mod |
| 16x (beta) | aquí igual que 8x | solo en pantallas más pequeñas que 1080p, por ejemplo 1366×768 |

Así que el límite de render es un tope de seguridad: déjalo en 2x a menos que de verdad quieras ir más alto.

## <a name="beta-render-limit"></a>Límite de render beta

Los límites de render **4x**, **8x** y **16x** van más allá de los 2x del motor. La ventana deja entonces de dibujar el 3D por sí misma.
Una imagen oculta de 2, 4 u 8 veces el tamaño de la imagen de tu pantalla vuelve a renderizar la escena hasta 2x, y
un filtro la promedia de vuelta a la ventana. Los efectos de pantalla del propio juego, como el filtro retro,
siguen por encima. Los clics funcionan como siempre. Las sombras, el brillo, el resplandor, la nitidez y anti-bandas también funcionan en la
beta.

- **Es una beta y es extremadamente exigente.** Pensada para probar lo que puede hacer una tarjeta gráfica potente. Una
  GPU Intel integrada logró unos 1 FPS a 10240×5760, una GeForce RTX 3050 (6 GB) unos 1 FPS a
  15360×8640 (consulta [Lo que puede hacer el motor](#what-the-engine-can-do)).
- **La imagen más grande es 15360×8640 (16K):** 4320p con supermuestreo 200 %. El límite de render que necesita
  depende de tu pantalla: 4x en una pantalla 4K, 8x en 1080p y 1440p, 16x en pantallas más pequeñas como
  1366×768. Si el límite de render es más bajo, el mod renderiza todo lo que permite y los FPS añaden
  **(MAX)**. Godot 4.1 además limita cada imagen 3D a 16384 píxeles por lado, en cualquier tarjeta gráfica.
- **Desactiva MSAA y TAA antes de pasar de 2x.** La propia página te lo recuerda. También funcionan en la beta,
  pero multiplican la memoria gráfica. Medido en una GPU Intel integrada:

  | Por píxel de la imagen 3D | Memoria gráfica |
  |---|---|
  | Sin MSAA ni TAA | unos 26 bytes |
  | MSAA 8x | unos 102 bytes más |
  | TAA | unos 53 bytes más |

  A 15360×8640 eso son unos 3,5 GB sin MSAA y unos 17 GB con MSAA 8x. Otras tarjetas varían: una
  GeForce RTX 3050 necesitó hasta unos 4,6 GB a 15360×8640 con FXAA y resolución de sombras 16384, sin MSAA,
  TAA ni resplandor.
- **Cuando se acaba la memoria gráfica, el juego se congela.** Godot no puede evitarlo. Pulsa Ctrl+Alt+Supr,
  abre el Administrador de tareas y cierra el juego desde ahí.
- **Protección contra cierres inesperados:** si el juego no se cierra bien mientras la beta está activada, el siguiente inicio vuelve al
  límite de render 2x y muestra `LÍMITE DE RENDER DE VUELTA A 2X: LA ÚLTIMA PARTIDA NO SE CERRÓ BIEN`. Todos los demás
  ajustes se quedan como estaban.

## <a name="other-aspect-ratios"></a>Otras relaciones de aspecto

En pantallas 16:10, 21:9 u otras, el juego siempre muestra una imagen 16:9 y llena el resto de la pantalla con barras negras. Los valores de
resolución se refieren a la altura de esa imagen 16:9. En una pantalla de 1920×1200, por ejemplo, la imagen mide
1920×1080, así que todo funciona como en una pantalla 1080p.

## <a name="suggestions"></a>Sugerencias

| Quieres | Prueba |
|---|---|
| El aspecto original | **[ RESTABLECER ]** |
| El aspecto pixelado original, pero con bordes limpios | Original, supermuestreo 200 % |
| Más nítido, pero cerca del original | Nativa, filtro retro activado, filtro de texturas original |
| Muy nítido en una tarjeta gráfica potente | Nativa, supermuestreo 200 %, MSAA 4x, anisotrópico 16x, nitidez 25 % |
| Tan nítido como puede el juego (beta, solo tarjetas de gama alta) | 4320p, supermuestreo 200 %, límite de render 8x (4x en una pantalla 4K), MSAA desactivado, TAA desactivado, FXAA activado |
| Más nítido en gráficos débiles o integrados | 720p o 1080p, FSR 1.0, FXAA activado, nitidez 50 % |
| Sombras más definidas | Resolución de sombras 8192, filtro de sombras medio o alto |
| Sombras retro en bloques | Resolución de sombras 2048, filtro de sombras duro |
| Un poco más de FPS en un PC débil | Resolución de sombras 2048 (por debajo, la mayoría de las sombras desaparecen) |
| Los paneles fuera del camino | Panel de balas y FPS abajo, por ejemplo abajo a la izquierda y abajo a la derecha |
| Colores suaves sin el aspecto retro | Filtro retro desactivado, anti-bandas activado |
| Ver mejor en las habitaciones oscuras | Brillo 130 % o 150 % |
| Un PC más silencioso y fresco | Límite de FPS 60 (o la tasa de tu monitor) |

## <a name="performance"></a>Rendimiento

Los ajustes más altos cuestan rendimiento, y el juego en sí ya es exigente en algunas habitaciones. En gráficos débiles o
integrados, *Nativa* o más puede reducir la tasa de fotogramas a la mitad. Activa los **FPS** para ver
lo que cuesta un ajuste en tu PC. Si el juego da tirones, vuelve primero el límite de render a 2x, luego desactiva el
supermuestreo, luego baja la resolución 3D, luego MSAA, luego la resolución y el filtro de sombras.
El brillo, la nitidez, anti-bandas, VSync y el límite de FPS casi no cuestan nada.

## <a name="good-to-know"></a>Bueno saber

- Los ajustes gráficos solo cambian cómo se dibuja el juego en tu propia pantalla. **Nunca afectan a la
  clasificación ni a los logros de Steam**.
- También siguen activos en **multijugador**, donde el menú en sí está desactivado. Para cambiarlos, vuelve al modo de
  un jugador.
- El mod usa los propios ajustes de render de Godot (escala de render, antialiasing, filtros de texturas, tamaño y filtro del
  mapa de sombras, exposición y resplandor de la escena, anti-bandas, VSync, tope de fotogramas) y muestra u oculta el
  filtro de reducción de colores del propio juego. La nitidez es un pequeño shader de pantalla del mod que solo está sobre la imagen
  3D. Para el límite de render beta añade una imagen oculta propia. No cambia el
  archivo de ajustes del juego ni ningún archivo del juego.
- **No se ofrecen:** la oclusión ambiental (SSAO, SSIL), los reflejos en espacio de pantalla y un resplandor sin bloom se
  probaron en las escenas del juego y no cambian nada visible ahí. El campo de visión no se puede cambiar,
  porque el juego lo fija por sí mismo en cada fotograma.
- Los ajustes de versiones anteriores se conservan; los ajustes nuevos empiezan en el original. Unos FPS que estaban «activados» antes de la v1.5.0 se quedan arriba a la derecha.
- Ajustes de la v1.1.0: los antiguos valores de resolución **150 %** y **200 %** pasan a ser **Nativa** con
  supermuestreo 150 % o 200 %.
- Ajustes de la v0.9.9 a la v1.0.5: si tenías activados los **gráficos nítidos**, el mod lo pasa a
  resolución 3D **Nativa**.
