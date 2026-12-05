<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · **日本語** · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> このページはAIの助けを借りて英語から翻訳されました。基準は[英語版](FAQ)で、内容が異なる場合は英語版が優先されます。修正はいつでも歓迎です：[協力する方法](Translations-ja#help-with-the-translations)。

### <a name="is-this-an-official-mod"></a>これは公式の MOD ですか？

いいえ。趣味で MOD を作っている人によるファンメイドの MOD です。Mike Klubnika や CRITICAL REFLEX とは関係がなく、承認も受けていません。

### <a name="does-it-change-game-files"></a>ゲームのファイルを変更しますか？

いいえ。セットアップ(または `install.bat`)は、ゲームフォルダーに `override.cfg` と `mods\buckshot_modmenu.gd` を追加するだけです。ゲームは起動時に `override.cfg` を読み、MOD も一緒に読み込みます。[インストール](Installation-ja#what-the-installers-change)を参照してください。

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>セットアップの exe は安全ですか？Windows が警告します。

警告(「WindowsによってPCが保護されました」)が出るのは、exe にコード署名がないためです: 署名用の証明書は毎年お金がかかり、無料の趣味の MOD にはその予算がありません。**詳細情報** をクリックし、次に **実行** をクリックしてください。セットアップは上の 2 つのファイルを書くだけで、何もダウンロードせず、ほかには何も変更しません。ソースコードは [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs) で、リリースノートには各ダウンロードの SHA256 チェックサムが載っているので、`Get-FileHash` で自分のファイルを確認できます。exe を実行したくない場合は zip を使ってください: `install.bat` は、実行前に読めるふつうの PowerShell スクリプト `install.ps1` を実行します。

### <a name="is-the-memory-aid-cheating"></a>記憶サポートはチートですか？

自分でも数えておけることしか表示しません: ゲームがショットガンに装填するときに告げる数から、目の前で撃たれたり排出されたりした弾を引き、使い捨て携帯や虫眼鏡で見た弾を加えたものです。だから使ってもリーダーボードの対象のままです。それを公平とみなすかどうかは、最終的には開発者とコミュニティが決めることです。確実を期したいならオフにしてください。

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>チートや MOD を使ったランがリーダーボードに載ったり、実績を解除したりすることはありますか？

ありません。ランの途中でチートや MOD がオンになったとたん、MOD はそのランのスコア送信をブロックし、ランが終わるまでゲームの Steam 実績が解除されないようにします。両方を安全にブロックできない場合、そのランではチートと MOD は無効のままです。[リーダーボードと実績](Using-the-mod-ja#leaderboard-and-achievements)を参照してください。

### <a name="whats-the-difference-between-cheats-and-mods"></a>チートと MOD の違いは何ですか？

**チート** はあなたを助けます: 弾の順番、ライフ、アイテム、ショットガン。**MOD** は両者のルールを変えます: ライフ、装填ごとの弾数とアイテム数、アイテムプール、装填中の弾を最後尾へ送るオリジナルアイテム、そしてゲームをずっと難しくする *ディーラーは全てを知る*。どちらもランのリーダーボード登録と実績を失います。[チートと MOD](Cheats-and-mods-ja)を参照してください。

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>チートモードとデュエルモードはどこへ行きましたか？

v1.6.0 から、*チートモード* はチート **弾の順番**(チートページ、情報タブ)、*デュエルモード* は MOD **ディーラーは全てを知る**(MOD ページ、ルールタブ)になりました。古い設定は引き継がれます。

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>虫眼鏡や使い捨て携帯が出なくなったのはなぜですか？

チート *弾の順番* があればすべての弾がすでに分かるので、この 2 つのアイテムは役に立ちません: もう引かなくなり、代わりにほかのアイテムが多く出ます。ディーラーは引き続き手に入れます。*ディーラーは全てを知る* のときは、逆にディーラーに同じことが起きます。それでも残したい場合は、アイテムプールで **オン** にしてください。[虫眼鏡と使い捨て携帯](Cheats-and-mods-ja#magnifying-glass-and-burner-phone)を参照してください。

### <a name="does-it-work-in-multiplayer"></a>マルチプレイで使えますか？

いいえ。マルチプレイではメニューとすべてのゲームプレイ機能がオフになり、F1 を押すと `MODメニューはマルチプレイでは無効` と表示されます。マルチプレイやオンライン用のチートが MOD に入ることはありません。シングルプレイで選んだグラフィック設定だけは有効のままです。自分の画面での描画方法を変えるだけだからです。

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>4K や 8K でゲームをもっと鮮明にできますか？

はい。メニューの [グラフィック](Graphics-ja) ページで、3D 解像度(720p から 4320p (8K)、またはネイティブ解像度)と、その上にスーパーサンプリングを設定できます。エンジン自体は画面解像度の 1 辺あたり 2 倍まで出せます: 1080p の画面で 4K、1440p の画面で 5K、4K の画面で 8K。ほかにも MSAA、FXAA、TAA、最大異方性 16x のテクスチャフィルター、くっきりした影、シャープ化、ゲームのレトロフィルターの切り替えがあります。すべてゲームのオリジナルの見た目から始まります。16K でレンダリングした作例: [エンジンにできること](Graphics-ja#what-the-engine-can-do)。

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>レンダリング上限の 2x と 4x-16x とは何ですか？

レンダリング上限は、3D 画像を画面より 1 辺あたりどれだけ大きくしてよいかです。**2x** はエンジンが自力でできる範囲で、どの PC でも安全です。**4x、8x、16x** はそれを超える MOD のベータです: ずっと鮮明ですが、非常に重くなります。3D 解像度とスーパーサンプリングの組み合わせが画面の 2 倍を超えるときだけ関係します。[レンダリング上限: 2x か 4x-16x か](Graphics-ja#render-limit-2x-or-4x-16x)を参照してください。

### <a name="can-it-go-even-higher-like-16k"></a>16K のように、もっと上げられますか？

はい、ベータとして: [グラフィック](Graphics-ja#beta-render-limit) ページのレンダリング上限 4x、8x、16x はエンジンの 2x を超え、15360×8640(16K)まで出せます。最上位のグラフィックカードを試すためのもので、非常に重い処理です。先に MSAA と TAA をオフにしてください: ベータでも使えますが、大量のビデオメモリが必要になり、足りなくなるとゲームが固まります。ベータがオンのままゲームが正常に終了しなかった場合、次の起動で自動的に 2x に戻ります。

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>グラフィックカードが対応していないのに、影のサイズを 262144 まで選べるのはなぜですか？

MOD は起動のたびに、カードがどれだけ大きなテクスチャを許すか(現行のカードで 16384 または 32768)を確認します。それより大きい値を選ぶと、その上限を使い、値の横に「(最大)」と表示するので、何も壊れません。大きい値は、いつかもっと大きなテクスチャを許すグラフィックカードのためのもので、そのときは MOD を更新しなくても使えます。各サイズに必要なビデオメモリについても [影の解像度の詳細](Graphics-ja#shadow-resolution-in-detail) を参照してください。
### <a name="can-i-make-the-game-brighter"></a>ゲームを明るくできますか？

はい。[グラフィック](Graphics-ja#screen) ページの画面タブにある **明るさ** で、3D シーンを明るく(最大 200 %)または暗く(最小 50 %)できます。メニューとテキストはそのままです。

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>フレームレートを制限したり、垂直同期をオフにしたりできますか？

はい、[グラフィック](Graphics-ja#screen) ページの画面タブで: **垂直同期**(オン、オフ、アダプティブ、高速)と、30 〜 240 の **FPS 上限** です。

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>弾の表示や FPS 表示を移動できますか？

はい。[グラフィック](Graphics-ja#screen) ページの画面タブで、**弾の表示** と **FPS 表示** を、それぞれ独立して好きな角や上下の中央に置けます。両方が同じ場所を使う場合、FPS 表示は弾の表示のすぐ上に並びます。メインメニューの **大きい表示** は、これまでどおり弾の表示を 2 倍にします。

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>アンビエントオクルージョンや視野角の設定がないのはなぜですか？

アンビエントオクルージョン(SSAO、SSIL)とスクリーンスペースリフレクションは、ゲームのシーンで試したところ、目に見える変化がありませんでした。視野角はゲームが毎フレーム自分で設定するので、MOD の設定はすぐに上書きされてしまいます。

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>16:10 やウルトラワイドの画面で使えますか？

はい。ほかのアスペクト比では、ゲームはつねに黒い帯付きの 16:9 の画像を表示し、MOD の解像度の値はその画像の高さを指します。[グラフィック](Graphics-ja#other-aspect-ratios)を参照してください。

### <a name="why-do-the-colors-look-stepped-color-banding"></a>色が段々に見える(カラーバンディング)のはなぜですか？

それはゲーム本来のレトロフィルターで、見た目の一部である減色処理です。[グラフィック](Graphics-ja#screen) ページ(画面タブ、レトロフィルター: オフ)でオフにできます。暗いグラデーションをさらに滑らかにするには、そのすぐ下の **デバンディング** もオンにしてください。

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>グラフィック設定はリーダーボードに影響しますか？

いいえ、実績にも影響しません。画面での描画方法を変えるだけです。

### <a name="which-game-versions-are-supported"></a>対応しているゲームのバージョンは？

**Windows 上の Buckshot Roulette V2.2.0(Steam)** で動作確認しています。ゲームの更新で動かなくなることがあります。その場合は MOD を削除する(セットアップ → **MODを削除**、または `uninstall.bat`)か、MOD の更新を待ってください。また、ぜひ[報告](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)してください。

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>ゲームがクラッシュしたり固まったりしました。原因を調べるには？

MOD メニューで **デバッグログ** をオンにして、そのままプレイを続けてください。MOD は自分の動作、FPS、カクつき、ゲームのエラー行を、ゲームフォルダーの `mods\buckshot_modmenu.log` に 1 行ずつ保存しながら書き込むので、クラッシュしても何も失われません。多くのセッションにわたって最大 128 MB まで残します。[デバッグログ](Troubleshooting-ja#the-debug-log)を参照してください。

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>MOD が動いていることと、自分のバージョンを確かめるには？

ゲームのメインメニューの左下を見てください。v1.5.0 から、MOD はゲームのバージョンのすぐ後ろに自分の行を追加します: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`。2 つ目の番号が MOD のバージョンです。セットアップも、起動するとインストール済みのバージョンを表示します。この行は自分の画面のテキストを変えるだけで、マルチプレイのロビーへの参加には影響しません。

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Linux、Steam Deck、Mac で使えますか？

未確認です。セットアップと `install.bat` には Windows が必要です。Proton 上で手動インストールを試したら、結果をぜひ [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a) で教えてください。

### <a name="how-do-i-change-the-language"></a>言語を変えるには？

ゲーム本来の設定で変えてください。MOD は自動で合わせます。ゲームの実行中でも同じです。この Wiki も同じ 16 言語で読めます: ページ上部の言語バーを使ってください。[翻訳](Translations-ja)を参照してください。

### <a name="can-i-use-another-key-than-f1"></a>F1 以外のキーを使えますか？

メニューからはまだできません。スクリプトの編集に抵抗がなければ、ゲームフォルダーの `mods\buckshot_modmenu.gd` の先頭近くにある `const MENU_KEY := KEY_F1` を変更してください(たとえば `KEY_F3` に。F2 はオリジナルアイテム *弾を最後尾へ* のキーです)。MOD をインストールし直したり、更新・修復したりすると、この変更は上書きされます。

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>設定はどこにあり、どうやってリセットしますか？

`%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg` にあります。ゲームを閉じてこのファイルを削除すると既定値に戻ります(記憶サポートだけオン、グラフィックはオリジナルどおり)。グラフィックだけなら、グラフィックページで **[ リセット ]** をクリックしてください。3 つのタブすべてがリセットされます。

### <a name="does-it-work-together-with-other-mods"></a>ほかの MOD と一緒に使えますか？

ほかの MOD も `override.cfg` を使う場合、両方が同じファイルに入っている必要があります。セットアップと `install.bat` は、既存の `override.cfg` を `override.cfg.bak` としてバックアップします。ほかの MOD の `[autoload]` の行を手で戻してください。[手動インストール](Installation-ja#manual-installation)を参照してください。

### <a name="what-does-it-cost"></a>料金はかかりますか？

かかりません。MOD は無料で、[MIT ライセンス](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE)のオープンソースです。

---

知りたいことが載っていませんか？[Q&A で質問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)してください。
