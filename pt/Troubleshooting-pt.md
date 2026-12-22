<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · **Português** · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página foi traduzida do inglês com a ajuda de IA. A versão principal é a [versão em inglês](Troubleshooting); se houver diferenças, vale a versão em inglês. As correções são muito bem-vindas: [como ajudar](Translations-pt#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>O mod está carregado?

Olha para o canto inferior esquerdo do menu principal do jogo. Quando o mod está carregado, a versão do jogo é aí
seguida da linha do mod, por exemplo `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (desde a
v1.5.0). Também te diz que versão do mod tens. Se a linha faltar, o jogo não carregou o
mod: vê [O F1 não faz nada](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Verificar o log do jogo

Muitos problemas podem ser delimitados com o log do jogo:

1. **Fecha o jogo.** O log só é escrito por completo quando o jogo fecha.
2. Abre `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (cola o caminho na
   barra de endereço do Explorador de Ficheiros).
3. Procura `[ModMenu]`.

Se vires uma linha como `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: PT)`, o mod está a funcionar.
Se não houver nenhuma linha `[ModMenu]`, o jogo não carregou o mod. Se mudaste definições gráficas,
uma segunda linha como `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` lista-as.
Enquanto o limite de render beta estiver ligado, aparece também `[ModMenu] graphics: beta render on`.

> [!WARNING]
> O log pode conter o teu **nome no Steam e o teu ID do Steam**. Se o publicares em algum lado, copia só as
> linhas `[ModMenu]` e as linhas de erro, e remove tudo o que for pessoal.

## <a name="the-debug-log"></a>O log de depuração

Para problemas difíceis de apanhar (falhas, bloqueios, quebras, algo que só acontece de vez em quando),
liga o **log de depuração** no menu de mods. A partir daí, o mod escreve em
`mods\buckshot_modmenu.log` na pasta do jogo, também nas sessões seguintes, até o desligares.
Cada linha tem uma marca temporal e é guardada logo, por isso nada se perde quando o jogo vai abaixo ou congela.

Contém:

- linhas `=== start` e `=== end` à volta de cada sessão. Um início sem fim significa que o jogo foi abaixo,
  congelou ou foi fechado à força. A sessão seguinte di-lo então nas primeiras linhas.
- O teu sistema: versão do Windows, CPU, placa gráfica, a versão do controlador (só lida ao iniciar o jogo,
  porque o Windows demora alguns segundos a dá-la), a maior textura que a tua placa permite, o tamanho do ecrã
  e da janela, e todas as definições do mod e dos gráficos.
- Tudo o que o mod faz (`[mod]`), o menu e a janela (`[ui]`), e o que todos à mesa veem
  de qualquer forma (`[game]`: cada nova carga com os seus números, cada munição disparada ou ejetada). A ordem escondida só aparece
  enquanto *ordem das munições* ou *o dealer sabe tudo* estiver ligado, quando a partida já não conta de qualquer forma.
- FPS, resolução 3D, memória de vídeo e quebras a cada 10 segundos (`[perf]`), e cada momento em que o jogo
  ficou parado um segundo ou mais.
- As linhas de erro do próprio log do jogo da tua última sessão de jogo (`[engine]`), com as repetições contadas.
  Outras execuções do exe do jogo pelo meio (por exemplo testes do mod ou ferramentas) são ignoradas, por isso os erros delas
  nunca aparecem como teus.

O log guarda até 128 MB: aos 64 MB, `buckshot_modmenu.log` passa a `buckshot_modmenu.old.log`
(substituindo o mais antigo) e começa um ficheiro novo. Os IDs do Steam e o teu nome de utilizador do Windows são ocultados, por isso
podes publicar partes dele num issue. O nome passa a `<user>` sempre que for o nome de uma pasta num caminho, também
fora de `C:\Users` (por exemplo `D:\<user>\SteamLibrary`). Se não for possível escrever na pasta do jogo, o log vai para junto das definições
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) e o mod avisa-te.

## <a name="f1-does-nothing"></a>O F1 não faz nada

- Se o menu principal não mostrar `MOD MENU LOADED` ao lado da versão do jogo, o mod não foi carregado de todo.
  Os pontos abaixo ajudam.
- **Reinicia o jogo** se estava aberto enquanto instalavas o mod.
- Verifica se a pasta do jogo contém `override.cfg` e `mods\buckshot_modmenu.gd`. Se não, executa de novo
  o instalador (oferece então **Reparar**) ou o `install.bat` e lê as mensagens.
- **Mudaste o jogo** para outro disco ou outra biblioteca do Steam? O `override.cfg` guarda o caminho completo
  do ficheiro do mod e ainda indica a pasta antiga. Executa de novo o instalador (desde a v1.8.0 ele nota isto
  e oferece **Reparar**) ou o `install.bat`.
- Se o `override.cfg` existir mas não mencionar `BuckshotModMenu`, outro mod ou uma ferramenta substituiu-o. Executa de novo
  o instalador ou o `install.bat`, ou acrescenta a linha à mão ([Instalação manual](Installation-pt#manual-installation)).
- Procura linhas `[ModMenu]` no [log do jogo](#checking-the-game-log).
- No multijogador, o menu está desligado de propósito. O F1 mostra então só `O MENU DE MODS ESTÁ DESLIGADO NO MULTIJOGADOR`.

## <a name="windows-says-windows-protected-your-pc"></a>O Windows diz «O Windows protegeu o computador»

O instalador não tem assinatura digital, por isso o SmartScreen bloqueia-o da primeira vez. Clica em **Mais informações** e depois em
**Executar mesmo assim**. Para verificares que o ficheiro é o verdadeiro, compara a sua soma de verificação SHA256 com as notas
da versão, vê [Instalação](Installation-pt#windows-protected-your-pc). Ou usa antes o zip com o `install.bat`.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>O instalador diz «O Buckshot Roulette não foi encontrado automaticamente.»

Clica em **Alterar...** e escolhe `Buckshot Roulette.exe` na pasta do jogo. No Steam: clique direito no jogo,
depois **Gerir** → **Explorar ficheiros locais**. Com o `install.bat`, indica a pasta à mão, vê
[Instalação](Installation-pt#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>«Sem permissão de escrita na pasta do jogo.»

O Steam em `C:\Program Files (x86)` exige direitos de administrador. No instalador, clica em
**Executar como administrador**. Com o zip, clique direito em `install.bat` e escolhe **Executar como administrador**.

## <a name="the-installer-says--is-a-link"></a>O instalador diz «... é uma ligação»

A pasta do jogo, a sua pasta `mods`, o `override.cfg` ou outro ficheiro em que o instalador mexeria é uma ligação
simbólica, uma junção ou uma ligação física (por exemplo criada por uma ferramenta que move jogos para outro disco). Por segurança,
o instalador e o `install.bat` nunca escrevem através de ligações, porque uma ligação podia apontar para qualquer sítio do teu PC.
Substitui a ligação pela pasta ou pelo ficheiro verdadeiro (ou indica ao instalador a verdadeira pasta do jogo) e tenta de novo.

Uma ligação numa pasta *acima* da pasta do jogo não faz mal: os instaladores escrevem então o caminho verdadeiro
da pasta do jogo no `override.cfg`.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>O instalador diz «Está instalada a versão ..., mais recente do que este instalador»

Abriste um instalador mais antigo. Transfere o mais recente da
[versão mais recente](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Se quiseres mesmo
a versão mais antiga, clica em **Instalar ... mesmo assim**; as tuas definições mantêm-se.

## <a name="the-setup-is-in-the-wrong-language"></a>O instalador está no idioma errado

O instalador abre no idioma definido no jogo, ou no idioma do Windows se ainda não iniciaste o
jogo. Clica no botão com o globo em cima à direita da janela para escolheres outro. O instalador
não se lembra da escolha e não muda nada no jogo.

## <a name="the-shell-display-doesnt-show-up"></a>O painel de munição não aparece

O painel só aparece durante uma **partida a solo**. A linha da classificação está sempre lá. Os
números das munições e a fila de munições só aparecem quando a ajuda de memória ou *ordem das munições* está ligada; aí ficam
durante toda a partida (`REAIS 0 SEM BALA 0` entre duas cargas). Abre o menu com F1 e verifica as opções.

Fica em cima à esquerda, a não ser que o tenhas movido: verifica o **Painel de munição** no separador ECRÃ da página
[Gráficos](Graphics-pt#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Uma munição que vi com o telemóvel descartável ou a lupa continua cinzenta

O mod reconhece o telemóvel pelo texto que o jogo mostra e a lupa pela animação do jogador. Uma
atualização do jogo pode mudar as duas coisas. Verifica o [log do jogo](#checking-the-game-log): a linha
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` significa que o mod encontrou os dois, e
cada revelação acrescenta uma linha como `[ModMenu] burner phone showed shell 4` ou
`[ModMenu] magnifier showed shell 1`. Se disser `false` ou faltarem as linhas das revelações,
por favor [comunica-o](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) com a tua
versão do jogo e o teu idioma.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>A linha da classificação diz NÃO, mas desliguei as trapaças

É de propósito. Assim que uma trapaça ou um mod esteve ligado durante uma partida, essa partida fica marcada, mesmo que o desligues
outra vez: sem classificação, sem conquistas. A tua partida seguinte começa limpa.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Já não me saem a lupa nem o telemóvel descartável

É de propósito enquanto a trapaça *ordem das munições* estiver ligada: já conheces todas as munições de qualquer forma. Vê
[Lupa e telemóvel descartável](Cheats-and-mods-pt#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Um botão [ USAR ] diz «SÓ NA TUA VEZ» ou «AGORA NÃO É POSSÍVEL»

**Repor vidas**, **dealer com 1 vida** e **inverter munição na câmara** só funcionam numa partida a solo, na
tua vez, quando há alguma coisa a fazer (por exemplo, não com as vidas cheias, nem quando o dealer só tem 1
vida).

## <a name="cheats-inactive-no-leaderboard-protection"></a>«TRAPAÇAS SEM EFEITO (FALTA A PROTEÇÃO)»

No painel de munição aparece como `TRAPAÇAS DESLIGADAS: FALTA A PROTEÇÃO`. O mod não encontrou uma forma
segura de bloquear o envio da pontuação ou as conquistas do Steam, por exemplo porque uma atualização do jogo mudou
alguma coisa. Para proteger as duas coisas, as trapaças e os mods ficam sem efeito nessa partida. A ajuda de memória continua a funcionar. Por favor [comunica-o](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
com a tua versão do jogo.

## <a name="the-game-looks-different"></a>O jogo tem um aspeto diferente

Há alguma coisa mudada na página [Gráficos](Graphics-pt). Abre o menu com F1: a linha **Gráficos** diz então
`PERSONALIZADO` em vez de `ORIGINAL`. Abre-a: uma estrela (\*) ao lado do nome de um separador mostra que separadores têm definições
mudadas. Clica em **[ REDEFINIR ]** para voltares ao aspeto original do jogo em todos os separadores.

Demasiado escuro ou demasiado claro? Verifica o **brilho** no separador ECRÃ; 100 % é o original.

Se usavas os **gráficos nítidos** nas versões v0.9.9 a v1.0.5, o mod passou isso para a resolução 3D **Nativa**.

## <a name="the-game-runs-slowly-or-stutters"></a>O jogo está lento ou tem quebras

Definições gráficas mais altas custam desempenho, e o próprio jogo já é exigente em algumas salas.

1. Liga o **Mostrar FPS** na página dos gráficos para veres a taxa de fotogramas.
2. Se o **limite de render** estiver acima de 2x, volta primeiro a pô-lo em 2x. A beta é extremamente exigente.
3. Depois baixa a **resolução 3D** (por exemplo 720p ou 1080p com FSR 1.0), depois o **MSAA**.
4. No separador DETALHES, volta a pôr a **resolução das sombras** em 4096 e o **filtro das sombras** em baixo.
5. O FXAA e a nitidez quase não custam nada e mesmo assim deixam as arestas mais limpas.
6. Verifica se o **limite de FPS** no separador ECRÃ está desligado ou acima da taxa de fotogramas que queres.
7. **[ REDEFINIR ]** devolve-te o desempenho original do jogo.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>A imagem rasga, ou a taxa de fotogramas fica nos 60

As duas coisas vêm das definições **VSync** e **limite de FPS** no separador ECRÃ da página [Gráficos](Graphics-pt#screen).

- **Tearing** (um corte horizontal na imagem quando a câmara se mexe): põe o VSync em **Ligado**, ou em
  **Rápido** se o teu controlador gráfico o suportar.
- **Taxa de fotogramas presa à do teu monitor** (por exemplo 60): isso é o VSync em **Ligado**, como no original.
  Põe-no em **Desligado** ou **Rápido** para mais FPS. Se a taxa de fotogramas ficar num valor mais baixo, verifica o **limite de FPS**.
- **Rápido** comporta-se como **Ligado** quando o controlador gráfico não o suporta.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>O jogo congelou depois de eu mudar uma definição gráfica

O mais provável é que a memória gráfica tenha acabado, normalmente com o [limite de render beta](Graphics-pt#beta-render-limit)
(4x, 8x ou 16x) junto com MSAA ou TAA. O jogo não consegue evitar isso e deixa de responder.

1. Carrega em **Ctrl+Alt+Del**, abre o **Gestor de Tarefas** e termina o Buckshot Roulette aí.
2. Inicia o jogo de novo. Se a beta estava ligada, o mod volta sozinho ao limite de render 2x e mostra
   `LIMITE DE RENDER DE VOLTA A 2X: O ÚLTIMO JOGO NÃO TERMINOU CORRETAMENTE`. Todas as outras definições mantêm-se.
3. Antes de tentares a beta outra vez, **desliga o MSAA e o TAA**, e experimenta primeiro uma resolução 3D mais baixa ou 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>«LIMITE DE RENDER DE VOLTA A 2X: O ÚLTIMO JOGO NÃO TERMINOU CORRETAMENTE»

O jogo foi fechado ou foi abaixo com o limite de render beta ligado, por isso o mod voltou a pô-lo em 2x por
segurança. Tudo o resto fica como o definiste. Podes voltar a ligar a beta na página [Gráficos](Graphics-pt).
Se continuar a acontecer, vê [a secção acima](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>O mod mostra o idioma errado

O mod usa o idioma definido nas definições do próprio jogo. Muda-o lá e o mod segue logo.
Se um texto no teu idioma soar mal, vê [Traduções](Translations-pt).

## <a name="the-mod-stopped-working-after-a-game-update"></a>O mod deixou de funcionar depois de uma atualização do jogo

Remove o mod para jogares sem ele (instalador → **Remover o mod**, ou `uninstall.bat`), e por favor
[abre um issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) com a nova
versão do jogo.

---

Continuas com problemas? [Pergunta no Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
e indica a tua versão do mod, a versão do jogo e as linhas `[ModMenu]` do log.
