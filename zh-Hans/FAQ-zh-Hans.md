<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · **简体中文** · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 本页面借助 AI 从英文翻译而来，[英文版](FAQ)为主版本，如有出入以英文版为准。非常欢迎指正：[如何参与](Translations-zh-Hans#help-with-the-translations)。

### <a name="is-this-an-official-mod"></a>这是官方模组吗？

不是。这是一个业余做模组的人制作的粉丝模组。它与 Mike Klubnika 或 CRITICAL REFLEX 没有关系，也没有得到他们的认可。

### <a name="does-it-change-game-files"></a>它会改动游戏文件吗？

不会。安装程序（或 `install.bat`）只会在游戏文件夹中添加 `override.cfg` 和 `mods\buckshot_modmenu.gd`。游戏启动时读取 `override.cfg`，并一起加载模组。参见 [安装](Installation-zh-Hans#what-the-installers-change)。

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>安装程序 exe 安全吗？Windows 会警告我。

出现警告（“Windows 已保护你的电脑”）是因为 exe 没有代码签名：签名证书每年都要花钱，而免费的业余模组没有这笔预算。请点击 **更多信息**，然后点击 **仍要运行**。安装程序只写入上面这两个文件，不下载任何东西，也不改动其他任何东西。源代码是 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)，发布说明中列出了每个下载文件的 SHA256 校验和，你可以用 `Get-FileHash` 检查自己的文件。如果你不想运行 exe，请使用 zip：`install.bat` 会运行一个普通的 PowerShell 脚本 `install.ps1`，你可以在运行前阅读它。

### <a name="is-the-memory-aid-cheating"></a>记忆辅助算作弊吗？

它只显示你自己也能数出来的东西：游戏给霰弹枪装弹时报出的数字，减去你亲眼看到被射出或退出的子弹，加上你用一次性手机或放大镜看到的子弹。所以开启它，排行榜仍然开放。这是否公平，最终由开发者和社区决定。如果你想稳妥一点，就把它关掉。

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>用了作弊或模组的一局能上排行榜或解锁成就吗？

不能。一局中途只要开启了作弊或模组，模组就会阻止这一局的分数提交，并在这一局结束前不让游戏解锁 Steam 成就。如果两者都无法安全阻止，作弊和模组在这一局中保持无效。参见 [排行榜和成就](Using-the-mod-zh-Hans#leaderboard-and-achievements)。

### <a name="whats-the-difference-between-cheats-and-mods"></a>作弊和模组有什么区别？

**作弊** 帮助你：子弹顺序、生命、道具、霰弹枪。**模组** 改变双方的规则：生命、每次装弹的子弹数和道具数、道具池、把膛内子弹移到最后的自制道具，以及让游戏难得多的 *庄家全知*。两者都会让这一局失去排行榜和成就。参见 [作弊与模组](Cheats-and-mods-zh-Hans)。

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>作弊模式和决斗模式去哪了？

从 v1.6.0 起，*作弊模式* 变成了作弊 **子弹顺序**（作弊页面，情报标签），*决斗模式* 变成了模组 **庄家全知**（模组页面，规则标签）。旧设置会被沿用。

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>为什么我再也抽不到放大镜或一次性手机了？

开启作弊 *子弹顺序* 后，你已经知道每一发子弹，所以这两种道具毫无用处：你不会再抽到它们，其他道具会更常出现。庄家仍然会拿到它们。开启 *庄家全知* 时，庄家会遇到同样的情况。如果你仍想保留它们，请在道具池中把它们设为 **开**。参见 [放大镜和一次性手机](Cheats-and-mods-zh-Hans#magnifying-glass-and-burner-phone)。

### <a name="does-it-work-in-multiplayer"></a>它能在多人模式中使用吗？

不能。在多人模式中，菜单和所有玩法功能都会关闭，按 F1 会显示 `多人模式下模组菜单已关闭`。模组永远不会加入多人或在线作弊。只有你在单人模式中选的画面设置保持开启，因为它们只改变游戏在你自己屏幕上的绘制方式。

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>能让游戏以 4K 或 8K 更清晰吗？

能。在菜单的 [画面](Graphics-zh-Hans) 页面中，你可以设置 3D 分辨率（从 720p 到 4320p (8K)，或原生分辨率），还可以在此基础上加超采样。引擎本身最多能达到屏幕分辨率每条边的两倍：1080p 屏幕上为 4K，1440p 屏幕上为 5K，4K 屏幕上为 8K。此外还有 MSAA、FXAA、TAA、最高各向异性 16x 的纹理过滤、更清晰的阴影、锐化，以及开关游戏的复古滤镜。一切都从游戏的原版样子开始。以 16K 渲染的示例：[引擎能做到什么](Graphics-zh-Hans#what-the-engine-can-do)。

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>渲染上限 2x 和 4x-16x 是什么？

渲染上限是 3D 画面每条边最多可以比屏幕大多少。**2x** 是引擎自己能做到的，在任何电脑上都安全。**4x、8x 和 16x** 是模组超过它的测试版：清晰得多，但极其吃性能。只有当 3D 分辨率和超采样合起来超过屏幕的两倍时才有意义。参见 [渲染上限：2x 还是 4x-16x？](Graphics-zh-Hans#render-limit-2x-or-4x-16x)。

### <a name="can-it-go-even-higher-like-16k"></a>能更高吗，比如 16K？

能，作为测试版：[画面](Graphics-zh-Hans#beta-render-limit) 页面中的渲染上限 4x、8x 和 16x 超过了引擎的 2x，最高可达 15360×8640（16K）。它用来测试顶级显卡，极其吃性能。请先关闭 MSAA 和 TAA：它们在测试版中也能用，但需要大量显存，显存耗尽时游戏会卡死。如果测试版开启时游戏没有正常结束，下次启动时会自动恢复为 2x。

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>我的显卡不支持，为什么阴影尺寸能选到 262144？

模组每次启动时都会检查你的显卡允许多大的纹理（当前显卡上为 16384 或 32768）。如果你选了更大的值，它会使用这个上限，并在数值旁显示“（最大）”，所以什么都不会坏。更大的值是为将来允许更大纹理的显卡准备的，到时无需更新模组就能用。每个尺寸需要多少显存，也请参见 [阴影分辨率详解](Graphics-zh-Hans#shadow-resolution-in-detail)。
### <a name="can-i-make-the-game-brighter"></a>能把游戏调亮吗？

能。[画面](Graphics-zh-Hans#screen) 页面显示标签中的 **亮度** 可以让 3D 场景更亮（最高 200 %）或更暗（最低 50 %）。菜单和文字保持不变。

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>能限制帧率或关闭垂直同步吗？

能，在 [画面](Graphics-zh-Hans#screen) 页面的显示标签中：**垂直同步**（开、关、自适应、快速）和 30 到 240 的 **FPS 上限**。

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>能移动子弹显示或 FPS 显示吗？

能。在 [画面](Graphics-zh-Hans#screen) 页面的显示标签中，**子弹显示** 和 **FPS 显示** 都可以各自放到任意角落或上下居中位置。如果两者用了同一个位置，FPS 显示会放在子弹显示正上方。主页面的 **放大显示** 仍然会把子弹显示放大到两倍。

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>为什么没有环境光遮蔽或视野设置？

环境光遮蔽（SSAO、SSIL）和屏幕空间反射在游戏的场景中测试过，看不出任何变化。视野由游戏每一帧自己设置，所以模组的设置会立刻被覆盖。

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>能在 16:10 或超宽屏上使用吗？

能。在其他宽高比下，游戏始终显示带黑边的 16:9 画面，模组的分辨率数值指的是这个画面的高度。参见 [画面](Graphics-zh-Hans#other-aspect-ratios)。

### <a name="why-do-the-colors-look-stepped-color-banding"></a>为什么颜色看起来一阶一阶的（色带）？

那是游戏自己的复古滤镜，一种属于游戏外观的减色效果。你可以在 [画面](Graphics-zh-Hans#screen) 页面关闭它（显示标签，复古滤镜：关）。想让暗部渐变更平滑，再打开它正下方的 **去色带**。

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>画面设置会影响排行榜吗？

不会，也不会影响成就。它们只改变画面的绘制方式。

### <a name="which-game-versions-are-supported"></a>支持哪个游戏版本？

已在 **Windows 上的 Buckshot Roulette V2.2.0（Steam）** 上测试。游戏更新可能会让它失效。那时请移除模组（安装程序 → **移除模组**，或 `uninstall.bat`）或等待模组更新，并请 [告诉我](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)。

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>游戏崩溃或卡死了。怎么找出原因？

在模组菜单中打开 **调试日志**，然后继续游戏。模组会把自己的动作、FPS、卡顿和游戏的错误行逐行写入游戏文件夹中的 `mods\buckshot_modmenu.log`，并立即保存，所以即使游戏崩溃也不会丢失任何内容。它会在多次会话中保留最多 128 MB。参见 [调试日志](Troubleshooting-zh-Hans#the-debug-log)。

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>怎么确认模组在运行，以及我的版本是多少？

看游戏主菜单的左下角。从 v1.5.0 起，模组会紧跟在游戏版本后面加上自己的一行：`V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`。第二个编号就是模组版本。安装程序启动时也会显示已安装的版本。这一行只改变你自己屏幕上的文字，不影响加入多人大厅。

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>能在 Linux、Steam Deck 或 Mac 上使用吗？

没有测试过。安装程序和 `install.bat` 需要 Windows。如果你在 Proton 上试过手动安装，欢迎在 [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a) 中分享结果。

### <a name="how-do-i-change-the-language"></a>怎么更改语言？

在游戏自己的设置中更改。模组会自动跟随，即使在游戏运行时也一样。本 Wiki 也提供同样的 16 种语言：使用页面顶部的语言栏。参见 [翻译](Translations-zh-Hans)。

### <a name="can-i-use-another-key-than-f1"></a>能用 F1 以外的键吗？

菜单里还不行。如果你不介意改脚本，请修改游戏文件夹中 `mods\buckshot_modmenu.gd` 开头附近的 `const MENU_KEY := KEY_F1`（例如改成 `KEY_F3`；F2 是自制道具 *子弹移到最后* 的按键）。重新安装、更新或修复模组时，这个修改会被覆盖。

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>设置保存在哪里，怎么重置？

在 `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`。关闭游戏并删除这个文件，就会恢复默认值（只开启记忆辅助，画面为原版）。如果只想重置画面，在画面页面点击 **[ 重置 ]** 即可，三个标签都会被重置。

### <a name="does-it-work-together-with-other-mods"></a>能和其他模组一起用吗？

如果其他模组也使用 `override.cfg`，两者都必须写在同一个文件里。安装程序和 `install.bat` 会把已有的 `override.cfg` 备份为 `override.cfg.bak`。请手动把其他模组的 `[autoload]` 行加回去。参见 [手动安装](Installation-zh-Hans#manual-installation)。

### <a name="what-does-it-cost"></a>要花钱吗？

不要。模组是免费的，并以 [MIT 许可证](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE) 开源。

---

没有找到你的问题？请在 [Q&A 中提问](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
