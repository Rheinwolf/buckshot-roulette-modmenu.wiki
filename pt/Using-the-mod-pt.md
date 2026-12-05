<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · [Français](Using-the-mod-fr) · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · **Português** · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página foi traduzida do inglês com a ajuda de IA. A versão principal é a [versão em inglês](Using-the-mod); se houver diferenças, vale a versão em inglês. As correções são muito bem-vindas: [como ajudar](Translations-pt#help-with-the-translations).

## <a name="opening-the-menu"></a>Abrir o menu

No menu principal do jogo, a linha em baixo à esquerda mostra que o mod está carregado e qual a versão que
tens, logo a seguir à versão do jogo: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Carrega em **F1** para abrir e fechar o menu. Da primeira vez em cada sessão de jogo passa uma pequena introdução: um clique
mostra o texto todo, o clique seguinte abre o menu.

**Esc** volta atrás: de uma página para a página principal, e na página principal sai do menu. O Backspace e
os botões Start e B de um comando fazem o mesmo, como no menu do próprio jogo. Enquanto o menu está aberto,
manter o Esc premido não te tira do jogo por engano.

Enquanto o menu está aberto, o jogo não recebe nenhum comando. Clica numa opção para a ligar ou desligar.

**F2** usa na tua vez o item próprio [*munição para o fim*](Cheats-and-mods-pt#custom-item-shell-to-the-back), se
estiver ligado. Caso contrário, o F2 continua a ser do jogo.

![Menu de mods](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## <a name="options"></a>Opções

| Opção | Predefinição | O que faz | Classificação e conquistas |
|---|---|---|---|
| **Ajuda de memória** | **ligado** | Mostra quantas munições reais e sem bala ainda restam, mais uma fila com uma munição por disparo. As munições que viste com o telemóvel descartável ou a lupa aparecem a cores. | continuam abertas |
| **Painel grande** | desligado | Duplica o tamanho do painel de munição. | sem efeito |
| **Log de depuração** | desligado | Escreve o que o mod faz, os FPS, as quebras e os erros em `mods\buckshot_modmenu.log` na pasta do jogo, linha a linha no momento em que acontece (no máximo 128 MB). Vê [Resolução de problemas](Troubleshooting-pt#the-debug-log). | sem efeito |
| **Trapaças** | desligado | Abre a página das trapaças com quatro separadores: a ordem das munições, invulnerável, repor as tuas vidas, o dealer com 1 vida, escolher o item que tiras, os teus itens por carga, inverter a munição na câmara, dano a dobrar e algemas sem fim. Vê [Trapaças e mods](Cheats-and-mods-pt). | bloqueadas |
| **Mods** | original | Abre a página dos mods com três separadores: *o dealer sabe tudo* (uma partida hardcore), vidas, munições e itens por carga, o conjunto de itens e o item próprio *munição para o fim*. Vê [Trapaças e mods](Cheats-and-mods-pt#mods). | bloqueadas |
| **Gráficos** | original | Abre a página dos gráficos com três separadores: resolução 3D até 8K, superamostragem, um limite de render beta até 16x, MSAA, FXAA, TAA, filtros de textura, qualidade das sombras, bloom, o filtro retrô, brilho, nitidez, anti-bandas, VSync, um limite de FPS, e onde ficam os FPS e o painel de munição. Vê [Gráficos](Graphics-pt). | sem efeito |

As tuas definições são guardadas e ficam iguais da próxima vez que iniciares o jogo.

**Trapaças**, **Mods** e **Gráficos** abrem cada um uma página com separadores. Clica num separador para mudar para ele; uma estrela (\*)
ao lado do nome de um separador significa que lá foi mudada uma definição. Um clique passa uma definição para o valor seguinte e um
clique direito para o anterior. **[ REDEFINIR ]** repõe a página inteira no original, **[ VOLTAR ]**
regressa à página principal. Todos os pormenores estão nas páginas [Trapaças e mods](Cheats-and-mods-pt) e
[Gráficos](Graphics-pt).

## <a name="the-shell-display"></a>O painel de munição

Durante uma partida a solo, o painel de munição mostra as informações do mod. Fica em cima à esquerda;
podes movê-lo para outro canto ou para o centro em cima ou em baixo com **Painel de munição** no separador ECRÃ
da página [Gráficos](Graphics-pt#screen).

![Painel de munição](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`REAIS 2 SEM BALA 3`**: as munições que restam (ajuda de memória). Os números ficam no ecrã durante toda
  a partida; entre duas cargas mostram `REAIS 0 SEM BALA 0`.
- **A fila de munições**: uma munição por disparo, a primeira está na câmara (marca amarela).
  - **Contorno cinzento**: uma munição que não viste.
  - **Vermelho / azul**: real / sem bala. Sem *ordem das munições*, só aparecem a cores as munições que **tu** viste com o telemóvel descartável ou
    a lupa. Avançam quando munições são disparadas ou ejetadas, e um inversor
    inverte-as. As munições que o dealer vê ficam cinzentas. Depois da carga seguinte, fica tudo cinzento outra vez.
  - Com a trapaça **ordem das munições**, todas as munições aparecem a cores: a ordem exata.
- Quando a opção para daltónicos do jogo está ligada, as munições usam as suas cores para daltónicos (branco = real, cinzento escuro
  = sem bala).
- **`HARDCORE`**: o mod *o dealer sabe tudo* está ligado: o dealer conhece todas as munições.
- **`DUELO`**: *o dealer sabe tudo* e *ordem das munições* estão os dois ligados: um duelo em pé de igualdade.
- **`TRAPAÇAS`** / **`MODS`**: há outras trapaças ou outros mods ligados.
- **`F2 = MUNIÇÃO PARA O FIM (RESTAM 2)`**: o item próprio
  [*munição para o fim*](Cheats-and-mods-pt#custom-item-shell-to-the-back) está ligado, com este número de usos
  restantes na carga atual.
- **`NA CÂMARA: INVERTIDA, DESCONHECIDA`**: um inversor inverteu a munição na câmara. A ajuda de memória não
  revela em que se tornou e mantém os números de antes.
- **`TRAPAÇAS DESLIGADAS: FALTA A PROTEÇÃO`**: há trapaças ou mods ligados, mas o mod não consegue bloquear
  o envio ou as conquistas em segurança neste momento, por isso ficam sem efeito (vê abaixo).
- **`CLASSIFICAÇÃO: SIM / NÃO`**: se esta partida ainda poderia ser enviada para a classificação. Esta linha
  aparece sempre durante uma partida.

## <a name="leaderboard-and-achievements"></a>Classificação e conquistas

- O jogo só envia pontuações em **Double or Nothing**, no fim de uma partida.
- A **ajuda de memória** só mostra o que poderias acompanhar tu mesmo (os números que o jogo anuncia,
  menos as munições que viste disparar ou ejetar, mais as munições que o telemóvel descartável ou a lupa te mostraram).
  A classificação continua aberta com ela.
- Assim que **uma trapaça ou um mod** esteve ligado durante uma partida, mesmo que só por um momento, ou um botão de trapaça foi usado, essa partida
  fica marcada: o mod bloqueia o seu envio e impede que as **conquistas do Steam** do jogo sejam desbloqueadas até
  a partida acabar. Desligar de novo não tira a marca. A partida seguinte começa limpa.
- *O dealer sabe tudo* torna o jogo mais difícil, mas muda as regras, por isso conta como um mod como os outros.
- Para ligar a primeira trapaça ou o primeiro mod a meio de uma partida limpa, tens de **clicar uma segunda vez
  em 4 segundos**, para não perderes uma partida sem querer.
- Se o mod não conseguir bloquear o envio ou as conquistas em segurança (por exemplo depois de uma atualização do jogo), as trapaças
  e os mods ficam sem efeito nessa partida. O menu mostra então
  `ESTA PARTIDA: TRAPAÇAS SEM EFEITO (FALTA A PROTEÇÃO)`.
- No **multijogador**, o menu e todas as funções de jogo estão desligados. Só as definições gráficas que escolheste continuam
  ativas, porque só mudam a forma como o jogo é desenhado no teu próprio ecrã.
- As definições gráficas nunca afetam a classificação nem as conquistas.

A parte de baixo do menu diz-te sempre em que ponto estás, por exemplo `ESTA PARTIDA: CLASSIFICAÇÃO POSSÍVEL` ou
`ESTA PARTIDA: SEM CLASSIFICAÇÃO - UMA TRAPAÇA ESTEVE ATIVA`. Fora de uma partida mostra o que vai acontecer na
**próxima** partida.

## <a name="language"></a>Idioma

O mod segue automaticamente a definição de idioma do jogo. Vê [Traduções](Translations-pt).
