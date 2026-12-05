<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · **Português** · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página foi traduzida do inglês com a ajuda de IA. A versão principal é a [versão em inglês](Installation); se houver diferenças, vale a versão em inglês. As correções são muito bem-vindas: [como ajudar](Translations-pt#help-with-the-translations).

> [!IMPORTANT]
> Usa sempre a [versão mais recente](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Todas as versões antigas continuam no GitHub para que o histórico fique completo, mas os seus instaladores têm
> problemas de segurança conhecidos: vê [Problemas conhecidos das versões antigas](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/pt/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Requisitos

- Buckshot Roulette, **versão Steam, no Windows** (testado com a V2.2.0).
- A tua própria cópia do jogo. O mod não contém ficheiros do jogo.

## <a name="install-with-the-setup-easiest"></a>Instalar com o instalador (o mais fácil)

1. Transfere `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` da
   [versão mais recente](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) e executa-o.
2. O instalador encontra o jogo sozinho, também noutras bibliotecas do Steam. Se mostrar «O Buckshot Roulette não foi
   encontrado automaticamente.», clica em **Alterar...** e escolhe `Buckshot Roulette.exe` na pasta do jogo.
   Para encontrar a pasta: no Steam, clique direito em Buckshot Roulette → **Gerir** → **Explorar ficheiros locais**.
3. Clica em **Instalar**. Quando disser «Pronto!», clica em **Iniciar o jogo** (ou inicia-o pelo Steam) e carrega em
   **F1**. Podes fechar o instalador logo a seguir, não precisa de ficar aberto.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="O instalador encontrou o jogo e está pronto para instalar">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="O instalador terminou: inicia o jogo e carrega em F1">
</p>

Em baixo à esquerda no menu principal do jogo, a versão do jogo passa a ser seguida de
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (com a versão do mod que instalaste).

O instalador abre no idioma em que jogas (ou no idioma do Windows, se ainda não iniciaste
o jogo). O botão com o globo em cima à direita muda entre os 16 idiomas.

O instalador também funciona com o teclado: **Tab** passa de um botão para outro, **Enter** inicia a ação
principal e **Esc** fecha a janela.

### <a name="windows-protected-your-pc"></a>«O Windows protegeu o computador»

O instalador não tem assinatura digital, por isso o Windows SmartScreen pode bloqueá-lo da primeira vez. Clica em **Mais informações**
e depois em **Executar mesmo assim**. O teu navegador também pode perguntar se queres manter o ficheiro.

Para teres a certeza de que o ficheiro é o verdadeiro, compara a sua soma de verificação com o SHA256 nas
[notas da versão](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

O código-fonte do instalador é [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
no repositório, com os seus textos em [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Se preferires não executar nenhum exe, usa o zip mais abaixo.

### <a name="no-write-access-to-the-game-folder"></a>«Sem permissão de escrita na pasta do jogo.»

O Steam está muitas vezes instalado em `C:\Program Files (x86)`, que exige direitos de administrador. O instalador mostra então
um botão **Executar como administrador**: clica nele e confirma a pergunta do Windows.

## <a name="install-with-the-zip-installbat"></a>Instalar com o zip (install.bat)

1. Transfere `buckshot-roulette-modmenu-vX.Y.Z.zip` da
   [versão mais recente](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) e extrai-o.
2. Faz duplo clique em **`install.bat`**. Encontra a instalação do Steam automaticamente, também noutras bibliotecas
   do Steam.
3. Inicia o jogo e carrega em **F1**.

### <a name="installbat-cant-find-the-game"></a>O install.bat não encontra o jogo

Executa o instalador a partir do PowerShell e indica a pasta que contém `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>O install.bat diz «No write access to the game folder»

Clique direito em `install.bat` e escolhe **Executar como administrador**.

## <a name="what-the-installers-change"></a>O que os instaladores mudam

O instalador e o `install.bat` fazem exatamente o mesmo:

| Onde | Ficheiro | O que é |
|---|---|---|
| Pasta do jogo | `mods\buckshot_modmenu.gd` | O próprio mod. |
| Pasta do jogo | `override.cfg` | Diz ao jogo para carregar o mod ao arrancar. |
| Pasta do jogo | `override.cfg.bak` | Só se já tinhas um `override.cfg`: o teu ficheiro antigo, reposto ao desinstalar. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | As tuas definições do mod, criadas quando mudas uma opção. |

Nenhum ficheiro do jogo é alterado, nada é transferido e mais nada no teu PC é tocado. Por segurança, ambos
recusam-se a trabalhar se a pasta do jogo, a pasta `mods` ou um destes ficheiros for uma ligação (ligação simbólica,
junção ou ligação física), e mantêm as pastas abertas enquanto trabalham, para nunca poderem ser desviados
para escrever noutro sítio.

## <a name="update"></a>Atualizar

Transfere o instalador mais recente e executa-o: mostra a versão que tens e oferece **Atualizar para X.Y.Z**.
Ou transfere o novo zip e executa de novo o `install.bat`. Em ambos os casos só o ficheiro do mod é substituído e as tuas
definições mantêm-se.

## <a name="uninstall"></a>Desinstalar

Executa o instalador e clica em **Remover o mod**, depois em **Sim, remover**. Ou faz duplo clique em **`uninstall.bat`** do
zip. Ambos removem o `override.cfg` (só se foi escrito por este mod), repõem um
`override.cfg` guardado e apagam o ficheiro do mod, as tuas definições do mod e o log de depuração.

À mão: fecha o jogo e apaga `override.cfg` e `mods\buckshot_modmenu.gd` na pasta do jogo.

## <a name="manual-installation"></a>Instalação manual

1. Na pasta do jogo (onde está `Buckshot Roulette.exe`), cria uma pasta `mods` e copia
   `mods/buckshot_modmenu.gd` para dentro dela.
2. Ao lado do exe, cria um ficheiro `override.cfg` (UTF-8 sem BOM). O caminho tem de ser **absoluto** e usar
   barras `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Se já tens um `override.cfg` de outro mod, acrescenta a linha `BuckshotModMenu=...` à sua
secção `[autoload]` em vez de substituir o ficheiro.

Continuas com problemas? Vê [Resolução de problemas](Troubleshooting-pt) ou
[pergunta no Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
