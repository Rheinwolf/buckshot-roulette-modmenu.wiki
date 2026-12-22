<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · **日本語** · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> このページはAIの助けを借りて英語から翻訳されました。基準は[英語版](Troubleshooting)で、内容が異なる場合は英語版が優先されます。修正はいつでも歓迎です：[協力する方法](Translations-ja#help-with-the-translations)。

## <a name="is-the-mod-loaded"></a>MOD は読み込まれていますか？

ゲームのメインメニューの左下を見てください。MOD が読み込まれていると、ゲームのバージョンの後ろに MOD の行が続きます。たとえば `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` です(v1.5.0 から)。MOD のバージョンも分かります。この行がなければ、ゲームは MOD を読み込んでいません: [F1 を押しても何も起きない](#f1-does-nothing)を参照してください。

## <a name="checking-the-game-log"></a>ゲームのログを確認する

多くの問題は、ゲームのログで絞り込めます:

1. **ゲームを閉じます。** ログはゲームの終了時にはじめて最後まで書き込まれます。
2. `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` を開きます(パスをエクスプローラーのアドレスバーに貼り付けます)。
3. `[ModMenu]` を検索します。

`[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)` のような行があれば、MOD は動いています。`[ModMenu]` の行がまったくなければ、ゲームは MOD を読み込んでいません。グラフィック設定を変えた場合は、`[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` のような 2 行目にその内容が並びます。レンダリング上限ベータがオンのときは、`[ModMenu] graphics: beta render on` も表示されます。

> [!WARNING]
> ログには **Steam の名前と Steam ID** が含まれることがあります。どこかに貼るときは、`[ModMenu]` の行とエラーの行だけをコピーし、個人的な情報は消してください。

## <a name="the-debug-log"></a>デバッグログ

つかまえにくい問題(クラッシュ、フリーズ、カクつき、たまにしか起きないこと)には、MOD メニューで **デバッグログ** をオンにしてください。それ以降、MOD はゲームフォルダーの `mods\buckshot_modmenu.log` に書き込みます。もう一度オフにするまで、次のセッションでも続きます。各行にはタイムスタンプが付き、すぐに保存されるので、ゲームがクラッシュしたり固まったりしても何も失われません。

内容:

- 各セッションの前後の `=== start` と `=== end` の行。start だけで end がない場合は、ゲームがクラッシュしたか、固まったか、強制終了されたことを意味します。そのときは次のセッションが最初の数行でそう知らせます。
- あなたのシステム: Windows のバージョン、CPU、グラフィックカード、ドライバーのバージョン(Windows が数秒かかるため、ゲームの起動時にだけ読み取ります)、カードが許す最大のテクスチャ、画面とウィンドウのサイズ、そしてすべての MOD とグラフィックの設定。
- MOD の動作すべて(`[mod]`)、メニューとウィンドウ(`[ui]`)、そしてテーブルの全員がどのみち見ていること(`[game]`: 数の付いた新しい装填ごと、撃たれたり排出されたりした弾ごと)。隠された順番が出るのは、*弾の順番* か *ディーラーは全てを知る* がオンで、どのみちランが対象外になっているときだけです。
- 10 秒ごとの FPS、3D 解像度、ビデオメモリ、カクつき(`[perf]`)と、ゲームが 1 秒以上止まったすべての瞬間。
- 直前のゲームセッションの、ゲーム本来のログのエラー行(`[engine]`)。繰り返しは回数をまとめます。間に挟まったゲームの exe のほかの実行(たとえば MOD のテストやツール)は飛ばすので、それらのエラーがあなたのものとして出ることはありません。

ログは最大 128 MB まで残ります: 64 MB に達すると `buckshot_modmenu.log` が `buckshot_modmenu.old.log` になり(古いほうを置き換えます)、新しいファイルが始まります。Steam ID と Windows のユーザー名は伏せられるので、その一部を issue に貼っても大丈夫です。名前は、パスの中でフォルダー名になっている箇所ならどこでも `<user>` になります。`C:\Users` の外でも同じです(たとえば `D:\<user>\SteamLibrary`)。ゲームフォルダーに書き込めない場合、ログは設定の隣(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`)に置かれ、MOD がそのことを知らせます。

## <a name="f1-does-nothing"></a>F1 を押しても何も起きない

- メインメニューのゲームのバージョンの横に `MOD MENU LOADED` が出ていない場合、MOD はまったく読み込まれていません。下の項目が役に立ちます。
- MOD をインストールしたときにゲームが起動していたなら、**ゲームを再起動** してください。
- ゲームフォルダーに `override.cfg` と `mods\buckshot_modmenu.gd` があるか確認してください。なければ、セットアップ(そのときは **修復** を提案します)か `install.bat` をもう一度実行し、表示されるメッセージを読んでください。
- **ゲームを移動した**(別のドライブや Steam ライブラリへ)場合、`override.cfg` には MOD ファイルのフルパスが入っていて、古いフォルダーを指したままです。セットアップ(v1.8.0 からはこれに気づいて **修復** を提案します)か `install.bat` をもう一度実行してください。
- `override.cfg` はあるのに `BuckshotModMenu` が書かれていない場合、ほかの MOD やツールが置き換えています。セットアップか `install.bat` をもう一度実行するか、行を手で追加してください([手動インストール](Installation-ja#manual-installation))。
- [ゲームのログ](#checking-the-game-log)に `[ModMenu]` の行があるか確認してください。
- マルチプレイではメニューは意図的にオフです。そのとき F1 は `MODメニューはマルチプレイでは無効` と表示するだけです。

## <a name="windows-says-windows-protected-your-pc"></a>Windows に「WindowsによってPCが保護されました」と表示される

セットアップにはコード署名がないため、初回は SmartScreen が止めます。**詳細情報** をクリックし、次に **実行** をクリックしてください。ファイルが本物か確かめるには、SHA256 チェックサムをリリースノートと比べてください。[インストール](Installation-ja#windows-protected-your-pc)を参照。または、代わりに `install.bat` の入った zip を使ってください。

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>セットアップに「Buckshot Roulette が自動では見つかりませんでした。」と表示される

**変更...** をクリックし、ゲームフォルダー内の `Buckshot Roulette.exe` を選んでください。Steam では、ゲームを右クリックして **管理** → **ローカルファイルを閲覧** です。`install.bat` の場合はフォルダーを手で指定してください。[インストール](Installation-ja#installbat-cant-find-the-game)を参照。

## <a name="no-write-access-to-the-game-folder"></a>「ゲームフォルダーへの書き込み権限がありません。」

`C:\Program Files (x86)` にある Steam には管理者権限が必要です。セットアップでは **管理者として実行** をクリックしてください。zip の場合は `install.bat` を右クリックして **管理者として実行** を選んでください。

## <a name="the-installer-says--is-a-link"></a>インストーラーに「... はリンク」と表示される

ゲームフォルダー、その `mods` フォルダー、`override.cfg`、またはインストーラーが触れるほかのファイルが、シンボリックリンク、ジャンクション、ハードリンクになっています(たとえばゲームを別のドライブに移すツールが作ったもの)。リンクは PC のどこでも指せるため、安全のため、セットアップと `install.bat` はリンクを通して書き込むことはありません。リンクを本物のフォルダーやファイルに置き換えて(またはセットアップに本物のゲームフォルダーを指定して)、もう一度試してください。

ゲームフォルダーより *上* のフォルダーにあるリンクは問題ありません: その場合インストーラーは、ゲームフォルダーの本当のパスを `override.cfg` に書き込みます。

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>セットアップに「このセットアップより新しいバージョン ... がインストールされています。」と表示される

古いセットアップを起動しています。[最新リリース](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)から最新のものをダウンロードしてください。どうしても古いバージョンを使いたい場合は、**それでも ... をインストール** をクリックしてください。設定はそのまま残ります。

## <a name="the-setup-is-in-the-wrong-language"></a>セットアップの言語が違う

セットアップは、ゲームで設定した言語で開きます。ゲームをまだ起動していない場合は Windows の言語です。ウィンドウ右上の地球儀ボタンをクリックすると、別の言語を選べます。セットアップは選択を記憶せず、ゲームにも何も変更を加えません。

## <a name="the-shell-display-doesnt-show-up"></a>弾の表示が出ない

表示が出るのは **シングルプレイの対戦中** だけです。リーダーボードの行はつねに表示されます。弾の数と弾の列は、記憶サポートか *弾の順番* がオンのときだけ表示され、そのときは対戦中ずっと残ります(2 回の装填の間は `実弾 0 空包 0`)。F1 でメニューを開いて、オプションを確認してください。

移動していなければ左上にあります: [グラフィック](Graphics-ja#screen) ページの画面タブにある **弾の表示** を確認してください。

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>使い捨て携帯や虫眼鏡で見た弾が灰色のまま

MOD は、携帯はゲームが表示するテキストで、虫眼鏡はプレイヤーのアニメーションで見分けます。ゲームの更新でどちらも変わることがあります。[ゲームのログ](#checking-the-game-log)を確認してください: `[ModMenu] single-player detected (... phone/magnifier tracking: true)` の行は MOD が両方を見つけたことを意味し、弾が明かされるたびに `[ModMenu] burner phone showed shell 4` や `[ModMenu] magnifier showed shell 1` のような行が追加されます。`false` と出ている場合や、明かされたときの行がない場合は、ゲームのバージョンと言語を添えて[報告](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)してください。

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>チートをオフにしたのに、リーダーボードの行が「対象外」のまま

仕様です。ランの途中でチートか MOD が一度でもオンになると、オフに戻してもそのランは記録されたままです: リーダーボードなし、実績なし。次のランはまっさらな状態で始まります。

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>虫眼鏡や使い捨て携帯が出なくなった

チート *弾の順番* がオンの間は仕様です: どのみちすべての弾が分かっているからです。[虫眼鏡と使い捨て携帯](Cheats-and-mods-ja#magnifying-glass-and-burner-phone)を参照してください。

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>[ 使う ] ボタンに「自分のターンのみ」や「今は使えない」と表示される

**ライフ全回復**、**ディーラーをライフ 1 に**、**装填中の弾を反転** は、シングルプレイの対戦中、自分のターンで、することがあるときにだけ使えます(たとえばライフが満タンのときや、ディーラーのライフが残り 1 のときは使えません)。

## <a name="cheats-inactive-no-leaderboard-protection"></a>「チート無効（リーダーボード保護なし）」

弾の表示では `チート停止：リーダーボード保護なし` と表示されます。MOD がスコア送信や Steam 実績を安全にブロックする方法を見つけられませんでした。たとえばゲームの更新で何かが変わった場合です。両方を守るため、そのランではチートと MOD は無効のままです。記憶サポートは引き続き使えます。ゲームのバージョンを添えて[報告](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)してください。

## <a name="the-game-looks-different"></a>ゲームの見た目が違う

[グラフィック](Graphics-ja) ページで何かが変更されています。F1 でメニューを開くと、**グラフィック** の行に `オリジナル` ではなく `カスタム` と表示されます。開いてみてください: タブ名の横の星印(\*)で、どのタブの設定が変わっているか分かります。**[ リセット ]** をクリックすると、すべてのタブがゲームのオリジナルの見た目に戻ります。

暗すぎる、または明るすぎる？画面タブの **明るさ** を確認してください。100 % がオリジナルです。

v0.9.9 〜 v1.0.5 で **くっきりグラフィック** を使っていた場合、MOD はそれを 3D 解像度 **ネイティブ** として引き継いでいます。

## <a name="the-game-runs-slowly-or-stutters"></a>ゲームが重い、カクつく

グラフィック設定を上げるほどパフォーマンスを消費します。ゲーム自体も、部屋によってはすでに重めです。

1. グラフィックページで **FPS 表示** をオンにして、フレームレートを確認します。
2. **レンダリング上限** が 2x より上なら、まず 2x に戻します。ベータは非常に重い処理です。
3. 次に **3D 解像度** を下げ(たとえば FSR 1.0 付きの 720p か 1080p)、次に **MSAA** を下げます。
4. 詳細タブで、**影の解像度** を 4096 に、**影のフィルター** を低に戻します。
5. FXAA とシャープ化はほとんど負荷がかからず、それでもエッジをきれいに見せます。
6. 画面タブの **FPS 上限** がオフか、望むフレームレートより上になっているか確認します。
7. **[ リセット ]** で、ゲーム本来のパフォーマンスに戻ります。

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>画面が裂ける、またはフレームレートが 60 から上がらない

どちらも [グラフィック](Graphics-ja#screen) ページの画面タブにある **垂直同期** と **FPS 上限** の設定によるものです。

- **ティアリング**(カメラが動くときに画面が水平に裂ける): 垂直同期を **オン** に、またはグラフィックドライバーが対応していれば **高速** にしてください。
- **フレームレートがモニターのリフレッシュレート(たとえば 60)で止まる**: オリジナルと同じ、垂直同期 **オン** の状態です。FPS を上げたいときは **オフ** か **高速** にしてください。それより低い値で止まる場合は、**FPS 上限** を確認してください。
- グラフィックドライバーが対応していない場合、**高速** は **オン** と同じ動作になります。

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>グラフィック設定を変えたらゲームが固まった

ビデオメモリが足りなくなった可能性が高いです。たいていは [レンダリング上限ベータ](Graphics-ja#beta-render-limit)(4x、8x、16x)と MSAA や TAA の組み合わせです。ゲームはこれを検知できず、応答しなくなります。

1. **Ctrl+Alt+Del** を押し、**タスク マネージャー** を開いて、そこで Buckshot Roulette を終了します。
2. ゲームをもう一度起動します。ベータがオンだった場合、MOD は自動でレンダリング上限を 2x に戻し、`レンダリング上限を2Xに戻しました：前回のゲームが正常に終了しませんでした` と表示します。ほかの設定はすべてそのままです。
3. もう一度ベータを試す前に、**MSAA と TAA をオフ** にし、まずは低めの 3D 解像度か 4x から試してください。

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>「レンダリング上限を2Xに戻しました：前回のゲームが正常に終了しませんでした」

レンダリング上限ベータがオンのまま、ゲームが閉じられたかクラッシュしたため、MOD が安全のために 2x に戻しました。ほかはすべて設定したままです。ベータは [グラフィック](Graphics-ja) ページでもう一度オンにできます。何度も起きる場合は、[上の項目](#the-game-froze-after-i-changed-a-graphics-setting)を参照してください。

## <a name="the-mod-shows-the-wrong-language"></a>MOD の言語が違う

MOD は、ゲーム本来の設定で選んだ言語を使います。そこで変えれば、MOD はすぐに合わせます。あなたの言語の文章がおかしい場合は、[翻訳](Translations-ja)を参照してください。

## <a name="the-mod-stopped-working-after-a-game-update"></a>ゲームの更新後に MOD が動かなくなった

MOD なしで遊ぶには MOD を削除し(セットアップ → **MODを削除**、または `uninstall.bat`)、新しいゲームのバージョンを添えて [issue を作成](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)してください。

---

それでも解決しませんか？MOD のバージョン、ゲームのバージョン、ログの `[ModMenu]` の行を添えて、[Q&A で質問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)してください。
