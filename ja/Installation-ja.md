<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · **日本語** · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> このページはAIの助けを借りて英語から翻訳されました。基準は[英語版](Installation)で、内容が異なる場合は英語版が優先されます。修正はいつでも歓迎です：[協力する方法](Translations-ja#help-with-the-translations)。

> [!IMPORTANT]
> 必ず[最新リリース](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)を使ってください。履歴を完全に残すため古いバージョンもすべて GitHub に残してありますが、それらのインストーラーには既知のセキュリティ上の問題があります: [古いバージョンの既知の問題](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ja/SECURITY.md#known-problems-in-older-versions)を参照してください。

## <a name="requirements"></a>必要なもの

- Buckshot Roulette、**Windows 上の Steam 版**(V2.2.0 で動作確認済み)。
- ご自身で所有しているゲーム。MOD にはゲームのファイルは含まれていません。

## <a name="install-with-the-setup-easiest"></a>セットアップでインストール(いちばん簡単)

1. [最新リリース](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)から `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` をダウンロードして実行します。
2. セットアップは、別の Steam ライブラリにある場合も含めて、ゲームを自分で見つけます。「Buckshot Roulette が自動では見つかりませんでした。」と表示されたら、**変更...** をクリックしてゲームフォルダー内の `Buckshot Roulette.exe` を選んでください。フォルダーの探し方: Steam で Buckshot Roulette を右クリック → **管理** → **ローカルファイルを閲覧**。
3. **インストール** をクリックします。「完了しました！」と表示されたら **ゲームを起動** をクリックし(または Steam から起動し)、**F1** を押します。セットアップはすぐに閉じてかまいません。開いたままにしておく必要はありません。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="ゲームを見つけてインストールの準備ができたセットアップ">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="完了したセットアップ: ゲームを起動して F1 を押す">
</p>

これでゲームのメインメニュー左下、ゲームバージョンの後ろに `- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`(インストールした MOD のバージョン付き)と表示されます。

セットアップは、ゲームで使っている言語で開きます(ゲームをまだ起動していない場合は Windows の言語)。右上の地球儀ボタンで 16 言語すべてを切り替えられます。

セットアップはキーボードでも操作できます: **Tab** でボタン間を移動、**Enter** でメインの操作を実行、**Esc** でウィンドウを閉じます。

### <a name="windows-protected-your-pc"></a>「WindowsによってPCが保護されました」

セットアップにはコード署名がないため、Windows SmartScreen が初回に止めることがあります。**詳細情報** をクリックし、次に **実行** をクリックしてください。ブラウザーもファイルを保存するか尋ねることがあります。

ファイルが本物か確かめるには、そのチェックサムを[リリースノート](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)の SHA256 と比べてください:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

セットアップのソースコードはリポジトリの [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)、そのテキストは [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs) にあります。exe を実行したくない場合は、下で説明する zip ファイルを使ってください。

### <a name="no-write-access-to-the-game-folder"></a>「ゲームフォルダーへの書き込み権限がありません。」

Steam は `C:\Program Files (x86)` にインストールされていることが多く、そこには管理者権限が必要です。その場合セットアップは **管理者として実行** ボタンを表示します: クリックして Windows の確認に答えてください。

## <a name="install-with-the-zip-installbat"></a>zip ファイルからインストール(install.bat)

1. [最新リリース](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)から `buckshot-roulette-modmenu-vX.Y.Z.zip` をダウンロードして展開します。
2. **`install.bat`** をダブルクリックします。別の Steam ライブラリにある場合も含めて、Steam のインストール先を自分で見つけます。
3. ゲームを起動して **F1** を押します。

### <a name="installbat-cant-find-the-game"></a>install.bat がゲームを見つけられない

PowerShell からインストーラーを実行し、`Buckshot Roulette.exe` があるフォルダーを指定します:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat が「No write access to the game folder」と表示する

`install.bat` を右クリックして **管理者として実行** を選んでください。

## <a name="what-the-installers-change"></a>インストーラーが変更するもの

セットアップと `install.bat` はまったく同じことをします:

| 場所 | ファイル | 内容 |
|---|---|---|
| ゲームフォルダー | `mods\buckshot_modmenu.gd` | MOD 本体。 |
| ゲームフォルダー | `override.cfg` | 起動時に MOD を読み込むようゲームに指示します。 |
| ゲームフォルダー | `override.cfg.bak` | すでに `override.cfg` があった場合のみ: 元のファイル。削除時に元に戻されます。 |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | MOD の設定。オプションを変更すると作成されます。 |

ゲームのファイルは一切変更されず、何もダウンロードされず、PC 上のほかのものにも触れません。安全のため、ゲームフォルダー、`mods` フォルダー、またはこれらのファイルのどれかがリンク(シンボリックリンク、ジャンクション、ハードリンク)の場合、どちらも動作を拒否します。また作業中はフォルダーを開いたままにするため、別の場所に書き込むようリダイレクトされることはありません。

## <a name="update"></a>更新

最新のセットアップをダウンロードして実行してください: インストール済みのバージョンを表示し、**X.Y.Z に更新** を提案します。または新しい zip ファイルをダウンロードして `install.bat` をもう一度実行します。どちらの場合も MOD のファイルだけが置き換えられ、設定はそのまま残ります。

## <a name="uninstall"></a>削除

セットアップを実行して **MODを削除** をクリックし、次に **はい、削除します** をクリックします。または zip ファイルの **`uninstall.bat`** をダブルクリックします。どちらも `override.cfg` を削除し(この MOD が書いた場合のみ)、バックアップした `override.cfg` を元に戻し、MOD のファイル、MOD の設定、デバッグログを削除します。

手動の場合: ゲームを閉じて、ゲームフォルダーの `override.cfg` と `mods\buckshot_modmenu.gd` を削除します。

## <a name="manual-installation"></a>手動インストール

1. ゲームフォルダー(`Buckshot Roulette.exe` がある場所)に `mods` フォルダーを作り、そこに `mods/buckshot_modmenu.gd` をコピーします。
2. exe の隣に `override.cfg` ファイルを作ります(BOM なしの UTF-8)。パスは**絶対パス**で、スラッシュ `/` を使う必要があります:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

ほかの MOD の `override.cfg` がすでにある場合は、ファイルを置き換えずに、その `[autoload]` セクションに `BuckshotModMenu=...` の行を追加してください。

それでも動きませんか？[トラブルシューティング](Troubleshooting-ja)を見るか、[Q&A で質問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)してください。
