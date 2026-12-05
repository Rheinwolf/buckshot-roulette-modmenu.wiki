<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · [Français](Graphics-fr) · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · **Português** · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página foi traduzida do inglês com a ajuda de IA. A versão principal é a [versão em inglês](Graphics); se houver diferenças, vale a versão em inglês. As correções são muito bem-vindas: [como ajudar](Translations-pt#help-with-the-translations).

A linha **Gráficos** do menu de mods (F1) abre uma página própria. Pode deixar o jogo muito mais nítido,
até uma imagem 8K e mais, ou manter o seu aspeto original. Disponível desde a versão **v1.1.0** do mod,
1440p, 2160p e a definição separada de superamostragem desde a **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
e o limite de render desde a **v1.3.0**, os três separadores com sombras, bloom, brilho, nitidez,
anti-bandas, VSync e o limite de FPS desde a **v1.4.0**, a resolução das sombras de 32 a 262144, os painéis de FPS e de munição móveis e o log de depuração desde a **v1.5.0**.
Desde a **v1.6.0**, as trapaças e os mods têm páginas próprias ([Trapaças e mods](Cheats-and-mods-pt)); a página dos
gráficos não mudou.

![Página dos gráficos, separador QUALIDADE](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Os separadores DETALHES e ECRÃ</summary>

![Página dos gráficos, separador DETALHES](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Página dos gráficos, separador ECRÃ](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Valores de exemplo. As imagens mostram o menu em inglês; no teu jogo aparece no teu idioma.*

## <a name="what-the-engine-can-do"></a>O que o motor consegue fazer

O motor do próprio jogo com estas definições no máximo, renderizado a **15360×8640 (16K)**. Nem uma
única textura ou modelo novo: só o que o jogo instalado já traz.

[![A mesa do dealer, renderizada a 15360x8640 e reduzida para 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![À esquerda: a imagem 960x540 do próprio jogo. À direita: a mesma vista, renderizada a 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![A cara do dealer: 192x108 píxeis no original, 3072x1728 píxeis com o mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Mais renders</summary>

![A vista do jogador sobre a mesa](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![A vista do jogador: original e mod lado a lado](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![O dealer de perto](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![A casa de banho](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![O desfibrilhador e o rádio portátil](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![O clube](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Um cliente do clube](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Como foram feitos:

- Cada imagem é **um único fotograma de 15360×8640**, renderizado numa GeForce RTX 3050 (6 GB, low profile) a cerca de
  1 fotograma por segundo e depois reduzido para 4K ou 1080p, por isso cada píxel que vês é a média de 16 ou 64
  píxeis renderizados.
- Definições: filtro de textura anisotrópico 16x, resolução das sombras 16384, filtro das sombras Ultra, FXAA, anti-bandas,
  filtro retrô desligado, bloom desligado (o bloom não teria cabido em 6 GB neste tamanho). O MSAA e o TAA estavam desligados, como
  pede a [beta](#beta-render-limit).
- Memória gráfica: até cerca de 4,6 GB para o render, além do que o Windows e outros programas já usavam:
  5,6 dos 6 GB da placa no pico.
- A câmara está nas posições de câmara do próprio jogo. Para estas imagens, a cena correu sem os scripts do jogo,
  por isso não há nada em cima da mesa e as marcas de clique `[ ]` estão sempre visíveis.
- O lado «original» é a imagem 960×540 do próprio jogo com o seu filtro retrô, ampliada sem suavização.
- No jogo, o mesmo tamanho corresponde à resolução 3D **4320p** com superamostragem **200 %** e limite de render
  **8x** num ecrã 1080p ou 1440p (4x num ecrã 4K). Conta com cerca de 1 FPS numa placa como esta.

## <a name="how-to-use-it"></a>Como usar

- A página tem três separadores: **QUALIDADE**, **DETALHES** e **ECRÃ**. Clica num separador para mudar para ele. Uma estrela
  (\*) ao lado do nome de um separador significa que pelo menos uma definição desse separador é diferente do original.
- **Clica** numa definição para passar ao valor seguinte, **clique direito** para voltar ao anterior. Os
  valores repetem-se em círculo, por isso só com o botão esquerdo chegas a todos os valores.
- Cada mudança vê-se logo, sem reiniciar.
- **[ REDEFINIR ]** repõe tudo, nos três separadores, no aspeto original do jogo. **[ VOLTAR ]** regressa
  à página principal.
- A parte de baixo da página mostra sempre a taxa de fotogramas atual e a resolução 3D.
- As definições são guardadas e aplicadas de novo no próximo arranque.

## <a name="settings"></a>Definições

**Negrito** = o aspeto original do jogo e o valor predefinido.

### <a name="quality"></a>QUALIDADE

| Definição | Valores | O que faz |
|---|---|---|
| **Resolução 3D** | **Original**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Nativa | A resolução a que a cena 3D é renderizada. *Original* são os 960×540 do jogo. *Nativa* é o teu ecrã. Valores acima do teu ecrã também funcionam: a cena é renderizada maior e reduzida. Assim que não é *Original*, os textos e os menus também são desenhados nítidos à resolução da janela. |
| **Superamostragem** | **Desligado**, 125 %, 150 %, 200 % | Multiplica a resolução 3D escolhida, renderiza isso e reduz, para as arestas mais limpas. Muito exigente. Também funciona com *Original*: 200 % renderiza a 1920×1080 e mantém o aspeto pixelizado. |
| **Limite de render** | **2x**, 4x (beta), 8x (beta), 16x (beta) | Quanto a resolução 3D pode ultrapassar o teu ecrã, por lado. 2x é o limite do próprio motor. 4x, 8x e 16x são uma beta que vai além disso, vê [Limite de render: 2x ou 4x-16x?](#render-limit-2x-or-4x-16x). **Desliga primeiro o MSAA e o TAA**, ou o jogo pode congelar. Só tem efeito quando a resolução 3D não é *Original*. |
| **Upscaling** | **Bilinear**, FSR 1.0 | Como a imagem 3D é ampliada quando é mais pequena do que a janela (por exemplo 720p num monitor 1440p). O FSR 1.0 é mais nítido. Sem efeito à resolução nativa ou acima. |
| **MSAA** | **Desligado**, 2x, 4x, 8x | Suaviza as arestas dos objetos 3D. Custa muito desempenho e memória gráfica. |
| **FXAA** | **Desligado**, Ligado | Suaviza as arestas como efeito de pós-processamento. Quase não custa nada, a imagem fica um pouco mais suave. |
| **TAA** | **Desligado**, Ligado | Suaviza as arestas e a cintilação ao longo de vários fotogramas. Pode borrar em movimento. |

### <a name="details"></a>DETALHES

| Definição | Valores | O que faz |
|---|---|---|
| **Filtro de textura** | **Original**, Bilinear, Trilinear, Anisotrópico 2x, 4x, 8x, 16x | *Original* mantém a mistura do jogo de texturas nítidas ao píxel e texturas suaves. Os outros valores aplicam um só filtro a todas as texturas 3D. A filtragem anisotrópica mantém as texturas nítidas em ângulos rasos, por exemplo a mesa. |
| **Resolução das sombras** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | O tamanho do mapa de sombras das luzes. Valores mais altos dão arestas de sombra mais nítidas, mas precisam de mais memória gráfica e custam fotogramas. A 2048 as arestas ficam visivelmente serrilhadas; abaixo disso, a maioria das sombras desaparece. O mod verifica a maior textura que a tua placa gráfica permite (16384 ou 32768 nas placas atuais): acima disso, usa esse limite e acrescenta «(MAX)» ao valor. Vê [A resolução das sombras em pormenor](#shadow-resolution-in-detail). |
| **Filtro das sombras** | Duro, Muito baixo, **Baixo**, Médio, Alto, Ultra | Quão suaves são as arestas das sombras. *Duro* não suaviza nada. Alto e Ultra custam muitos fotogramas. |
| **Bloom** | **Desligado**, Baixo, Alto | Um brilho suave à volta de luzes e superfícies claras. Não faz parte do aspeto original. |

### <a name="screen"></a>ECRÃ

| Definição | Valores | O que faz |
|---|---|---|
| **Brilho** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Torna a cena 3D mais clara ou mais escura. Os menus, os textos e o painel do mod ficam como estão. As transições do próprio jogo continuam a funcionar por cima. |
| **Nitidez** | **Desligado**, 25 %, 50 %, 75 %, 100 % | Um filtro de nitidez sobre a imagem 3D, para arestas e texturas mais definidas, também depois do FXAA ou do TAA. Os menus e os textos não ficam mais nítidos. Quase não custa fotogramas. |
| **Filtro retrô** | **Ligado**, Desligado | A redução de cores do próprio jogo. Está ligado por predefinição, como no original. Desliga-o para gradientes de cor suaves. Fica logo acima do anti-bandas, que funciona melhor com ele desligado. |
| **Anti-bandas** | **Desligado**, Ligado | Suaviza os degraus de cor visíveis nos gradientes escuros. Melhor com o filtro retrô desligado, porque o filtro retrô acrescenta de propósito os seus próprios degraus de cor. |
| **VSync** | **Ligado**, Desligado, Adaptativo, Rápido | *Ligado* sincroniza com o teu monitor, sem tearing. *Desligado* permite mais FPS, mas a imagem pode rasgar. *Adaptativo* só rasga quando a taxa de fotogramas desce abaixo da do monitor. *Rápido* (mailbox) não tem tearing e tem menos atraso de entrada; nem todos os controladores gráficos o suportam. |
| **Limite de FPS** | **Desligado**, 30, 60, 90, 120, 144, 165, 240 | Limita a taxa de fotogramas. Menos calor e menos ruído das ventoinhas, sobretudo com o VSync desligado. |
| **Mostrar FPS** | **Desligado**, Em cima à direita, Em baixo à direita, Em baixo ao centro, Em baixo à esquerda, Em cima à esquerda, Em cima ao centro | Mostra a taxa de fotogramas e a resolução 3D atual no sítio escolhido, também enquanto jogas, por exemplo `60 FPS - 1920X1080`. |
| **Painel de munição** | **Em cima à esquerda**, Em cima ao centro, Em cima à direita, Em baixo à direita, Em baixo ao centro, Em baixo à esquerda | Onde fica o [painel de munição](Using-the-mod-pt#the-shell-display) (números, fila de munições e linha da classificação) durante uma partida. À direita ou ao centro, o seu texto alinha-se por esse lado. Se os FPS usarem o mesmo sítio, ficam logo acima do painel de munição em vez de o taparem. |

## <a name="shadow-resolution-in-detail"></a>A resolução das sombras em pormenor

Cada candeeiro do jogo desenha a sua sombra numa textura partilhada, o **mapa de sombras** (o Godot chama-lhe
shadow atlas). O valor que escolhes é o comprimento do seu lado em píxeis. O jogo divide esse mapa em quatro
quartos e os quartos em espaços: uma luz grande e próxima recebe um espaço grande, as luzes pequenas e distantes
partilham um quarto em até 8 × 8 espaços. Com o 4096 original, um espaço pequeno destes tem 64 × 64 píxeis; com
16384 tem 256 × 256.

O que vês (testado na mesa do jogo, filtro das sombras *Duro*):

| Valor | O que acontece |
|---|---|
| 32 - 1024 | A maioria das sombras desaparece. A 64 e 128 aparecem padrões em anel («shadow acne») na mesa. |
| 2048 | As sombras voltam, com arestas claramente serrilhadas e em blocos. |
| **4096** | O original. |
| 8192, 16384 | Arestas de sombra mais nítidas e limpas. |
| 32768 e acima | Só mais nítido numa placa gráfica que permita uma textura tão grande (vê abaixo). Caso contrário, fica exatamente igual ao limite da placa. |

Valores abaixo de 32 não são oferecidos: um espaço teria menos de 2 píxeis, o motor falha então em cada
fotograma e a imagem fica preta.

### <a name="the-automatic-check-max"></a>A verificação automática: «(MAX)»

Uma placa gráfica só consegue criar texturas até um certo tamanho por lado. Em cada arranque, o mod pergunta
esse limite à placa:

| Placas gráficas (em 2026) | Maior textura |
|---|---|
| Intel (integradas e Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, até à RTX 5090 | 32768 |

Nenhuma placa gráfica para PC permite hoje mais de 32768 (fonte:
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Se escolheres mais do que a tua placa permite, o mod usa o limite da placa e acrescenta **(MAX)** ao valor,
por exemplo `65536 PX (MAX)`. Nada se estraga. E se um dia sair uma placa que permita texturas maiores,
os valores maiores funcionam simplesmente nela, sem atualizar o mod.

### <a name="graphics-memory"></a>Memória gráfica

O mapa de sombras precisa de 2 bytes por píxel. O mod dá o mesmo tamanho ao mapa das luzes do tipo sol (direcionais);
se uma cena o usar, a memória duplica:

| Valor | Um mapa de sombras | Os dois mapas |
|---|---|---|
| 4096 | 32 MB | 64 MB |
| 8192 | 128 MB | 256 MB |
| 16384 | 512 MB | 1 GB |
| 32768 | 2 GB | 4 GB |
| 65536 | 8 GB | 16 GB |
| 131072 | 32 GB | 64 GB |
| 262144 | 128 GB | 256 GB |

Portanto 131072 já precisaria de uma placa gráfica de servidor com muita memória, e 262144 de mais memória do que qualquer
placa gráfica tem hoje. Se uma placa permitir um tamanho mas ficar sem memória, as sombras podem estragar-se ou o
jogo pode bloquear, como com o [limite de render beta](#beta-render-limit). Nesse caso, volta a pôr um valor mais baixo.

## <a name="what-the-3d-resolution-means-on-your-monitor"></a>O que a resolução 3D significa no teu monitor

| Monitor | 2160p | 4320p | O máximo com limite de render 2x | O máximo na beta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) com 2x, 7680×4320 com 4x | 3840×2160 (4K) | 15360×8640 (16K) com 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) com 2x, 7680×4320 com 4x | 5120×2880 (5K) | 15360×8640 (16K) com 8x |
| 3840×2160 | 3840×2160 (= Nativa) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) com 4x |

O jogo corre em Godot 4.1, que renderiza a cena 3D no máximo ao **dobro da resolução do teu ecrã por
lado** (quatro vezes os píxeis). Com o limite de render 2x, é o máximo que consegues, atingido por exemplo com
*Nativa* e superamostragem 200 %. Se a resolução e a superamostragem juntas pedirem mais do que o limite de render
permite, o mod renderiza o que é permitido e os FPS acrescentam **(MAX)**, por exemplo com
2160p e superamostragem 150 % num ecrã 1440p. A coluna *O máximo na beta* é 4320p com
superamostragem 200 % e o limite de render necessário. O Godot 4.1 não tem SMAA; para arestas ainda mais suaves, acrescenta
MSAA, FXAA ou TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Limite de render: 2x ou 4x-16x?

O limite de render decide quanto maior do que o teu ecrã pode ficar a imagem 3D, **por lado**. Só
importa quando a resolução 3D e a superamostragem juntas pedem mais do dobro do teu ecrã. A página mostra
a mesma explicação por baixo da definição.

- **2x** (predefinido) é o que o motor do jogo consegue fazer sozinho: até ao dobro da largura e ao dobro da altura
  do teu ecrã, ou seja, quatro vezes os píxeis. Seguro e estável em qualquer PC.
- **4x, 8x e 16x** são uma **beta** do mod: até 4, 8 ou 16 vezes por lado. O mod renderiza a cena
  numa imagem escondida muito maior e reduz-na para a janela. As arestas e os pormenores finos ficam ainda mais
  limpos, mas é **extremamente exigente** e pensado para placas gráficas potentes. Desliga primeiro o MSAA e o TAA.

Exemplo num **ecrã 1080p** (1920×1080):

| Limite de render | Maior imagem 3D | Necessário para |
|---|---|---|
| **2x** | 3840×2160 (4K) | até 2160p, ou 1080p com superamostragem 200 % |
| 4x (beta) | 7680×4320 (8K) | 4320p, ou 2160p com superamostragem 200 % |
| 8x (beta) | 15360×8640 (16K) | 4320p com superamostragem 200 %, o máximo que o mod oferece |
| 16x (beta) | aqui igual a 8x | só em ecrãs mais pequenos do que 1080p, por exemplo 1366×768 |

Portanto o limite de render é um teto de segurança: deixa-o em 2x a não ser que queiras mesmo ir mais alto.

## <a name="beta-render-limit"></a>Limite de render beta

Os limites de render **4x**, **8x** e **16x** vão além dos 2x do motor. A janela deixa então de desenhar o 3D ela própria.
Uma imagem escondida 2, 4 ou 8 vezes maior do que a imagem do teu ecrã volta a renderizar a cena até 2x, e
um filtro faz a média para a trazer de volta à janela. Os efeitos de ecrã do próprio jogo, como o filtro retrô,
continuam por cima. Os cliques funcionam como sempre. As sombras, o brilho, o bloom, a nitidez e o anti-bandas também funcionam na
beta.

- **É uma beta e é extremamente exigente.** Pensada para testar o que uma placa gráfica potente consegue fazer. Uma
  GPU Intel integrada chegou a cerca de 1 FPS a 10240×5760, uma GeForce RTX 3050 (6 GB) a cerca de 1 FPS a
  15360×8640 (vê [O que o motor consegue fazer](#what-the-engine-can-do)).
- **A maior imagem é 15360×8640 (16K):** 4320p com superamostragem 200 %. O limite de render necessário
  depende do teu ecrã: 4x num ecrã 4K, 8x em 1080p e 1440p, 16x em ecrãs mais pequenos como
  1366×768. Se o limite de render for mais baixo, o mod renderiza o que é permitido e os FPS acrescentam
  **(MAX)**. O Godot 4.1 também limita cada imagem 3D a 16384 píxeis por lado, em qualquer placa gráfica.
- **Desliga o MSAA e o TAA antes de passares de 2x.** A própria página lembra-te disso. Também funcionam na beta,
  mas multiplicam a memória gráfica. Medido numa GPU Intel integrada:

  | Por píxel da imagem 3D | Memória gráfica |
  |---|---|
  | Sem MSAA nem TAA | cerca de 26 bytes |
  | MSAA 8x | cerca de 102 bytes a mais |
  | TAA | cerca de 53 bytes a mais |

  A 15360×8640 isso dá cerca de 3,5 GB sem MSAA e cerca de 17 GB com MSAA 8x. Outras placas variam: uma
  GeForce RTX 3050 precisou de até cerca de 4,6 GB a 15360×8640 com FXAA e resolução das sombras 16384, sem MSAA,
  TAA nem bloom.
- **Quando a memória gráfica acaba, o jogo congela.** O Godot não consegue evitar isso. Carrega em Ctrl+Alt+Del,
  abre o Gestor de Tarefas e termina o jogo aí.
- **Proteção contra falhas:** se o jogo não terminar corretamente com a beta ligada, o arranque seguinte volta ao
  limite de render 2x e mostra `LIMITE DE RENDER DE VOLTA A 2X: O ÚLTIMO JOGO NÃO TERMINOU CORRETAMENTE`. Todas as outras
  definições ficam como estavam.

## <a name="other-aspect-ratios"></a>Outras proporções de ecrã

Em ecrãs 16:10, 21:9 ou outros, o jogo mostra sempre uma imagem 16:9 e preenche o resto do ecrã com barras pretas. Os valores de
resolução referem-se à altura dessa imagem 16:9. Num ecrã 1920×1200, por exemplo, a imagem tem
1920×1080, por isso tudo funciona como num ecrã 1080p.

## <a name="suggestions"></a>Sugestões

| Queres | Experimenta |
|---|---|
| O aspeto original | **[ REDEFINIR ]** |
| O aspeto pixelizado original, mas com arestas limpas | Original, superamostragem 200 % |
| Mais nítido, mas perto do original | Nativa, filtro retrô ligado, filtro de textura original |
| Muito nítido numa placa gráfica potente | Nativa, superamostragem 200 %, MSAA 4x, anisotrópico 16x, nitidez 25 % |
| Tão nítido quanto o jogo permite (beta, só placas topo de gama) | 4320p, superamostragem 200 %, limite de render 8x (4x num ecrã 4K), MSAA desligado, TAA desligado, FXAA ligado |
| Mais nítido em gráficos fracos ou integrados | 720p ou 1080p, FSR 1.0, FXAA ligado, nitidez 50 % |
| Sombras mais definidas | Resolução das sombras 8192, filtro das sombras médio ou alto |
| Sombras retrô em blocos | Resolução das sombras 2048, filtro das sombras duro |
| Um pouco mais de FPS num PC fraco | Resolução das sombras 2048 (abaixo disso, a maioria das sombras desaparece) |
| Os painéis fora do caminho | Painel de munição e FPS em baixo, por exemplo em baixo à esquerda e em baixo à direita |
| Cores suaves sem o aspeto retrô | Filtro retrô desligado, anti-bandas ligado |
| Ver melhor nas salas escuras | Brilho 130 % ou 150 % |
| Um PC mais silencioso e fresco | Limite de FPS 60 (ou a taxa do teu monitor) |

## <a name="performance"></a>Desempenho

Definições mais altas custam desempenho, e o próprio jogo já é exigente em algumas salas. Em gráficos fracos ou
integrados, *Nativa* ou mais pode reduzir a taxa de fotogramas para metade. Liga o **Mostrar FPS** para veres
quanto custa uma definição no teu PC. Se o jogo tiver quebras, volta primeiro a pôr o limite de render em 2x, depois desliga a
superamostragem, depois baixa a resolução 3D, depois o MSAA, depois a resolução e o filtro das sombras.
O brilho, a nitidez, o anti-bandas, o VSync e o limite de FPS quase não custam nada.

## <a name="good-to-know"></a>É bom saber

- As definições gráficas só mudam a forma como o jogo é desenhado no teu próprio ecrã. **Nunca afetam a
  classificação nem as conquistas do Steam**.
- Também continuam ativas no **multijogador**, onde o próprio menu está desligado. Para as mudar, volta ao modo
  a solo.
- O mod usa as próprias definições de render do Godot (escala de render, anti-aliasing, filtros de textura, tamanho e filtro do
  mapa de sombras, exposição e brilho da cena, anti-bandas, VSync, limite de fotogramas) e mostra ou esconde o
  filtro de redução de cores do próprio jogo. A nitidez é um pequeno shader de ecrã do mod que fica só por cima da imagem
  3D. Para o limite de render beta, acrescenta uma imagem escondida própria. Não altera o
  ficheiro de definições do jogo nem nenhum ficheiro do jogo.
- **Não oferecidos:** oclusão ambiente (SSAO, SSIL), reflexos em espaço de ecrã e um brilho sem bloom foram
  testados nas cenas do jogo e não mudam nada visível lá. O campo de visão não pode ser mudado,
  porque o jogo define-o sozinho em cada fotograma.
- As definições de versões antigas mantêm-se; as novas definições começam no original. Uns FPS que estavam «ligados» antes da v1.5.0 ficam em cima à direita.
- Definições da v1.1.0: os antigos valores de resolução **150 %** e **200 %** passam a **Nativa** com
  superamostragem 150 % ou 200 %.
- Definições da v0.9.9 à v1.0.5: se tinhas os **gráficos nítidos** ligados, o mod passa isso para a
  resolução 3D **Nativa**.
