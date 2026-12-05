<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · **繁體中文**
<!-- /languages -->

> [!NOTE]
> 本頁面藉助 AI 從英文翻譯而來，[英文版](Translations)為主要版本，如有出入以英文版為準。非常歡迎指正：[如何參與](Translations-zh-Hant#help-with-the-translations)。

模組會自動跟隨 **遊戲自己的語言設定**，即使在遊戲執行時變更也一樣。無需任何設定。

## <a name="supported-languages"></a>支援的語言

| 語言 | 遊戲中的代碼 |
|---|---|
| 英語 | `EN` |
| 愛沙尼亞語 | `EE` |
| 俄語 | `RU` |
| 西班牙語（拉丁美洲） | `ES LATAM` |
| 西班牙語（西班牙） | `ES` |
| 法語 | `FR` |
| 義大利語 | `IT` |
| 日語 | `JA` |
| 韓語 | `KO` |
| 波蘭語 | `PL` |
| 葡萄牙語 | `PT` |
| 德語 | `DE` |
| 土耳其語 | `TR` |
| 烏克蘭語 | `UA` |
| 簡體中文 | `ZHS` |
| 繁體中文 | `ZHT` |

如果遊戲將來使用模組不認識的語言，模組會切換為英語。

## <a name="the-setup"></a>安裝程式

安裝程式視窗也支援同樣的 16 種語言。開啟時，它按以下順序選擇語言：

1. 你在遊戲中設定的語言（從遊戲的選項檔案中讀取；安裝程式從不修改這個檔案），
2. 如果還沒啟動過遊戲：Windows 的顯示語言，
3. 否則為英語。

右上角的地球按鈕可以隨時用滑鼠或鍵盤（Tab 移到按鈕、Enter、方向鍵、Enter）切換語言。`install.bat` 和 `uninstall.bat` 只有英語。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="英語的安裝程式，開啟了 16 種語言的列表">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="同一個安裝程式的日語介面">
</p>

翻譯盡可能使用遊戲自己的用語，例如實彈和空包彈、莊家、逆轉器和「Double or Nothing」。作弊和模組頁面中的道具名稱直接取自遊戲自己的翻譯。模組使用遊戲自己的字型，所以所有這些語言都能正確顯示。

## <a name="this-wiki-and-the-documentation"></a>本 Wiki 和文件

本 Wiki 和儲存庫中的文件（README、CONTRIBUTING.md、SECURITY.md、ACCESSIBILITY.md、CODE_OF_CONDUCT.md）都提供同樣的 16 種語言：使用每頁頂部的語言欄或側邊欄中的列表。在儲存庫中，翻譯位於 [`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) 資料夾中，每種語言一個資料夾。這些翻譯是在 AI 的幫助下完成的。英語仍是主版本：如果翻譯與其內容不同，以英語頁面為準。

## <a name="help-with-the-translations"></a>幫忙翻譯

這些翻譯是為本模組編寫的，還沒有經過母語者的檢查。非常歡迎會說其中任何一種語言的人幫忙：

- **簡短意見回饋：** 在 [翻譯意見回饋討論串](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3) 中回覆。
- **具體修正：** 使用 issue 表單 [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml)。
- **較大的改動：** 提交提取要求。模組的文字在 `mods/buckshot_modmenu.gd` 末尾的 `STRINGS` 表中，安裝程式的文字在 `setup/Strings.cs` 中。請參閱 [CONTRIBUTING.md 中的翻譯規則](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hant/CONTRIBUTING.md#translations)。
- **Wiki 和文件：** 只有協作者可以編輯 Wiki，所以 Wiki 頁面請使用 Translation fix 表單並寫明頁面名稱。儲存庫文件請提交只修改 `translations` 中那個檔案的提取要求。請參閱 [CONTRIBUTING.md 中的文件部分](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hant/CONTRIBUTING.md#the-documentation)。

Issue、討論和提取要求都可以用你自己的語言書寫。
