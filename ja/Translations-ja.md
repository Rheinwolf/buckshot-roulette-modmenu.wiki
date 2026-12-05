<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · **日本語** · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> このページはAIの助けを借りて英語から翻訳されました。基準は[英語版](Translations)で、内容が異なる場合は英語版が優先されます。修正はいつでも歓迎です：[協力する方法](Translations-ja#help-with-the-translations)。

MOD は **ゲーム本来の言語設定** に自動で合わせます。ゲームの実行中に変えた場合も同じです。設定することは何もありません。

## <a name="supported-languages"></a>対応言語

| 言語 | ゲーム内のコード |
|---|---|
| 英語 | `EN` |
| エストニア語 | `EE` |
| ロシア語 | `RU` |
| スペイン語(中南米) | `ES LATAM` |
| スペイン語(スペイン) | `ES` |
| フランス語 | `FR` |
| イタリア語 | `IT` |
| 日本語 | `JA` |
| 韓国語 | `KO` |
| ポーランド語 | `PL` |
| ポルトガル語 | `PT` |
| ドイツ語 | `DE` |
| トルコ語 | `TR` |
| ウクライナ語 | `UA` |
| 簡体中国語 | `ZHS` |
| 繁体中国語 | `ZHT` |

ゲームが将来 MOD の知らない言語を使った場合、MOD は英語に切り替わります。

## <a name="the-setup"></a>セットアップ

セットアップのウィンドウも同じ 16 言語に対応しています。開くときは、次の順に言語を選びます:

1. ゲームで設定した言語(ゲームのオプションファイルから読み取ります。セットアップはこのファイルを変更しません)、
2. ゲームをまだ起動していない場合: Windows の表示言語、
3. それ以外は英語。

右上の地球儀ボタンで、マウスでもキーボードでも(Tab でボタンへ移動、Enter、矢印キー、Enter)いつでも言語を切り替えられます。`install.bat` と `uninstall.bat` は英語のみです。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="英語のセットアップ。16 言語のリストを開いたところ">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="同じセットアップを日本語で">
</p>

翻訳では、できる限りゲーム本来の言葉を使っています。たとえば実弾と空包、ディーラー、インバーター、「Double or Nothing」などです。チートと MOD のページのアイテム名は、ゲーム本来の翻訳からそのまま取っています。MOD はゲーム本来のフォントを使うので、これらの言語はすべて正しく表示されます。

## <a name="this-wiki-and-the-documentation"></a>この Wiki とドキュメント

この Wiki とリポジトリのドキュメント(README、CONTRIBUTING.md、SECURITY.md、ACCESSIBILITY.md、CODE_OF_CONDUCT.md)は、同じ 16 言語で読めます: 各ページ上部の言語バーか、サイドバーのリストを使ってください。リポジトリでは、翻訳は [`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) フォルダーに、言語ごとに 1 つのフォルダーで置かれています。これらの翻訳は AI の助けを借りて作られました。英語が引き続き正式版です: 翻訳と内容が違う場合は、英語のページが正しいです。

## <a name="help-with-the-translations"></a>翻訳を手伝う

翻訳はこの MOD のために書かれたもので、まだネイティブスピーカーの確認を受けていません。これらの言語のどれかを話せる方の協力を、心から歓迎します:

- **ちょっとしたフィードバック:** [翻訳フィードバックのスレッド](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3)に返信してください。
- **具体的な修正:** issue フォーム [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml) を使ってください。
- **大きな変更:** pull request を作成してください。MOD のテキストは `mods/buckshot_modmenu.gd` の末尾にある `STRINGS` テーブルに、セットアップのテキストは `setup/Strings.cs` にあります。[CONTRIBUTING.md の翻訳ルール](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ja/CONTRIBUTING.md#translations)を参照してください。
- **Wiki とドキュメント:** Wiki を編集できるのはコラボレーターだけなので、Wiki のページについては Translation fix フォームを使い、ページ名を書いてください。リポジトリのドキュメントについては、`translations` 内のそのファイルだけを変更する pull request を作成してください。[CONTRIBUTING.md のドキュメントの項](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ja/CONTRIBUTING.md#the-documentation)を参照してください。

issue、ディスカッション、pull request は、あなたの言語で書いてかまいません。
