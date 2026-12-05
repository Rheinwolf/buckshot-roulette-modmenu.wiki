<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · **Português** · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página foi traduzida do inglês com a ajuda de IA. A versão principal é a [versão em inglês](FAQ); se houver diferenças, vale a versão em inglês. As correções são muito bem-vindas: [como ajudar](Translations-pt#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>É um mod oficial?

Não. É um mod de fã feito por um modder amador. Não está associado a Mike Klubnika nem à
CRITICAL REFLEX, nem é aprovado por eles.

### <a name="does-it-change-game-files"></a>Altera ficheiros do jogo?

Não. O instalador (ou o `install.bat`) só acrescenta `override.cfg` e `mods\buckshot_modmenu.gd` à pasta
do jogo. O jogo lê o `override.cfg` ao arrancar e carrega também o mod. Vê
[Instalação](Installation-pt#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>O exe do instalador é seguro? O Windows mostra um aviso.

O aviso («O Windows protegeu o computador») aparece porque o exe não tem assinatura digital: um certificado de assinatura
custa dinheiro todos os anos, e um mod amador gratuito não o tem. Clica em **Mais informações** e depois em
**Executar mesmo assim**. O instalador só escreve os dois ficheiros acima, não transfere nada e não muda mais nada.
O seu código-fonte é [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
e as notas de cada versão indicam a soma de verificação SHA256 de cada transferência, para poderes verificar a tua com
`Get-FileHash`. Se preferires não executar um exe, usa o zip: o `install.bat` executa o `install.ps1`, um simples
script de PowerShell que podes ler antes de o executar.

### <a name="is-the-memory-aid-cheating"></a>A ajuda de memória é batota?

Só mostra o que poderias acompanhar tu mesmo: os números que o jogo anuncia quando carrega a
espingarda, menos as munições que foram disparadas ou ejetadas à tua frente, e as munições que o telemóvel descartável ou
a lupa te mostraram. Por isso a classificação continua aberta com ela. Se isso é justo ou não, no fim cabe ao criador e à comunidade decidir. Se
quiseres ter a certeza, desliga-a.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Uma partida com trapaças ou mods pode entrar na classificação ou desbloquear conquistas?

Não. Assim que uma trapaça ou um mod esteve ligado durante uma partida, o mod bloqueia o envio da pontuação dessa partida e
impede que as conquistas do Steam do jogo sejam desbloqueadas até a partida acabar. Se não conseguir bloquear as duas coisas em segurança,
as trapaças e os mods ficam sem efeito nessa partida. Vê
[Classificação e conquistas](Using-the-mod-pt#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Qual é a diferença entre trapaças e mods?

As **trapaças** ajudam-te: a ordem das munições, as vidas, os itens, a espingarda. Os **mods** mudam as regras para os dois lados:
vidas, munições e itens por carga, o conjunto de itens, um item próprio que manda a munição na câmara para o
fim, e *o dealer sabe tudo*, que até torna o jogo muito mais difícil. Ambos custam à partida o seu lugar na
classificação e as conquistas. Vê [Trapaças e mods](Cheats-and-mods-pt).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>O que aconteceu ao modo trapaça e ao modo duelo?

Desde a v1.6.0, o *modo trapaça* é a trapaça **ordem das munições** (página das trapaças, separador CONHECIMENTO) e o *modo duelo* é o
mod **o dealer sabe tudo** (página dos mods, separador REGRAS). As tuas definições antigas são mantidas.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Porque é que já não me saem a lupa nem o telemóvel descartável?

Com a trapaça *ordem das munições* já conheces todas as munições, por isso estes dois itens seriam inúteis: deixas de
os tirar, e os teus outros itens saem mais vezes no lugar deles. O dealer continua a recebê-los. O mesmo acontece
ao contrário para o dealer com *o dealer sabe tudo*. Para os manteres mesmo assim, põe-nos em **Ligado** no
conjunto de itens. Vê [Lupa e telemóvel descartável](Cheats-and-mods-pt#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Funciona no multijogador?

Não. No multijogador, o menu e todas as funções de jogo estão desligados, e o F1 mostra
`O MENU DE MODS ESTÁ DESLIGADO NO MULTIJOGADOR`. O mod não vai ter trapaças para multijogador nem online. Só as definições gráficas
que escolheste a solo continuam ativas, porque só mudam a forma como o jogo é desenhado no teu
próprio ecrã.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Pode deixar o jogo mais nítido, em 4K ou 8K?

Sim. A página [Gráficos](Graphics-pt) do menu define a resolução 3D (de 720p a 4320p (8K), ou a tua
resolução nativa) e superamostragem por cima. O próprio motor vai até ao dobro da resolução do teu ecrã por
lado: 4K num ecrã 1080p, 5K num ecrã 1440p, 8K num ecrã 4K. Também tem MSAA, FXAA, TAA, filtros de textura
até anisotrópico 16x, sombras mais nítidas, nitidez e um interruptor para o filtro retrô do jogo.
Tudo começa no aspeto original do jogo. Imagens do que consegue fazer, renderizadas em 16K:
[O que o motor consegue fazer](Graphics-pt#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>O que significam limite de render 2x e 4x-16x?

O limite de render é quanto maior do que o teu ecrã pode ficar a imagem 3D, por lado. **2x** é o que o
motor consegue fazer sozinho e é seguro em qualquer PC. **4x, 8x e 16x** são uma beta do mod que vai mais
longe: muito mais nítido, mas extremamente exigente. Só importa quando a resolução 3D e a superamostragem
pedem mais do dobro do teu ecrã. Vê [Limite de render: 2x ou 4x-16x?](Graphics-pt#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Dá para ir ainda mais alto, tipo 16K?

Sim, como beta: o limite de render 4x, 8x ou 16x na página [Gráficos](Graphics-pt#beta-render-limit) vai além
dos 2x do motor, até 15360×8640 (16K). Isso é pensado para testar placas gráficas topo de gama e é extremamente
exigente. Desliga primeiro o MSAA e o TAA: também funcionam aí, mas precisam de muita memória gráfica, e se ela
acabar, o jogo congela. Se o jogo não terminar corretamente com a beta ligada, o arranque seguinte volta sozinho
a 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Porque é que posso escolher tamanhos de sombra até 262144 se a minha placa gráfica não consegue?

O mod verifica em cada arranque que tamanho uma textura pode ter na tua placa (16384 ou 32768 nas placas atuais). Se
escolheres mais, usa esse limite e mostra «(MAX)» ao lado do valor, por isso nada se estraga. Os valores maiores
estão lá para placas gráficas que um dia permitam mais: nessa altura funcionam sem atualizar o mod. Vê
[A resolução das sombras em pormenor](Graphics-pt#shadow-resolution-in-detail), também para saberes quanta memória gráfica
cada tamanho precisa.
### <a name="can-i-make-the-game-brighter"></a>Posso deixar o jogo mais claro?

Sim. O **brilho** no separador ECRÃ da página [Gráficos](Graphics-pt#screen) torna a cena 3D mais clara
(até 200 %) ou mais escura (até 50 %). Os menus e os textos ficam como estão.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Posso limitar a taxa de fotogramas ou desligar o VSync?

Sim, no separador ECRÃ da página [Gráficos](Graphics-pt#screen): **VSync** (ligado, desligado, adaptativo, rápido) e
um **limite de FPS** de 30 a 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Posso mover o painel de munição ou os FPS?

Sim. No separador ECRÃ da página [Gráficos](Graphics-pt#screen), o **painel de munição** e o **Mostrar FPS** vão cada um
para qualquer canto ou para o centro em cima ou em baixo, independentemente um do outro. Se os dois usarem o mesmo sítio,
os FPS ficam logo acima do painel de munição. O **painel grande** no menu principal continua a duplicar o painel de munição.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Porque é que não há definição de oclusão ambiente nem de campo de visão?

A oclusão ambiente (SSAO, SSIL) e os reflexos em espaço de ecrã foram testados nas cenas do jogo e não mudam
nada visível lá. O campo de visão é definido pelo próprio jogo em cada fotograma, por isso uma definição do mod seria
logo substituída.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Funciona num ecrã 16:10 ou ultrawide?

Sim. O jogo mostra sempre uma imagem 16:9 com barras pretas noutras proporções, e os valores de resolução
do mod referem-se à altura dessa imagem. Vê [Gráficos](Graphics-pt#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Porque é que as cores parecem em degraus (color banding)?

É o filtro retrô do próprio jogo, uma redução de cores que faz parte do seu aspeto. Podes desligá-lo na
página [Gráficos](Graphics-pt#screen) (separador ECRÃ, filtro retrô: desligado). Para gradientes escuros ainda mais suaves, liga
também o **anti-bandas** logo abaixo.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>As definições gráficas afetam a classificação?

Não, nem as conquistas. Só mudam a forma como o jogo é desenhado no teu ecrã.

### <a name="which-game-versions-are-supported"></a>Que versões do jogo são suportadas?

Foi testado com **Buckshot Roulette V2.2.0 (Steam) no Windows**. Uma atualização do jogo pode estragá-lo. Se isso
acontecer, remove o mod (instalador → **Remover o mod**, ou `uninstall.bat`) ou espera por uma atualização do mod, e por favor
[comunica-o](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>O jogo foi abaixo ou congelou. Como descubro porquê?

Liga o **log de depuração** no menu de mods e continua a jogar. O mod escreve tudo o que faz, os FPS, as quebras
e as linhas de erro do jogo em `mods\buckshot_modmenu.log` na pasta do jogo, guardado linha a linha, por isso
nada se perde se o jogo for abaixo. Guarda até 128 MB ao longo de muitas sessões. Vê
[O log de depuração](Troubleshooting-pt#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Como sei que o mod está a funcionar e que versão tenho?

Olha para o canto inferior esquerdo do menu principal do jogo. Desde a v1.5.0, o mod acrescenta a sua linha logo a seguir à
versão do jogo: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. O segundo número é a versão do
mod. O instalador também mostra que versão está instalada quando o abres. A linha só muda o texto no teu ecrã; entrar em salas de multijogador não é afetado.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Funciona em Linux, Steam Deck ou Mac?

Não foi testado. O instalador e o `install.bat` precisam do Windows. Se experimentares uma instalação manual com Proton, conta
como correu no [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Como mudo o idioma?

Muda-o nas definições do próprio jogo. O mod segue automaticamente, também com o jogo a correr.
Esta wiki está nos mesmos 16 idiomas: usa a barra de idiomas no topo da página. Vê
[Traduções](Translations-pt).

### <a name="can-i-use-another-key-than-f1"></a>Posso usar outra tecla em vez do F1?

Pelo menu ainda não. Se te sentires à vontade para editar o script, muda `const MENU_KEY := KEY_F1` perto
do início de `mods\buckshot_modmenu.gd` na pasta do jogo (por exemplo para `KEY_F3`; F2 é a tecla do item
próprio *munição para o fim*). Reinstalar, atualizar ou reparar o mod substitui a alteração.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Onde estão as minhas definições e como as reponho?

Em `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Fecha o jogo e apaga o
ficheiro para voltares aos valores predefinidos (só a ajuda de memória ligada, gráficos como o original). Só para os gráficos,
clica em **[ REDEFINIR ]** na página dos gráficos; repõe os três separadores.

### <a name="does-it-work-together-with-other-mods"></a>Funciona juntamente com outros mods?

Se outro mod também usar o `override.cfg`, os dois têm de estar no mesmo ficheiro. O instalador e o `install.bat` guardam
um `override.cfg` existente como `override.cfg.bak`. Volta a acrescentar à mão as linhas `[autoload]` do outro mod, vê
[Instalação manual](Installation-pt#manual-installation).

### <a name="what-does-it-cost"></a>Quanto custa?

Nada. O mod é gratuito e de código aberto sob a
[licença MIT](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

A tua pergunta não está aqui? [Pergunta no Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
