<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · **繁體中文**
<!-- /languages -->

> [!NOTE]
> 本頁面藉助 AI 從英文翻譯而來，[英文版](FAQ)為主要版本，如有出入以英文版為準。非常歡迎指正：[如何參與](Translations-zh-Hant#help-with-the-translations)。

### <a name="is-this-an-official-mod"></a>這是官方模組嗎？

不是。這是一個業餘做模組的人製作的粉絲模組。它與 Mike Klubnika 或 CRITICAL REFLEX 沒有關係，也沒有得到他們的認可。

### <a name="does-it-change-game-files"></a>它會改動遊戲檔案嗎？

不會。安裝程式（或 `install.bat`）只會在遊戲資料夾中加入 `override.cfg` 和 `mods\buckshot_modmenu.gd`。遊戲啟動時讀取 `override.cfg`，並一起載入模組。請參閱 [安裝](Installation-zh-Hant#what-the-installers-change)。

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>安裝程式 exe 安全嗎？Windows 會警告我。

出現警告（「Windows 已保護您的電腦」）是因為 exe 沒有程式碼簽署：簽署憑證每年都要花錢，而免費的業餘模組沒有這筆預算。請點擊 **其他資訊**，然後點擊 **仍要執行**。安裝程式只寫入上面這兩個檔案，不下載任何東西，也不改動其他任何東西。原始碼是 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)，發行說明中列出了每個下載檔案的 SHA256 總和檢查碼，你可以用 `Get-FileHash` 檢查自己的檔案。如果你不想執行 exe，請使用 zip：`install.bat` 會執行一個普通的 PowerShell 指令碼 `install.ps1`，你可以在執行前閱讀它。

### <a name="is-the-memory-aid-cheating"></a>記憶輔助算作弊嗎？

它只顯示你自己也能數出來的東西：遊戲給霰彈槍裝彈時報出的數字，減去你親眼看到被射出或退出的子彈，加上你用拋棄式手機或放大鏡看到的子彈。所以開啟它，排行榜仍然開放。這是否公平，最終由開發者和社群決定。如果你想穩妥一點，就把它關掉。

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>用了作弊或模組的一局能上排行榜或解鎖成就嗎？

不能。一局中途只要開啟了作弊或模組，模組就會阻止這一局的分數提交，並在這一局結束前不讓遊戲解鎖 Steam 成就。如果兩者都無法安全阻止，作弊和模組在這一局中保持無效。請參閱 [排行榜和成就](Using-the-mod-zh-Hant#leaderboard-and-achievements)。

### <a name="whats-the-difference-between-cheats-and-mods"></a>作弊和模組有什麼區別？

**作弊** 幫助你：子彈順序、生命、道具、霰彈槍。**模組** 改變雙方的規則：生命、每次裝彈的子彈數和道具數、道具池、把膛內子彈移到最後的自製道具，以及讓遊戲難得多的 *莊家全知*。兩者都會讓這一局失去排行榜和成就。請參閱 [作弊與模組](Cheats-and-mods-zh-Hant)。

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>作弊模式和決鬥模式去哪了？

從 v1.6.0 起，*作弊模式* 變成了作弊 **子彈順序**（作弊頁面，情報分頁），*決鬥模式* 變成了模組 **莊家全知**（模組頁面，規則分頁）。舊設定會被沿用。

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>為什麼我再也抽不到放大鏡或拋棄式手機了？

開啟作弊 *子彈順序* 後，你已經知道每一發子彈，所以這兩種道具毫無用處：你不會再抽到它們，其他道具會更常出現。莊家仍然會拿到它們。開啟 *莊家全知* 時，莊家會遇到同樣的情況。如果你仍想保留它們，請在道具池中把它們設為 **開**。請參閱 [放大鏡和拋棄式手機](Cheats-and-mods-zh-Hant#magnifying-glass-and-burner-phone)。

### <a name="does-it-work-in-multiplayer"></a>它能在多人模式中使用嗎？

不能。在多人模式中，選單和所有玩法功能都會關閉，按 F1 會顯示 `多人模式下模組選單已關閉`。模組永遠不會加入多人或線上作弊。只有你在單人模式中選的畫面設定保持開啟，因為它們只改變遊戲在你自己螢幕上的繪製方式。

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>能讓遊戲以 4K 或 8K 更清晰嗎？

能。在選單的 [畫面](Graphics-zh-Hant) 頁面中，你可以設定 3D 解析度（從 720p 到 4320p (8K)，或原生解析度），還可以在此基礎上加超取樣。引擎本身最多能達到螢幕解析度每條邊的兩倍：1080p 螢幕上為 4K，1440p 螢幕上為 5K，4K 螢幕上為 8K。此外還有 MSAA、FXAA、TAA、最高各向異性 16x 的材質過濾、更清晰的陰影、銳化，以及開關遊戲的復古濾鏡。一切都從遊戲的原版樣子開始。以 16K 渲染的範例：[引擎能做到什麼](Graphics-zh-Hant#what-the-engine-can-do)。

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>渲染上限 2x 和 4x-16x 是什麼？

渲染上限是 3D 畫面每條邊最多可以比螢幕大多少。**2x** 是引擎自己能做到的，在任何電腦上都安全。**4x、8x 和 16x** 是模組超過它的測試版：清晰得多，但極其吃效能。只有當 3D 解析度和超取樣合起來超過螢幕的兩倍時才有意義。請參閱 [渲染上限：2x 還是 4x-16x？](Graphics-zh-Hant#render-limit-2x-or-4x-16x)。

### <a name="can-it-go-even-higher-like-16k"></a>能更高嗎，比如 16K？

能，作為測試版：[畫面](Graphics-zh-Hant#beta-render-limit) 頁面中的渲染上限 4x、8x 和 16x 超過了引擎的 2x，最高可達 15360×8640（16K）。它用來測試頂級顯示卡，極其吃效能。請先關閉 MSAA 和 TAA：它們在測試版中也能用，但需要大量顯示記憶體，顯示記憶體耗盡時遊戲會當住。如果測試版開啟時遊戲沒有正常結束，下次啟動時會自動恢復為 2x。

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>我的顯示卡不支援，為什麼陰影尺寸能選到 262144？

模組每次啟動時都會檢查你的顯示卡允許多大的材質（目前顯示卡上為 16384 或 32768）。如果你選了更大的值，它會使用這個上限，並在數值旁顯示「（最大）」，所以什麼都不會壞。更大的值是為將來允許更大材質的顯示卡準備的，到時無需更新模組就能用。每個尺寸需要多少顯示記憶體，也請參閱 [陰影解析度詳解](Graphics-zh-Hant#shadow-resolution-in-detail)。
### <a name="can-i-make-the-game-brighter"></a>能把遊戲調亮嗎？

能。[畫面](Graphics-zh-Hant#screen) 頁面顯示分頁中的 **亮度** 可以讓 3D 場景更亮（最高 200 %）或更暗（最低 50 %）。選單和文字保持不變。

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>能限制幀率或關閉垂直同步嗎？

能，在 [畫面](Graphics-zh-Hant#screen) 頁面的顯示分頁中：**垂直同步**（開、關、自適應、快速）和 30 到 240 的 **FPS 上限**。

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>能移動子彈顯示或 FPS 顯示嗎？

能。在 [畫面](Graphics-zh-Hant#screen) 頁面的顯示分頁中，**子彈顯示** 和 **FPS 顯示** 都可以各自放到任意角落或上下置中位置。如果兩者用了同一個位置，FPS 顯示會放在子彈顯示正上方。主頁面的 **放大顯示** 仍然會把子彈顯示放大到兩倍。

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>為什麼沒有環境光遮蔽或視野設定？

環境光遮蔽（SSAO、SSIL）和螢幕空間反射在遊戲的場景中測試過，看不出任何變化。視野由遊戲每一幀自己設定，所以模組的設定會立刻被覆蓋。

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>能在 16:10 或超寬螢幕上使用嗎？

能。在其他長寬比下，遊戲始終顯示帶黑邊的 16:9 畫面，模組的解析度數值指的是這個畫面的高度。請參閱 [畫面](Graphics-zh-Hant#other-aspect-ratios)。

### <a name="why-do-the-colors-look-stepped-color-banding"></a>為什麼顏色看起來一階一階的（色帶）？

那是遊戲自己的復古濾鏡，一種屬於遊戲外觀的減色效果。你可以在 [畫面](Graphics-zh-Hant#screen) 頁面關閉它（顯示分頁，復古濾鏡：關）。想讓暗部漸變更平滑，再開啟它正下方的 **去色帶**。

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>畫面設定會影響排行榜嗎？

不會，也不會影響成就。它們只改變畫面的繪製方式。

### <a name="which-game-versions-are-supported"></a>支援哪個遊戲版本？

已在 **Windows 上的 Buckshot Roulette V2.2.0（Steam）** 上測試。遊戲更新可能會讓它失效。那時請移除模組（安裝程式 → **移除模組**，或 `uninstall.bat`）或等待模組更新，並請 [告訴我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>遊戲當機或當住了。怎麼找出原因？

在模組選單中開啟 **除錯日誌**，然後繼續遊戲。模組會把自己的動作、FPS、卡頓和遊戲的錯誤行逐行寫入遊戲資料夾中的 `mods\buckshot_modmenu.log`，並立即儲存，所以即使遊戲當機也不會遺失任何內容。它會在多次工作階段中保留最多 128 MB。請參閱 [除錯日誌](Troubleshooting-zh-Hant#the-debug-log)。

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>怎麼確認模組在執行，以及我的版本是多少？

看遊戲主選單的左下角。從 v1.5.0 起，模組會緊跟在遊戲版本後面加上自己的一行：`V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`。第二個編號就是模組版本。安裝程式啟動時也會顯示已安裝的版本。這一行只改變你自己螢幕上的文字，不影響加入多人大廳。

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>能在 Linux、Steam Deck 或 Mac 上使用嗎？

沒有測試過。安裝程式和 `install.bat` 需要 Windows。如果你在 Proton 上試過手動安裝，歡迎在 [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a) 中分享結果。

### <a name="how-do-i-change-the-language"></a>怎麼變更語言？

在遊戲自己的設定中變更。模組會自動跟隨，即使在遊戲執行時也一樣。本 Wiki 也提供同樣的 16 種語言：使用頁面頂部的語言欄。請參閱 [翻譯](Translations-zh-Hant)。

### <a name="can-i-use-another-key-than-f1"></a>能用 F1 以外的鍵嗎？

選單裡還不行。如果你不介意改指令碼，請修改遊戲資料夾中 `mods\buckshot_modmenu.gd` 開頭附近的 `const MENU_KEY := KEY_F1`（例如改成 `KEY_F3`；F2 是自製道具 *子彈移到最後* 的按鍵）。重新安裝、更新或修復模組時，這個修改會被覆蓋。

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>設定儲存在哪裡，怎麼重設？

在 `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`。關閉遊戲並刪除這個檔案，就會恢復預設值（只開啟記憶輔助，畫面為原版）。如果只想重設畫面，在畫面頁面點擊 **[ 重設 ]** 即可，三個分頁都會被重設。

### <a name="does-it-work-together-with-other-mods"></a>能和其他模組一起用嗎？

如果其他模組也使用 `override.cfg`，兩者都必須寫在同一個檔案裡。安裝程式和 `install.bat` 會把已有的 `override.cfg` 備份為 `override.cfg.bak`。請手動把其他模組的 `[autoload]` 行加回去。請參閱 [手動安裝](Installation-zh-Hant#manual-installation)。

### <a name="what-does-it-cost"></a>要花錢嗎？

不要。模組是免費的，並以 [MIT 授權](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE) 開源。

---

沒有找到你的問題？請在 [Q&A 中提問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
