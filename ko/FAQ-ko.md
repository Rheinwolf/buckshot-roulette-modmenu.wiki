<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · [Français](FAQ-fr) · [Italiano](FAQ-it) · [日本語](FAQ-ja) · **한국어** · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 이 페이지는 AI의 도움을 받아 영어에서 번역되었습니다. 기준은 [영어 원문](FAQ)이며, 내용이 다르면 영어 원문이 우선합니다. 수정 제안은 언제나 환영합니다: [도움을 주는 방법](Translations-ko#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>공식 모드인가요?

아니요. 취미로 모드를 만드는 사람이 만든 팬 모드입니다. Mike Klubnika나 CRITICAL REFLEX와 관련이 없고, 승인도 받지 않았습니다.

### <a name="does-it-change-game-files"></a>게임 파일을 바꾸나요?

아니요. 설치 프로그램(또는 `install.bat`)은 게임 폴더에 `override.cfg`와 `mods\buckshot_modmenu.gd`만 추가합니다. 게임은 시작할 때 `override.cfg`를 읽고 모드도 함께 불러옵니다. [설치](Installation-ko#what-the-installers-change)를 보세요.

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>설치 프로그램 exe는 안전한가요? Windows가 경고합니다.

경고("Windows의 PC 보호")가 나오는 이유는 exe에 코드 서명이 없기 때문입니다: 서명용 인증서는 매년 돈이 들고, 무료 취미 모드에는 그런 예산이 없습니다. **추가 정보**를 클릭한 뒤 **실행**을 클릭하세요. 설치 프로그램은 위의 두 파일만 쓰고, 아무것도 다운로드하지 않으며, 다른 것은 바꾸지 않습니다. 소스 코드는 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)이고, 릴리스 노트에 모든 다운로드의 SHA256 체크섬이 있으니 `Get-FileHash`로 내 파일을 확인할 수 있습니다. exe를 실행하고 싶지 않다면 zip을 쓰세요: `install.bat`은 실행하기 전에 읽어 볼 수 있는 평범한 PowerShell 스크립트 `install.ps1`을 실행합니다.

### <a name="is-the-memory-aid-cheating"></a>기억 보조는 치트인가요?

직접 셀 수 있는 것만 보여 줍니다: 게임이 산탄총을 장전할 때 알려 주는 숫자에서 눈앞에서 발사되거나 배출된 탄을 빼고, 대포폰이나 돋보기로 본 탄을 더한 것입니다. 그래서 켜도 리더보드는 계속 가능합니다. 그것이 공정한지는 결국 개발자와 커뮤니티가 정할 일입니다. 확실히 하고 싶다면 끄세요.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>치트나 모드를 쓴 판이 리더보드에 오르거나 업적을 해제할 수 있나요?

아니요. 판 도중에 치트나 모드가 켜지는 순간, 모드는 그 판의 점수 전송을 막고 판이 끝날 때까지 게임의 Steam 업적이 해제되지 않게 합니다. 둘 다 안전하게 막을 수 없으면 그 판에서 치트와 모드는 비활성으로 남습니다. [리더보드와 업적](Using-the-mod-ko#leaderboard-and-achievements)을 보세요.

### <a name="whats-the-difference-between-cheats-and-mods"></a>치트와 모드는 뭐가 다른가요?

**치트**는 나를 돕습니다: 탄 순서, 목숨, 아이템, 산탄총. **모드**는 양쪽의 규칙을 바꿉니다: 목숨, 장전당 탄 수와 아이템 수, 아이템 풀, 약실의 탄을 맨 뒤로 보내는 커스텀 아이템, 그리고 게임을 훨씬 어렵게 만드는 *딜러가 모든 걸 앎*. 둘 다 그 판의 리더보드와 업적을 잃습니다. [치트와 모드](Cheats-and-mods-ko)를 보세요.

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>치트 모드와 결투 모드는 어디로 갔나요?

v1.6.0부터 *치트 모드*는 치트 **탄 순서**(치트 페이지, 정보 탭)가, *결투 모드*는 모드 **딜러가 모든 걸 앎**(모드 페이지, 규칙 탭)이 되었습니다. 예전 설정은 그대로 넘어옵니다.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>왜 돋보기나 대포폰이 더 이상 안 나오나요?

치트 *탄 순서*가 켜져 있으면 모든 탄을 이미 알기 때문에 이 두 아이템은 쓸모가 없습니다: 더 이상 뽑지 않고, 대신 다른 아이템이 더 자주 나옵니다. 딜러는 계속 받습니다. *딜러가 모든 걸 앎*에서는 반대로 딜러에게 같은 일이 일어납니다. 그래도 남기고 싶다면 아이템 풀에서 **켬**으로 바꾸세요. [돋보기와 대포폰](Cheats-and-mods-ko#magnifying-glass-and-burner-phone)을 보세요.

### <a name="does-it-work-in-multiplayer"></a>멀티플레이에서 작동하나요?

아니요. 멀티플레이에서는 메뉴와 모든 게임플레이 기능이 꺼지고, F1을 누르면 `멀티플레이에서는 모드 메뉴가 꺼져 있음`이 표시됩니다. 멀티플레이나 온라인용 치트는 모드에 절대 들어가지 않습니다. 싱글플레이에서 고른 그래픽 설정만 계속 켜져 있습니다. 내 화면에 게임을 그리는 방식만 바꾸기 때문입니다.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>4K나 8K로 게임을 더 선명하게 만들 수 있나요?

네. 메뉴의 [그래픽](Graphics-ko) 페이지에서 3D 해상도(720p부터 4320p (8K)까지, 또는 네이티브 해상도)와 그 위에 슈퍼샘플링을 설정할 수 있습니다. 엔진 자체는 화면 해상도의 한 변당 두 배까지 낼 수 있습니다: 1080p 화면에서 4K, 1440p 화면에서 5K, 4K 화면에서 8K. 그 밖에 MSAA, FXAA, TAA, 최대 이방성 16x의 텍스처 필터, 더 선명한 그림자, 선명화, 게임의 레트로 필터 켜고 끄기도 있습니다. 모든 것은 게임의 원래 모습에서 시작합니다. 16K로 렌더링한 예: [엔진이 할 수 있는 것](Graphics-ko#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>렌더링 한계 2x와 4x-16x는 무엇인가요?

렌더링 한계는 3D 이미지가 화면보다 한 변당 얼마나 커질 수 있는지입니다. **2x**는 엔진이 스스로 할 수 있는 범위이며 어떤 PC에서도 안전합니다. **4x, 8x, 16x**는 그것을 넘는 모드의 베타입니다: 훨씬 선명하지만 부하가 엄청나게 큽니다. 3D 해상도와 슈퍼샘플링을 합친 값이 화면의 두 배를 넘을 때만 의미가 있습니다. [렌더링 한계: 2x냐 4x-16x냐](Graphics-ko#render-limit-2x-or-4x-16x)를 보세요.

### <a name="can-it-go-even-higher-like-16k"></a>16K처럼 더 높일 수 있나요?

네, 베타로: [그래픽](Graphics-ko#beta-render-limit) 페이지의 렌더링 한계 4x, 8x, 16x는 엔진의 2x를 넘어 15360×8640(16K)까지 갑니다. 최고급 그래픽 카드를 시험하기 위한 것이며 부하가 엄청나게 큽니다. 먼저 MSAA와 TAA를 끄세요: 베타에서도 작동하지만 그래픽 메모리가 아주 많이 필요하고, 메모리가 바닥나면 게임이 멈춥니다. 베타가 켜진 상태에서 게임이 정상적으로 끝나지 않으면 다음 시작 때 자동으로 2x로 돌아갑니다.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>내 그래픽 카드가 지원하지 않는데 왜 그림자 크기를 262144까지 고를 수 있나요?

모드는 시작할 때마다 카드가 얼마나 큰 텍스처를 허용하는지(최신 카드에서는 16384 또는 32768) 확인합니다. 그보다 큰 값을 고르면 그 한계를 쓰고 값 옆에 "(최대)"를 표시하므로 아무것도 망가지지 않습니다. 큰 값은 언젠가 더 큰 텍스처를 허용할 그래픽 카드를 위한 것이며, 그때는 모드 업데이트 없이 작동합니다. 크기마다 필요한 그래픽 메모리도 [그림자 해상도 자세히](Graphics-ko#shadow-resolution-in-detail)에서 보세요.
### <a name="can-i-make-the-game-brighter"></a>게임을 더 밝게 할 수 있나요?

네. [그래픽](Graphics-ko#screen) 페이지의 화면 탭에 있는 **밝기**로 3D 장면을 더 밝게(최대 200 %) 또는 더 어둡게(최소 50 %) 할 수 있습니다. 메뉴와 글자는 그대로입니다.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>프레임 레이트를 제한하거나 수직 동기화를 끌 수 있나요?

네, [그래픽](Graphics-ko#screen) 페이지의 화면 탭에서: **수직 동기화**(켬, 끔, 적응형, 빠름)와 30~240의 **FPS 제한**입니다.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>탄 표시나 FPS 표시를 옮길 수 있나요?

네. [그래픽](Graphics-ko#screen) 페이지의 화면 탭에서 **탄 표시**와 **FPS 표시**를 각각 따로 원하는 모서리나 위·아래 가운데에 놓을 수 있습니다. 둘이 같은 자리를 쓰면 FPS 표시가 탄 표시 바로 위에 놓입니다. 메인 페이지의 **큰 표시**는 지금도 탄 표시를 두 배로 만듭니다.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>왜 앰비언트 오클루전이나 시야각 설정이 없나요?

앰비언트 오클루전(SSAO, SSIL)과 스크린 스페이스 반사는 게임의 장면에서 시험해 보았지만 눈에 보이는 변화가 없었습니다. 시야각은 게임이 매 프레임 직접 정하기 때문에 모드의 설정이 바로 덮어씌워집니다.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>16:10이나 울트라와이드 화면에서도 작동하나요?

네. 다른 화면 비율에서도 게임은 항상 검은 띠가 있는 16:9 이미지를 보여 주며, 모드의 해상도 값은 그 이미지의 높이를 뜻합니다. [그래픽](Graphics-ko#other-aspect-ratios)을 보세요.

### <a name="why-do-the-colors-look-stepped-color-banding"></a>왜 색이 계단처럼 보이나요(컬러 밴딩)?

그것은 게임 자체의 레트로 필터로, 외형의 일부인 색 줄이기입니다. [그래픽](Graphics-ko#screen) 페이지(화면 탭, 레트로 필터: 끔)에서 끌 수 있습니다. 어두운 그라데이션을 더 매끄럽게 하려면 바로 아래의 **디밴딩**도 켜세요.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>그래픽 설정이 리더보드에 영향을 주나요?

아니요, 업적에도 영향을 주지 않습니다. 화면에 그리는 방식만 바꿉니다.

### <a name="which-game-versions-are-supported"></a>어떤 게임 버전을 지원하나요?

**Windows의 Buckshot Roulette V2.2.0(Steam)에서** 테스트했습니다. 게임 업데이트로 작동하지 않을 수 있습니다. 그럴 때는 모드를 제거하거나(설치 프로그램 → **모드 제거**, 또는 `uninstall.bat`) 모드 업데이트를 기다리세요. 그리고 [알려 주세요](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>게임이 튕기거나 멈췄어요. 원인을 어떻게 찾나요?

모드 메뉴에서 **디버그 로그**를 켜고 그대로 계속 플레이하세요. 모드는 자기가 하는 일, FPS, 끊김, 게임의 오류 줄을 게임 폴더의 `mods\buckshot_modmenu.log`에 한 줄씩 바로 저장하면서 쓰므로, 게임이 튕겨도 아무것도 잃지 않습니다. 여러 세션에 걸쳐 최대 128MB까지 남깁니다. [디버그 로그](Troubleshooting-ko#the-debug-log)를 보세요.

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>모드가 작동하는지, 내 버전이 무엇인지 어떻게 확인하나요?

게임 메인 메뉴의 왼쪽 아래를 보세요. v1.5.0부터 모드는 게임 버전 바로 뒤에 자기 줄을 붙입니다: `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. 두 번째 번호가 모드 버전입니다. 설치 프로그램도 시작하면 설치된 버전을 보여 줍니다. 이 줄은 내 화면의 글자만 바꾸며, 멀티플레이 로비 참가에는 영향을 주지 않습니다.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Linux, Steam Deck, Mac에서도 작동하나요?

테스트하지 않았습니다. 설치 프로그램과 `install.bat`은 Windows가 필요합니다. Proton에서 수동 설치를 해 봤다면 결과를 [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)에서 알려 주세요.

### <a name="how-do-i-change-the-language"></a>언어는 어떻게 바꾸나요?

게임 자체의 설정에서 바꾸세요. 모드는 게임이 실행 중일 때도 자동으로 따라갑니다. 이 위키도 같은 16개 언어로 읽을 수 있습니다: 페이지 위쪽의 언어 바를 쓰세요. [번역](Translations-ko)을 보세요.

### <a name="can-i-use-another-key-than-f1"></a>F1 말고 다른 키를 쓸 수 있나요?

아직 메뉴에서는 안 됩니다. 스크립트를 고치는 데 거부감이 없다면, 게임 폴더의 `mods\buckshot_modmenu.gd` 앞부분에 있는 `const MENU_KEY := KEY_F1`을 바꾸세요(예: `KEY_F3`로. F2는 커스텀 아이템 *탄을 맨 뒤로*의 키입니다). 모드를 다시 설치하거나 업데이트, 복구하면 이 변경은 덮어씌워집니다.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>설정은 어디에 있고 어떻게 초기화하나요?

`%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`에 있습니다. 게임을 닫고 이 파일을 삭제하면 기본값으로 돌아갑니다(기억 보조만 켜짐, 그래픽은 원본 그대로). 그래픽만이라면 그래픽 페이지에서 **[ 초기화 ]를** 클릭하세요. 세 탭이 모두 초기화됩니다.

### <a name="does-it-work-together-with-other-mods"></a>다른 모드와 함께 쓸 수 있나요?

다른 모드도 `override.cfg`를 쓴다면 둘 다 같은 파일에 들어가야 합니다. 설치 프로그램과 `install.bat`은 기존 `override.cfg`를 `override.cfg.bak`으로 백업합니다. 다른 모드의 `[autoload]` 줄을 직접 다시 넣으세요. [수동 설치](Installation-ko#manual-installation)를 보세요.

### <a name="what-does-it-cost"></a>돈이 드나요?

아니요. 모드는 무료이며 [MIT 라이선스](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE)의 오픈 소스입니다.

---

찾는 질문이 없나요? [Q&A에서 질문](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)하세요.
