<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · **简体中文** · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 本页面借助 AI 从英文翻译而来，[英文版](Troubleshooting)为主版本，如有出入以英文版为准。非常欢迎指正：[如何参与](Translations-zh-Hans#help-with-the-translations)。

## <a name="is-the-mod-loaded"></a>模组加载了吗？

看游戏主菜单的左下角。模组加载后，游戏版本后面会跟着模组的一行，例如 `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`（从 v1.5.0 起）。这样你也能看到模组版本。如果没有这一行，说明游戏没有加载模组：参见 [按 F1 没有反应](#f1-does-nothing)。

## <a name="checking-the-game-log"></a>检查游戏日志

很多问题都可以用游戏日志缩小范围：

1. **关闭游戏。** 游戏退出时日志才会完整写入。
2. 打开 `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log`（把路径粘贴到文件资源管理器的地址栏）。
3. 搜索 `[ModMenu]`。

如果有 `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)` 这样的行，说明模组在运行。如果一行 `[ModMenu]` 都没有，说明游戏没有加载模组。如果你改过画面设置，第二行 `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` 会列出它们。开启渲染上限测试版时，还会出现 `[ModMenu] graphics: beta render on`。

> [!WARNING]
> 日志中可能包含你的 **Steam 名称和 Steam ID**。粘贴到别处时，只复制 `[ModMenu]` 行和错误行，并删除个人信息。

## <a name="the-debug-log"></a>调试日志

对于难以捕捉的问题（崩溃、卡死、卡顿、偶尔才发生的事），请在模组菜单中打开 **调试日志**。从那时起，模组会写入游戏文件夹中的 `mods\buckshot_modmenu.log`，在你再次关闭它之前，之后的会话也会继续写入。每一行都带有时间戳并立即保存，所以即使游戏崩溃或卡死也不会丢失任何内容。

内容包括：

- 每次会话前后的 `=== start` 和 `=== end` 行。只有 start 没有 end 表示游戏崩溃、卡死或被强制结束；下一次会话会在最开始的几行中提示这一点。
- 你的系统：Windows 版本、CPU、显卡、驱动版本（因为 Windows 需要几秒钟，只在游戏启动时读取）、显卡允许的最大纹理、屏幕和窗口尺寸，以及所有模组和画面设置。
- 模组做的每件事（`[mod]`）、菜单和窗口（`[ui]`），以及桌边每个人本来就能看到的内容（`[game]`：每次带数字的新装弹、每发被射出或退出的子弹）。隐藏的顺序只会在 *子弹顺序* 或 *庄家全知* 开启、这一局反正不计入时出现。
- 每 10 秒的 FPS、3D 分辨率、显存和卡顿（`[perf]`），以及游戏停顿超过 1 秒的每个时刻。
- 上一次游戏会话中，游戏自己日志里的错误行（`[engine]`）。重复的行会合并计数。中间夹着的游戏 exe 的其他运行（例如模组测试或工具）会被跳过，所以它们的错误不会显示成你的。

日志最多保留 128 MB：达到 64 MB 时，`buckshot_modmenu.log` 会变成 `buckshot_modmenu.old.log`（替换更旧的那个），然后开始一个新文件。Steam ID 和 Windows 用户名会被隐去，所以可以把其中一部分贴到 issue 里。只要用户名在路径中作为文件夹名出现，就会变成 `<user>`，在 `C:\Users` 之外也一样（例如 `D:\<user>\SteamLibrary`）。如果游戏文件夹无法写入，日志会放在设置旁边（`%APPDATA%\Godot\app_userdata\Buckshot Roulette`），模组会告诉你这一点。

## <a name="f1-does-nothing"></a>按 F1 没有反应

- 如果主菜单的游戏版本旁没有 `MOD MENU LOADED`，说明模组根本没有加载。下面几点会有帮助。
- 如果安装模组时游戏正在运行，请 **重启游戏**。
- 检查游戏文件夹中是否有 `override.cfg` 和 `mods\buckshot_modmenu.gd`。如果没有，请重新运行安装程序（它会提供 **修复**）或 `install.bat`，并阅读它显示的信息。
- **移动过游戏**（到另一个磁盘或 Steam 库）时，`override.cfg` 保存着模组文件的完整路径，仍然指向旧文件夹。请重新运行安装程序（从 v1.8.0 起它会发现这一点并提供 **修复**）或 `install.bat`。
- 如果有 `override.cfg`，但里面没有 `BuckshotModMenu`，说明其他模组或工具替换了它。请重新运行安装程序或 `install.bat`，或者手动添加这一行（[手动安装](Installation-zh-Hans#manual-installation)）。
- 检查 [游戏日志](#checking-the-game-log) 中是否有 `[ModMenu]` 行。
- 在多人模式中，菜单是故意关闭的；这时 F1 只会显示 `多人模式下模组菜单已关闭`。

## <a name="windows-says-windows-protected-your-pc"></a>Windows 显示“Windows 已保护你的电脑”

安装程序没有代码签名，所以第一次 SmartScreen 会阻止它。请点击 **更多信息**，然后点击 **仍要运行**。要确认文件是真的，请把 SHA256 校验和与发布说明进行比较。参见 [安装](Installation-zh-Hans#windows-protected-your-pc)。或者改用带有 `install.bat` 的 zip。

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>安装程序显示“未能自动找到 Buckshot Roulette。”

点击 **更改...**，然后选择游戏文件夹中的 `Buckshot Roulette.exe`。在 Steam 中：右键点击游戏 → **管理** → **浏览本地文件**。如果用的是 `install.bat`，请手动指定文件夹。参见 [安装](Installation-zh-Hans#installbat-cant-find-the-game)。

## <a name="no-write-access-to-the-game-folder"></a>“没有游戏文件夹的写入权限。”

位于 `C:\Program Files (x86)` 的 Steam 需要管理员权限。在安装程序中点击 **以管理员身份运行**。如果用的是 zip，请右键点击 `install.bat` 并选择 **以管理员身份运行**。

## <a name="the-installer-says--is-a-link"></a>安装程序显示“... 是一个链接”

游戏文件夹、其中的 `mods` 文件夹、`override.cfg` 或安装程序要处理的其他文件是符号链接、联接或硬链接（例如由把游戏移到其他驱动器的工具创建）。链接可以指向电脑上的任何地方，所以为了安全，安装程序和 `install.bat` 从不通过链接写入。请把链接换成真正的文件夹或文件（或者让安装程序指向真正的游戏文件夹），然后重试。

游戏文件夹 *上层* 文件夹中的链接没有问题：这时安装程序会把游戏文件夹的真实路径写入 `override.cfg`。

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>安装程序显示“已安装 ... 版本，比此安装程序更新。”

你运行的是旧的安装程序。请从 [最新发布](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下载最新的。如果你确实想要旧版本，请点击 **仍然安装 ...**。你的设置会保留。

## <a name="the-setup-is-in-the-wrong-language"></a>安装程序的语言不对

安装程序会以你在游戏中设置的语言打开；如果还没启动过游戏，则用 Windows 的语言。点击窗口右上角的地球按钮可以选择其他语言。安装程序不会记住你的选择，也不会改动游戏中的任何东西。

## <a name="the-shell-display-doesnt-show-up"></a>子弹显示没有出现

显示只在 **单人对局中** 出现。排行榜那一行始终显示；子弹数和子弹行只在记忆辅助或 *子弹顺序* 开启时显示，并会在整个对局中保留（两次装弹之间为 `实弹 0 空包弹 0`）。按 F1 打开菜单检查选项。

如果你没有移动过它，它在左上角：请检查 [画面](Graphics-zh-Hans#screen) 页面显示标签中的 **子弹显示**。

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>用一次性手机或放大镜看到的子弹仍是灰色

模组通过游戏显示的文字识别一次性手机，通过玩家的动画识别放大镜。游戏更新可能会改变这两者。请检查 [游戏日志](#checking-the-game-log)：`[ModMenu] single-player detected (... phone/magnifier tracking: true)` 这一行表示模组找到了两者，每次揭示子弹时都会加上 `[ModMenu] burner phone showed shell 4` 或 `[ModMenu] magnifier showed shell 1` 这样的行。如果显示的是 `false`，或者揭示时没有对应的行，请附上游戏版本和语言 [告诉我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>我关掉了作弊，排行榜那一行却仍显示“否”

这是设计如此。一局中途只要作弊或模组开启过一次，即使再关掉，这一局也会保持标记：不计入排行榜，没有成就。下一局会重新开始。

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>我再也抽不到放大镜或一次性手机了

在作弊 *子弹顺序* 开启期间这是设计如此：你反正已经知道每一发子弹。参见 [放大镜和一次性手机](Cheats-and-mods-zh-Hans#magnifying-glass-and-burner-phone)。

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>[ 使用 ] 按钮显示“仅在你的回合”或“现在不可用”

**回满生命**、**庄家剩 1 条命** 和 **反转膛内子弹** 只在单人对局中、轮到你、并且有事可做时才有效（例如你的生命已满，或庄家已经只剩 1 条命时就不行）。

## <a name="cheats-inactive-no-leaderboard-protection"></a>“作弊无效（缺少排行榜保护）”

在子弹显示中显示为 `作弊已关闭：缺少排行榜保护`。模组没有找到安全阻止分数提交或 Steam 成就的方法，例如游戏更新改变了某些东西。为了保护两者，作弊和模组在这一局中保持无效。记忆辅助仍然有效。请附上游戏版本 [告诉我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

## <a name="the-game-looks-different"></a>游戏看起来不一样了

[画面](Graphics-zh-Hans) 页面中有设置被改过。按 F1 打开菜单，**画面** 一行会显示 `自定义` 而不是 `原版`。打开它看看：标签名旁的星号（\*）会告诉你哪个标签的设置被改过。点击 **[ 重置 ]** 会把所有标签恢复为游戏的原版样子。

太暗或太亮？检查显示标签中的 **亮度**。100 % 是原版。

如果你在 v0.9.9 到 v1.0.5 中用过 **清晰画面**，模组已把它转为 3D 分辨率 **原生**。

## <a name="the-game-runs-slowly-or-stutters"></a>游戏运行缓慢或卡顿

画面设置越高越吃性能，而游戏本身在某些房间里就已经很吃性能。

1. 在画面页面打开 **FPS 显示**，查看帧率。
2. 如果 **渲染上限** 高于 2x，先把它调回 2x。测试版极其吃性能。
3. 然后降低 **3D 分辨率**（例如 720p 或 1080p 配合 FSR 1.0），再降低 **MSAA**。
4. 在细节标签中，把 **阴影分辨率** 调回 4096，**阴影过滤** 调回低。
5. FXAA 和锐化几乎不消耗性能，同时仍能让边缘看起来干净。
6. 检查显示标签中的 **FPS 上限** 是否为关，或高于你想要的帧率。
7. **[ 重置 ]** 会回到游戏原本的性能。

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>画面撕裂，或帧率停在 60

两者都来自 [画面](Graphics-zh-Hans#screen) 页面显示标签中的 **垂直同步** 和 **FPS 上限** 设置。

- **撕裂**（摄像机移动时画面横向裂开）：把垂直同步设为 **开**，或者在显卡驱动支持时设为 **快速**。
- **帧率停在显示器刷新率（例如 60）**：这是和原版一样的垂直同步 **开**。想要更高的 FPS，请设为 **关** 或 **快速**。如果停在更低的值，请检查 **FPS 上限**。
- 如果显卡驱动不支持，**快速** 的效果和 **开** 一样。

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>改了画面设置后游戏卡死了

很可能是显存耗尽了，通常是 [测试版渲染上限](Graphics-zh-Hans#beta-render-limit)（4x、8x、16x）与 MSAA 或 TAA 一起使用。游戏无法捕获这种情况，会停止响应。

1. 按 **Ctrl+Alt+Del**，打开 **任务管理器**，在那里结束 Buckshot Roulette。
2. 重新启动游戏。如果测试版是开启的，模组会自动把渲染上限调回 2x，并显示 `渲染上限已恢复为2X：上次游戏未正常退出`。其他设置都保持不变。
3. 再次尝试测试版之前，请 **关闭 MSAA 和 TAA**，并从较低的 3D 分辨率或 4x 开始。

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>“渲染上限已恢复为2X：上次游戏未正常退出”

渲染上限测试版开启时，游戏被关闭或崩溃了，所以模组为了安全把它调回了 2x。其他一切都保持你的设置。你可以在 [画面](Graphics-zh-Hans) 页面中再次开启测试版。如果反复出现，请参见 [上面的条目](#the-game-froze-after-i-changed-a-graphics-setting)。

## <a name="the-mod-shows-the-wrong-language"></a>模组的语言不对

模组使用你在游戏自己的设置中选择的语言。在那里更改，模组会立即跟随。如果你的语言中的文字有问题，请参见 [翻译](Translations-zh-Hans)。

## <a name="the-mod-stopped-working-after-a-game-update"></a>游戏更新后模组不能用了

想不带模组游玩，请移除模组（安装程序 → **移除模组**，或 `uninstall.bat`），并附上新的游戏版本 [提交 issue](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

---

还是没有解决？请附上模组版本、游戏版本和日志中的 `[ModMenu]` 行，在 [Q&A 中提问](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
