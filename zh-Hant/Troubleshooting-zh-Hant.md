<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · **繁體中文**
<!-- /languages -->

> [!NOTE]
> 本頁面藉助 AI 從英文翻譯而來，[英文版](Troubleshooting)為主要版本，如有出入以英文版為準。非常歡迎指正：[如何參與](Translations-zh-Hant#help-with-the-translations)。

## <a name="is-the-mod-loaded"></a>模組載入了嗎？

看遊戲主選單的左下角。模組載入後，遊戲版本後面會跟著模組的一行，例如 `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`（從 v1.5.0 起）。這樣你也能看到模組版本。如果沒有這一行，說明遊戲沒有載入模組：請參閱 [按 F1 沒有反應](#f1-does-nothing)。

## <a name="checking-the-game-log"></a>檢查遊戲日誌

很多問題都可以用遊戲日誌縮小範圍：

1. **關閉遊戲。** 遊戲退出時日誌才會完整寫入。
2. 開啟 `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log`（把路徑貼到檔案總管的位址列）。
3. 搜尋 `[ModMenu]`。

如果有 `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)` 這樣的行，說明模組在執行。如果一行 `[ModMenu]` 都沒有，說明遊戲沒有載入模組。如果你改過畫面設定，第二行 `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` 會列出它們。開啟渲染上限測試版時，還會出現 `[ModMenu] graphics: beta render on`。

> [!WARNING]
> 日誌中可能包含你的 **Steam 名稱和 Steam ID**。貼到別處時，只複製 `[ModMenu]` 行和錯誤行，並刪除個人資訊。

## <a name="the-debug-log"></a>除錯日誌

對於難以捕捉的問題（當機、當住、卡頓、偶爾才發生的事），請在模組選單中開啟 **除錯日誌**。從那時起，模組會寫入遊戲資料夾中的 `mods\buckshot_modmenu.log`，在你再次關閉它之前，之後的工作階段也會繼續寫入。每一行都帶有時間戳記並立即儲存，所以即使遊戲當機或當住也不會遺失任何內容。

內容包括：

- 每次工作階段前後的 `=== start` 和 `=== end` 行。只有 start 沒有 end 表示遊戲當機、當住或被強制結束；下一次工作階段會在最開始的幾行中提示這一點。
- 你的系統：Windows 版本、CPU、顯示卡、驅動程式版本（因為 Windows 需要幾秒鐘，只在遊戲啟動時讀取）、顯示卡允許的最大材質、螢幕和視窗尺寸，以及所有模組和畫面設定。
- 模組做的每件事（`[mod]`）、選單和視窗（`[ui]`），以及桌邊每個人本來就能看到的內容（`[game]`：每次帶數字的新裝彈、每發被射出或退出的子彈）。隱藏的順序只會在 *子彈順序* 或 *莊家全知* 開啟、這一局反正不計入時出現。
- 每 10 秒的 FPS、3D 解析度、顯示記憶體和卡頓（`[perf]`），以及遊戲停頓超過 1 秒的每個時刻。
- 上一次遊戲工作階段中，遊戲自己日誌裡的錯誤行（`[engine]`）。重複的行會合併計數。中間夾著的遊戲 exe 的其他執行（例如模組測試或工具）會被跳過，所以它們的錯誤不會顯示成你的。

日誌最多保留 128 MB：達到 64 MB 時，`buckshot_modmenu.log` 會變成 `buckshot_modmenu.old.log`（替換更舊的那個），然後開始一個新檔案。Steam ID 和 Windows 使用者名稱會被隱去，所以可以把其中一部分貼到 issue 裡。只要使用者名稱在路徑中作為資料夾名出現，就會變成 `<user>`，在 `C:\Users` 之外也一樣（例如 `D:\<user>\SteamLibrary`）。如果遊戲資料夾無法寫入，日誌會放在設定旁邊（`%APPDATA%\Godot\app_userdata\Buckshot Roulette`），模組會告訴你這一點。

## <a name="f1-does-nothing"></a>按 F1 沒有反應

- 如果主選單的遊戲版本旁沒有 `MOD MENU LOADED`，說明模組根本沒有載入。下面幾點會有幫助。
- 如果安裝模組時遊戲正在執行，請 **重新啟動遊戲**。
- 檢查遊戲資料夾中是否有 `override.cfg` 和 `mods\buckshot_modmenu.gd`。如果沒有，請重新執行安裝程式（它會提供 **修復**）或 `install.bat`，並閱讀它顯示的資訊。
- **移動過遊戲**（到另一個磁碟或 Steam 庫）時，`override.cfg` 保存著模組檔案的完整路徑，仍然指向舊資料夾。請重新執行安裝程式（從 v1.8.0 起它會發現這一點並提供 **修復**）或 `install.bat`。
- 如果有 `override.cfg`，但裡面沒有 `BuckshotModMenu`，說明其他模組或工具替換了它。請重新執行安裝程式或 `install.bat`，或者手動加入這一行（[手動安裝](Installation-zh-Hant#manual-installation)）。
- 檢查 [遊戲日誌](#checking-the-game-log) 中是否有 `[ModMenu]` 行。
- 在多人模式中，選單是故意關閉的；這時 F1 只會顯示 `多人模式下模組選單已關閉`。

## <a name="windows-says-windows-protected-your-pc"></a>Windows 顯示「Windows 已保護您的電腦」

安裝程式沒有程式碼簽署，所以第一次 SmartScreen 會阻止它。請點擊 **其他資訊**，然後點擊 **仍要執行**。要確認檔案是真的，請把 SHA256 總和檢查碼與發行說明進行比較。請參閱 [安裝](Installation-zh-Hant#windows-protected-your-pc)。或者改用帶有 `install.bat` 的 zip。

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>安裝程式顯示「未能自動找到 Buckshot Roulette。」

點擊 **變更...**，然後選擇遊戲資料夾中的 `Buckshot Roulette.exe`。在 Steam 中：右鍵點擊遊戲 → **管理** → **瀏覽本機檔案**。如果用的是 `install.bat`，請手動指定資料夾。請參閱 [安裝](Installation-zh-Hant#installbat-cant-find-the-game)。

## <a name="no-write-access-to-the-game-folder"></a>「沒有遊戲資料夾的寫入權限。」

位於 `C:\Program Files (x86)` 的 Steam 需要系統管理員權限。在安裝程式中點擊 **以系統管理員身分執行**。如果用的是 zip，請右鍵點擊 `install.bat` 並選擇 **以系統管理員身分執行**。

## <a name="the-installer-says--is-a-link"></a>安裝程式顯示「... 是一個連結」

遊戲資料夾、其中的 `mods` 資料夾、`override.cfg` 或安裝程式要處理的其他檔案是符號連結、連接點或硬式連結（例如由把遊戲移到其他磁碟機的工具建立）。連結可以指向電腦上的任何地方，所以為了安全，安裝程式和 `install.bat` 從不透過連結寫入。請把連結換成真正的資料夾或檔案（或者讓安裝程式指向真正的遊戲資料夾），然後重試。

遊戲資料夾 *上層* 資料夾中的連結沒有問題：這時安裝程式會把遊戲資料夾的真實路徑寫入 `override.cfg`。

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>安裝程式顯示「已安裝 ... 版本，比此安裝程式更新。」

你執行的是舊的安裝程式。請從 [最新發行](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下載最新的。如果你確實想要舊版本，請點擊 **仍然安裝 ...**。你的設定會保留。

## <a name="the-setup-is-in-the-wrong-language"></a>安裝程式的語言不對

安裝程式會以你在遊戲中設定的語言開啟；如果還沒啟動過遊戲，則用 Windows 的語言。點擊視窗右上角的地球按鈕可以選擇其他語言。安裝程式不會記住你的選擇，也不會改動遊戲中的任何東西。

## <a name="the-shell-display-doesnt-show-up"></a>子彈顯示沒有出現

顯示只在 **單人對局中** 出現。排行榜那一行始終顯示；子彈數和子彈行只在記憶輔助或 *子彈順序* 開啟時顯示，並會在整個對局中保留（兩次裝彈之間為 `實彈 0 空包彈 0`）。按 F1 開啟選單檢查選項。

如果你沒有移動過它，它在左上角：請檢查 [畫面](Graphics-zh-Hant#screen) 頁面顯示分頁中的 **子彈顯示**。

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>用拋棄式手機或放大鏡看到的子彈仍是灰色

模組透過遊戲顯示的文字識別拋棄式手機，透過玩家的動畫識別放大鏡。遊戲更新可能會改變這兩者。請檢查 [遊戲日誌](#checking-the-game-log)：`[ModMenu] single-player detected (... phone/magnifier tracking: true)` 這一行表示模組找到了兩者，每次揭示子彈時都會加上 `[ModMenu] burner phone showed shell 4` 或 `[ModMenu] magnifier showed shell 1` 這樣的行。如果顯示的是 `false`，或者揭示時沒有對應的行，請附上遊戲版本和語言 [告訴我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>我關掉了作弊，排行榜那一行卻仍顯示「否」

這是設計如此。一局中途只要作弊或模組開啟過一次，即使再關掉，這一局也會保持標記：不計入排行榜，沒有成就。下一局會重新開始。

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>我再也抽不到放大鏡或拋棄式手機了

在作弊 *子彈順序* 開啟期間這是設計如此：你反正已經知道每一發子彈。請參閱 [放大鏡和拋棄式手機](Cheats-and-mods-zh-Hant#magnifying-glass-and-burner-phone)。

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>[ 使用 ] 按鈕顯示「僅在你的回合」或「現在不可用」

**回滿生命**、**莊家剩 1 條命** 和 **反轉膛內子彈** 只在單人對局中、輪到你、並且有事可做時才有效（例如你的生命已滿，或莊家已經只剩 1 條命時就不行）。

## <a name="cheats-inactive-no-leaderboard-protection"></a>「作弊無效（缺少排行榜保護）」

在子彈顯示中顯示為 `作弊已關閉：缺少排行榜保護`。模組沒有找到安全阻止分數提交或 Steam 成就的方法，例如遊戲更新改變了某些東西。為了保護兩者，作弊和模組在這一局中保持無效。記憶輔助仍然有效。請附上遊戲版本 [告訴我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

## <a name="the-game-looks-different"></a>遊戲看起來不一樣了

[畫面](Graphics-zh-Hant) 頁面中有設定被改過。按 F1 開啟選單，**畫面** 一行會顯示 `自訂` 而不是 `原版`。開啟它看看：分頁名旁的星號（\*）會告訴你哪個分頁的設定被改過。點擊 **[ 重設 ]** 會把所有分頁恢復為遊戲的原版樣子。

太暗或太亮？檢查顯示分頁中的 **亮度**。100 % 是原版。

如果你在 v0.9.9 到 v1.0.5 中用過 **清晰畫面**，模組已把它轉為 3D 解析度 **原生**。

## <a name="the-game-runs-slowly-or-stutters"></a>遊戲執行緩慢或卡頓

畫面設定越高越吃效能，而遊戲本身在某些房間裡就已經很吃效能。

1. 在畫面頁面開啟 **FPS 顯示**，查看幀率。
2. 如果 **渲染上限** 高於 2x，先把它調回 2x。測試版極其吃效能。
3. 然後降低 **3D 解析度**（例如 720p 或 1080p 配合 FSR 1.0），再降低 **MSAA**。
4. 在細節分頁中，把 **陰影解析度** 調回 4096，**陰影過濾** 調回低。
5. FXAA 和銳化幾乎不消耗效能，同時仍能讓邊緣看起來乾淨。
6. 檢查顯示分頁中的 **FPS 上限** 是否為關，或高於你想要的幀率。
7. **[ 重設 ]** 會回到遊戲原本的效能。

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>畫面撕裂，或幀率停在 60

兩者都來自 [畫面](Graphics-zh-Hant#screen) 頁面顯示分頁中的 **垂直同步** 和 **FPS 上限** 設定。

- **撕裂**（攝影機移動時畫面橫向裂開）：把垂直同步設為 **開**，或者在顯示卡驅動程式支援時設為 **快速**。
- **幀率停在顯示器更新率（例如 60）**：這是和原版一樣的垂直同步 **開**。想要更高的 FPS，請設為 **關** 或 **快速**。如果停在更低的值，請檢查 **FPS 上限**。
- 如果顯示卡驅動程式不支援，**快速** 的效果和 **開** 一樣。

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>改了畫面設定後遊戲當住了

很可能是顯示記憶體耗盡了，通常是 [測試版渲染上限](Graphics-zh-Hant#beta-render-limit)（4x、8x、16x）與 MSAA 或 TAA 一起使用。遊戲無法捕獲這種情況，會停止回應。

1. 按 **Ctrl+Alt+Del**，開啟 **工作管理員**，在那裡結束 Buckshot Roulette。
2. 重新啟動遊戲。如果測試版是開啟的，模組會自動把渲染上限調回 2x，並顯示 `渲染上限已恢復為2X：上次遊戲未正常結束`。其他設定都保持不變。
3. 再次嘗試測試版之前，請 **關閉 MSAA 和 TAA**，並從較低的 3D 解析度或 4x 開始。

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>「渲染上限已恢復為2X：上次遊戲未正常結束」

渲染上限測試版開啟時，遊戲被關閉或當機了，所以模組為了安全把它調回了 2x。其他一切都保持你的設定。你可以在 [畫面](Graphics-zh-Hant) 頁面中再次開啟測試版。如果反覆出現，請參閱 [上面的條目](#the-game-froze-after-i-changed-a-graphics-setting)。

## <a name="the-mod-shows-the-wrong-language"></a>模組的語言不對

模組使用你在遊戲自己的設定中選擇的語言。在那裡變更，模組會立即跟隨。如果你的語言中的文字有問題，請參閱 [翻譯](Translations-zh-Hant)。

## <a name="the-mod-stopped-working-after-a-game-update"></a>遊戲更新後模組不能用了

想不帶模組遊玩，請移除模組（安裝程式 → **移除模組**，或 `uninstall.bat`），並附上新的遊戲版本 [提交 issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

---

還是沒有解決？請附上模組版本、遊戲版本和日誌中的 `[ModMenu]` 行，在 [Q&A 中提問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
