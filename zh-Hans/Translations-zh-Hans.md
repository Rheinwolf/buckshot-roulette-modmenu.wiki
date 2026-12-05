<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · **简体中文** · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 本页面借助 AI 从英文翻译而来，[英文版](Translations)为主版本，如有出入以英文版为准。非常欢迎指正：[如何参与](Translations-zh-Hans#help-with-the-translations)。

模组会自动跟随 **游戏自己的语言设置**，即使在游戏运行时更改也一样。无需任何设置。

## <a name="supported-languages"></a>支持的语言

| 语言 | 游戏中的代码 |
|---|---|
| 英语 | `EN` |
| 爱沙尼亚语 | `EE` |
| 俄语 | `RU` |
| 西班牙语（拉丁美洲） | `ES LATAM` |
| 西班牙语（西班牙） | `ES` |
| 法语 | `FR` |
| 意大利语 | `IT` |
| 日语 | `JA` |
| 韩语 | `KO` |
| 波兰语 | `PL` |
| 葡萄牙语 | `PT` |
| 德语 | `DE` |
| 土耳其语 | `TR` |
| 乌克兰语 | `UA` |
| 简体中文 | `ZHS` |
| 繁体中文 | `ZHT` |

如果游戏将来使用模组不认识的语言，模组会切换为英语。

## <a name="the-setup"></a>安装程序

安装程序窗口也支持同样的 16 种语言。打开时，它按以下顺序选择语言：

1. 你在游戏中设置的语言（从游戏的选项文件中读取；安装程序从不修改这个文件），
2. 如果还没启动过游戏：Windows 的显示语言，
3. 否则为英语。

右上角的地球按钮可以随时用鼠标或键盘（Tab 移到按钮、Enter、方向键、Enter）切换语言。`install.bat` 和 `uninstall.bat` 只有英语。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="英语的安装程序，打开了 16 种语言的列表">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="同一个安装程序的日语界面">
</p>

翻译尽可能使用游戏自己的用语，例如实弹和空包弹、庄家、逆转器和“Double or Nothing”。作弊和模组页面中的道具名称直接取自游戏自己的翻译。模组使用游戏自己的字体，所以所有这些语言都能正确显示。

## <a name="this-wiki-and-the-documentation"></a>本 Wiki 和文档

本 Wiki 和仓库中的文档（README、CONTRIBUTING.md、SECURITY.md、ACCESSIBILITY.md、CODE_OF_CONDUCT.md）都提供同样的 16 种语言：使用每页顶部的语言栏或侧边栏中的列表。在仓库中，翻译位于 [`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) 文件夹中，每种语言一个文件夹。这些翻译是在 AI 的帮助下完成的。英语仍是主版本：如果翻译与其内容不同，以英语页面为准。

## <a name="help-with-the-translations"></a>帮忙翻译

这些翻译是为本模组编写的，还没有经过母语者的检查。非常欢迎会说其中任何一种语言的人帮忙：

- **简短反馈：** 在 [翻译反馈帖](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3) 中回复。
- **具体修正：** 使用 issue 表单 [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml)。
- **较大的改动：** 提交拉取请求。模组的文字在 `mods/buckshot_modmenu.gd` 末尾的 `STRINGS` 表中，安装程序的文字在 `setup/Strings.cs` 中。参见 [CONTRIBUTING.md 中的翻译规则](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hans/CONTRIBUTING.md#translations)。
- **Wiki 和文档：** 只有协作者可以编辑 Wiki，所以 Wiki 页面请使用 Translation fix 表单并写明页面名称。仓库文档请提交只修改 `translations` 中那个文件的拉取请求。参见 [CONTRIBUTING.md 中的文档部分](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hans/CONTRIBUTING.md#the-documentation)。

Issue、讨论和拉取请求都可以用你自己的语言书写。
