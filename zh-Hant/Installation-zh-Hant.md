<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · **繁體中文**
<!-- /languages -->

> [!NOTE]
> 本頁面藉助 AI 從英文翻譯而來，[英文版](Installation)為主要版本，如有出入以英文版為準。非常歡迎指正：[如何參與](Translations-zh-Hant#help-with-the-translations)。

> [!IMPORTANT]
> 請始終使用 [最新發行](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)。為了讓歷史記錄完整，所有舊版本仍保留在 GitHub 上，但它們的安裝程式存在已知的安全問題：請參閱 [舊版本的已知問題](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hant/SECURITY.md#known-problems-in-older-versions)。

## <a name="requirements"></a>你需要

- Buckshot Roulette，**Windows 上的 Steam 版**（已在 V2.2.0 上測試）。
- 你自己擁有這款遊戲。模組不包含任何遊戲檔案。

## <a name="install-with-the-setup-easiest"></a>用安裝程式安裝（最簡單）

1. 從 [最新發行](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下載 `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` 並執行。
2. 安裝程式會自己找到遊戲，即使它在其他 Steam 收藏庫中。如果顯示「未能自動找到 Buckshot Roulette。」，請點擊 **變更...**，然後選擇遊戲資料夾中的 `Buckshot Roulette.exe`。找到資料夾的方法：在 Steam 中右鍵點擊 Buckshot Roulette → **管理** → **瀏覽本機檔案**。
3. 點擊 **安裝**。顯示「完成！」後，點擊 **啟動遊戲**（或從 Steam 啟動）並按 **F1**。安裝程式可以直接關閉，不需要一直開著。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="安裝程式已找到遊戲，可以安裝">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="安裝完成後的安裝程式：啟動遊戲並按 F1">
</p>

現在遊戲主選單的左下角、遊戲版本後面會顯示 `- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`（帶有你安裝的模組版本）。

安裝程式會以你在遊戲中使用的語言開啟（如果還沒啟動過遊戲，則用 Windows 的語言）。右上角的地球按鈕可以在全部 16 種語言之間切換。

安裝程式也可以用鍵盤操作：**Tab** 在按鈕之間移動，**Enter** 執行主要操作，**Esc** 關閉視窗。

### <a name="windows-protected-your-pc"></a>「Windows 已保護您的電腦」

安裝程式沒有程式碼簽署，所以 Windows SmartScreen 第一次可能會阻止它。請點擊 **其他資訊**，然後點擊 **仍要執行**。你的瀏覽器也可能會詢問是否保留該檔案。

要確認檔案是真的，請把總和檢查碼與 [發行說明](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 中的 SHA256 進行比較：

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

安裝程式的原始碼是儲存庫中的 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)，文字在 [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs) 中。如果你不想執行 exe，請使用下面的 zip。

### <a name="no-write-access-to-the-game-folder"></a>「沒有遊戲資料夾的寫入權限。」

Steam 常常安裝在 `C:\Program Files (x86)`，那裡需要系統管理員權限。這時安裝程式會顯示 **以系統管理員身分執行** 按鈕：點擊它，並在 Windows 的確認視窗中同意。

## <a name="install-with-the-zip-installbat"></a>用 zip 安裝（install.bat）

1. 從 [最新發行](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下載 `buckshot-roulette-modmenu-vX.Y.Z.zip` 並解壓縮。
2. 按兩下 **`install.bat`**。它會自己找到 Steam 的安裝位置，即使遊戲在其他 Steam 收藏庫中。
3. 啟動遊戲並按 **F1**。

### <a name="installbat-cant-find-the-game"></a>install.bat 找不到遊戲

在 PowerShell 中執行安裝指令碼，並指定 `Buckshot Roulette.exe` 所在的資料夾：

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat 顯示「No write access to the game folder」

右鍵點擊 `install.bat` 並選擇 **以系統管理員身分執行**。

## <a name="what-the-installers-change"></a>安裝程式會改動什麼

安裝程式和 `install.bat` 做的事情完全相同：

| 位置 | 檔案 | 說明 |
|---|---|---|
| 遊戲資料夾 | `mods\buckshot_modmenu.gd` | 模組本身。 |
| 遊戲資料夾 | `override.cfg` | 告訴遊戲在啟動時載入模組。 |
| 遊戲資料夾 | `override.cfg.bak` | 僅當原來已經有 `override.cfg` 時：原始檔案，解除安裝時會恢復。 |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | 模組設定。變更選項時建立。 |

不會改動任何遊戲檔案，不會下載任何東西，也不會動電腦上的其他東西。為了安全，如果遊戲資料夾、`mods` 資料夾或其中某個檔案是連結（符號連結、連接點或硬式連結），兩者都會拒絕操作，並且在操作期間保持資料夾開啟，因此無法把寫入重定向到別處。

## <a name="update"></a>更新

下載並執行最新的安裝程式：它會顯示已安裝的版本，並提供 **更新至 X.Y.Z**。或者下載新的 zip，再次執行 `install.bat`。兩種方式都只會替換模組檔案，你的設定會保留。

## <a name="uninstall"></a>解除安裝

執行安裝程式，點擊 **移除模組**，然後點擊 **是，移除**。或者按兩下 zip 中的 **`uninstall.bat`**。兩者都會移除 `override.cfg`（僅當它是本模組寫入的），恢復備份的 `override.cfg`，並刪除模組檔案、模組設定和除錯日誌。

手動操作：關閉遊戲，刪除遊戲資料夾中的 `override.cfg` 和 `mods\buckshot_modmenu.gd`。

## <a name="manual-installation"></a>手動安裝

1. 在遊戲資料夾（`Buckshot Roulette.exe` 所在的位置）中建立 `mods` 資料夾，並把 `mods/buckshot_modmenu.gd` 複製進去。
2. 在 exe 旁邊建立檔案 `override.cfg`（不帶 BOM 的 UTF-8）。路徑必須是 **絕對路徑**，並使用正斜線 `/`：

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

如果已經有其他模組的 `override.cfg`，不要替換檔案，而是把 `BuckshotModMenu=...` 這一行加到它的 `[autoload]` 部分。

還是不行？請查看 [故障排除](Troubleshooting-zh-Hant)，或在 [Q&A 中提問](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
