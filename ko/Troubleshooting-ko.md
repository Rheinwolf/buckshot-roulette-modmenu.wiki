<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · [Français](Troubleshooting-fr) · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · **한국어** · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 이 페이지는 AI의 도움을 받아 영어에서 번역되었습니다. 기준은 [영어 원문](Troubleshooting)이며, 내용이 다르면 영어 원문이 우선합니다. 수정 제안은 언제나 환영합니다: [도움을 주는 방법](Translations-ko#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>모드가 로드되었나요?

게임 메인 메뉴의 왼쪽 아래를 보세요. 모드가 로드되면 게임 버전 뒤에 모드의 줄이 이어집니다. 예를 들면 `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`입니다(v1.5.0부터). 모드 버전도 함께 알 수 있습니다. 이 줄이 없으면 게임이 모드를 불러오지 않은 것입니다: [F1을 눌러도 아무 일도 없음](#f1-does-nothing)을 보세요.

## <a name="checking-the-game-log"></a>게임 로그 확인하기

많은 문제는 게임 로그로 범위를 좁힐 수 있습니다:

1. **게임을 닫으세요.** 로그는 게임이 끝날 때 비로소 끝까지 기록됩니다.
2. `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log`를 여세요(경로를 파일 탐색기의 주소 표시줄에 붙여 넣으세요).
3. `[ModMenu]`를 검색하세요.

`[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: EN)` 같은 줄이 있으면 모드가 작동하는 것입니다. `[ModMenu]` 줄이 하나도 없으면 게임이 모드를 불러오지 않은 것입니다. 그래픽 설정을 바꿨다면 `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` 같은 두 번째 줄에 그 내용이 나옵니다. 렌더링 한계 베타가 켜져 있으면 `[ModMenu] graphics: beta render on`도 나옵니다.

> [!WARNING]
> 로그에는 **Steam 이름과 Steam ID**가 들어 있을 수 있습니다. 어딘가에 붙여 넣을 때는 `[ModMenu]` 줄과 오류 줄만 복사하고 개인적인 내용은 지우세요.

## <a name="the-debug-log"></a>디버그 로그

잡기 어려운 문제(튕김, 멈춤, 끊김, 가끔만 일어나는 일)에는 모드 메뉴에서 **디버그 로그**를 켜세요. 그때부터 모드는 게임 폴더의 `mods\buckshot_modmenu.log`에 기록합니다. 다시 끌 때까지 다음 세션에서도 계속됩니다. 모든 줄에는 시각이 붙고 즉시 저장되므로, 게임이 튕기거나 멈춰도 아무것도 잃지 않습니다.

들어 있는 것:

- 각 세션 앞뒤의 `=== start`와 `=== end` 줄. start만 있고 end가 없으면 게임이 튕겼거나, 멈췄거나, 강제로 종료되었다는 뜻이며, 그러면 다음 세션이 첫 몇 줄에서 그렇게 알려 줍니다.
- 내 시스템: Windows 버전, CPU, 그래픽 카드, 드라이버 버전(Windows가 몇 초 걸리므로 게임 시작 때만 읽음), 카드가 허용하는 가장 큰 텍스처, 화면과 창 크기, 그리고 모든 모드와 그래픽 설정.
- 모드가 하는 모든 일(`[mod]`), 메뉴와 창(`[ui]`), 그리고 테이블의 모두가 어차피 보는 것(`[game]`: 숫자가 붙은 새 장전마다, 발사되거나 배출된 탄마다). 숨겨진 순서는 *탄 순서*나 *딜러가 모든 걸 앎*이 켜져 있어서 그 판이 어차피 집계되지 않을 때만 나옵니다.
- 10초마다 FPS, 3D 해상도, 그래픽 메모리, 끊김(`[perf]`), 그리고 게임이 1초 이상 멈춘 모든 순간.
- 직전 게임 세션의 게임 자체 로그에 있던 오류 줄(`[engine]`). 반복은 횟수로 묶습니다. 그 사이에 있었던 게임 exe의 다른 실행(예: 모드 테스트나 도구)은 건너뛰므로, 그 오류가 내 것으로 나오지 않습니다.

로그는 최대 128MB까지 남습니다: 64MB가 되면 `buckshot_modmenu.log`가 `buckshot_modmenu.old.log`가 되고(예전 것을 대체), 새 파일이 시작됩니다. Steam ID와 Windows 사용자 이름은 가려지므로 그 일부를 issue에 붙여 넣어도 됩니다. 이름은 경로에서 폴더 이름으로 쓰인 곳이면 어디든 `<user>`가 됩니다. `C:\Users` 밖에서도 마찬가지입니다(예: `D:\<user>\SteamLibrary`). 게임 폴더에 쓸 수 없으면 로그는 설정 옆(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`)에 놓이고, 모드가 그렇다고 알려 줍니다.

## <a name="f1-does-nothing"></a>F1을 눌러도 아무 일도 없음

- 메인 메뉴의 게임 버전 옆에 `MOD MENU LOADED`가 없으면 모드가 전혀 로드되지 않은 것입니다. 아래 항목이 도움이 됩니다.
- 모드를 설치할 때 게임이 실행 중이었다면 **게임을 다시 시작**하세요.
- 게임 폴더에 `override.cfg`와 `mods\buckshot_modmenu.gd`가 있는지 확인하세요. 없으면 설치 프로그램(그러면 **복구**를 제안합니다)이나 `install.bat`을 다시 실행하고 나오는 메시지를 읽으세요.
- **게임을 옮겼다면**(다른 드라이브나 Steam 라이브러리로) `override.cfg`에는 모드 파일의 전체 경로가 들어 있어 아직 예전 폴더를 가리킵니다. 설치 프로그램(v1.8.0부터는 이를 알아채고 **복구**를 제안합니다)이나 `install.bat`을 다시 실행하세요.
- `override.cfg`는 있는데 `BuckshotModMenu`가 들어 있지 않다면, 다른 모드나 도구가 그 파일을 바꿔 놓은 것입니다. 설치 프로그램이나 `install.bat`을 다시 실행하거나 줄을 직접 추가하세요([수동 설치](Installation-ko#manual-installation)).
- [게임 로그](#checking-the-game-log)에 `[ModMenu]` 줄이 있는지 확인하세요.
- 멀티플레이에서는 메뉴가 일부러 꺼져 있습니다. 그때 F1은 `멀티플레이에서는 모드 메뉴가 꺼져 있음`만 표시합니다.

## <a name="windows-says-windows-protected-your-pc"></a>Windows에 "Windows의 PC 보호"가 표시됨

설치 프로그램에는 코드 서명이 없어서 처음에는 SmartScreen이 막습니다. **추가 정보**를 클릭한 뒤 **실행**을 클릭하세요. 파일이 진짜인지 확인하려면 SHA256 체크섬을 릴리스 노트와 비교하세요. [설치](Installation-ko#windows-protected-your-pc)를 보세요. 또는 대신 `install.bat`이 든 zip을 쓰세요.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>설치 프로그램에 "Buckshot Roulette를 자동으로 찾지 못했습니다."가 표시됨

**변경...을** 클릭하고 게임 폴더의 `Buckshot Roulette.exe`를 고르세요. Steam에서는 게임을 오른쪽 클릭 → **관리** → **로컬 파일 보기**입니다. `install.bat`이라면 폴더를 직접 지정하세요. [설치](Installation-ko#installbat-cant-find-the-game)를 보세요.

## <a name="no-write-access-to-the-game-folder"></a>"게임 폴더에 쓰기 권한이 없습니다."

`C:\Program Files (x86)`에 있는 Steam에는 관리자 권한이 필요합니다. 설치 프로그램에서는 **관리자 권한으로 실행**을 클릭하세요. zip이라면 `install.bat`을 오른쪽 클릭하고 **관리자 권한으로 실행**을 고르세요.

## <a name="the-installer-says--is-a-link"></a>설치 프로그램이 "이 경로는 링크... 입니다"라고 표시함

게임 폴더, 그 안의 `mods` 폴더, `override.cfg` 또는 설치 프로그램이 다루는 다른 파일이 심볼릭 링크, 정션 또는 하드 링크입니다(예: 게임을 다른 드라이브로 옮기는 도구가 만든 것). 링크는 PC의 어디든 가리킬 수 있으므로, 안전을 위해 설치 프로그램과 `install.bat`은 링크를 통해 쓰지 않습니다. 링크를 진짜 폴더나 파일로 바꾸고(또는 설치 프로그램에 진짜 게임 폴더를 지정하고) 다시 시도하세요.

게임 폴더보다 *위쪽* 폴더에 있는 링크는 괜찮습니다: 그 경우 설치 프로그램은 게임 폴더의 실제 경로를 `override.cfg`에 씁니다.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>설치 프로그램에 "이 설치 프로그램보다 새로운 ... 버전이 설치되어 있습니다."가 표시됨

예전 설치 프로그램을 실행했습니다. [최신 릴리스](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)에서 최신 것을 다운로드하세요. 꼭 예전 버전을 원한다면 **그래도 ... 설치**를 클릭하세요. 설정은 그대로 남습니다.

## <a name="the-setup-is-in-the-wrong-language"></a>설치 프로그램의 언어가 다름

설치 프로그램은 게임에서 설정한 언어로 열립니다. 아직 게임을 실행한 적이 없으면 Windows 언어로 열립니다. 창 오른쪽 위의 지구본 버튼을 클릭하면 다른 언어를 고를 수 있습니다. 설치 프로그램은 선택을 기억하지 않으며 게임에서 아무것도 바꾸지 않습니다.

## <a name="the-shell-display-doesnt-show-up"></a>탄 표시가 나오지 않음

표시는 **싱글플레이 게임 중**에만 나옵니다. 리더보드 줄은 항상 나옵니다. 탄 수와 탄 줄은 기억 보조나 *탄 순서*가 켜져 있을 때만 나오며, 그때는 게임 내내 남아 있습니다(두 번의 장전 사이에는 `실탄 0 공포탄 0`). F1로 메뉴를 열어 옵션을 확인하세요.

옮기지 않았다면 왼쪽 위에 있습니다: [그래픽](Graphics-ko#screen) 페이지의 화면 탭에 있는 **탄 표시**를 확인하세요.

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>대포폰이나 돋보기로 본 탄이 회색으로 남음

모드는 대포폰을 게임이 보여 주는 문구로, 돋보기를 플레이어의 애니메이션으로 알아봅니다. 게임 업데이트로 둘 다 바뀔 수 있습니다. [게임 로그](#checking-the-game-log)를 확인하세요: `[ModMenu] single-player detected (... phone/magnifier tracking: true)` 줄은 모드가 둘 다 찾았다는 뜻이고, 탄이 드러날 때마다 `[ModMenu] burner phone showed shell 4`나 `[ModMenu] magnifier showed shell 1` 같은 줄이 추가됩니다. `false`라고 나오거나 드러났을 때의 줄이 없다면, 게임 버전과 언어를 적어서 [알려 주세요](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>치트를 껐는데도 리더보드 줄이 "불가"로 남음

의도된 동작입니다. 판 도중에 치트나 모드가 한 번이라도 켜졌다면, 다시 꺼도 그 판은 표시된 채로 남습니다: 리더보드 없음, 업적 없음. 다음 판은 깨끗하게 시작합니다.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>돋보기나 대포폰이 더 이상 안 나옴

치트 *탄 순서*가 켜져 있는 동안에는 의도된 동작입니다: 어차피 모든 탄을 알기 때문입니다. [돋보기와 대포폰](Cheats-and-mods-ko#magnifying-glass-and-burner-phone)을 보세요.

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>[ 사용 ] 버튼에 "내 차례에만"이나 "지금은 불가"가 표시됨

**목숨 채우기**, **딜러 목숨 1**, **약실 탄 뒤집기**는 싱글플레이 게임 중 내 차례에, 할 일이 있을 때만 작동합니다(예: 목숨이 이미 가득 찼거나 딜러의 목숨이 이미 1이면 작동하지 않음).

## <a name="cheats-inactive-no-leaderboard-protection"></a>"치트 무효 (리더보드 보호 없음)"

탄 표시에는 `치트 꺼짐: 리더보드 보호 없음`으로 나옵니다. 모드가 점수 전송이나 Steam 업적을 안전하게 막을 방법을 찾지 못했습니다. 예를 들어 게임 업데이트로 무언가 바뀐 경우입니다. 둘 다 지키기 위해 그 판에서 치트와 모드는 비활성으로 남습니다. 기억 보조는 계속 작동합니다. 게임 버전을 적어서 [알려 주세요](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

## <a name="the-game-looks-different"></a>게임이 달라 보임

[그래픽](Graphics-ko) 페이지에서 무언가 바뀌었습니다. F1로 메뉴를 열면 **그래픽** 줄에 `원본` 대신 `사용자 지정`이 표시됩니다. 열어 보세요: 탭 이름 옆의 별표(\*)가 어느 탭의 설정이 바뀌었는지 알려 줍니다. **[ 초기화 ]를** 클릭하면 모든 탭이 게임의 원래 모습으로 돌아갑니다.

너무 어둡거나 너무 밝나요? 화면 탭의 **밝기**를 확인하세요. 100 %가 원본입니다.

v0.9.9~v1.0.5에서 **선명한 그래픽**을 썼다면, 모드는 그것을 3D 해상도 **네이티브**로 넘겨받았습니다.

## <a name="the-game-runs-slowly-or-stutters"></a>게임이 느리거나 끊김

그래픽 설정을 높일수록 성능을 쓰며, 게임 자체도 일부 방에서는 이미 무겁습니다.

1. 그래픽 페이지에서 **FPS 표시**를 켜서 프레임 레이트를 확인하세요.
2. **렌더링 한계**가 2x보다 높다면 먼저 2x로 되돌리세요. 베타는 부하가 엄청나게 큽니다.
3. 다음으로 **3D 해상도**를 낮추고(예: FSR 1.0과 함께 720p나 1080p), 그다음 **MSAA**를 낮추세요.
4. 세부 탭에서 **그림자 해상도**를 4096으로, **그림자 필터**를 낮음으로 되돌리세요.
5. FXAA와 선명화는 거의 부하가 없으면서도 가장자리를 깨끗하게 보여 줍니다.
6. 화면 탭의 **FPS 제한**이 꺼져 있거나 원하는 프레임 레이트보다 높은지 확인하세요.
7. **[ 초기화 ]로** 게임 자체의 성능으로 돌아갑니다.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>화면이 찢어지거나 프레임 레이트가 60에 머묾

둘 다 [그래픽](Graphics-ko#screen) 페이지의 화면 탭에 있는 **수직 동기화**와 **FPS 제한** 설정 때문입니다.

- **찢어짐**(카메라가 움직일 때 화면이 가로로 갈라짐): 수직 동기화를 **켬**으로, 또는 그래픽 드라이버가 지원하면 **빠름**으로 바꾸세요.
- **프레임 레이트가 모니터 주사율(예: 60)에 머묾**: 원본과 같은 수직 동기화 **켬** 상태입니다. FPS를 더 원하면 **끔**이나 **빠름**으로 바꾸세요. 그보다 낮은 값에 머문다면 **FPS 제한**을 확인하세요.
- 그래픽 드라이버가 지원하지 않으면 **빠름**은 **켬**처럼 작동합니다.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>그래픽 설정을 바꿨더니 게임이 멈춤

그래픽 메모리가 바닥났을 가능성이 큽니다. 대개 [베타 렌더링 한계](Graphics-ko#beta-render-limit)(4x, 8x, 16x)와 MSAA나 TAA를 함께 쓴 경우입니다. 게임은 이것을 잡아내지 못하고 응답을 멈춥니다.

1. **Ctrl+Alt+Del**을 누르고 **작업 관리자**를 열어 거기서 Buckshot Roulette를 종료하세요.
2. 게임을 다시 시작하세요. 베타가 켜져 있었다면 모드가 자동으로 렌더링 한계를 2x로 되돌리고 `렌더링 한계를 2X로 되돌림: 지난 게임이 정상적으로 종료되지 않음`을 표시합니다. 다른 설정은 모두 그대로입니다.
3. 베타를 다시 시도하기 전에 **MSAA와 TAA를 끄고**, 더 낮은 3D 해상도나 4x부터 시작하세요.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>"렌더링 한계를 2X로 되돌림: 지난 게임이 정상적으로 종료되지 않음"

렌더링 한계 베타가 켜진 상태에서 게임이 닫혔거나 튕겼기 때문에, 모드가 안전을 위해 2x로 되돌렸습니다. 나머지는 모두 설정한 그대로입니다. 베타는 [그래픽](Graphics-ko) 페이지에서 다시 켤 수 있습니다. 자꾸 일어난다면 [위의 항목](#the-game-froze-after-i-changed-a-graphics-setting)을 보세요.

## <a name="the-mod-shows-the-wrong-language"></a>모드의 언어가 다름

모드는 게임 자체의 설정에서 고른 언어를 씁니다. 거기서 바꾸면 모드가 바로 따라갑니다. 내 언어의 문구가 이상하다면 [번역](Translations-ko)을 보세요.

## <a name="the-mod-stopped-working-after-a-game-update"></a>게임 업데이트 뒤에 모드가 작동하지 않음

모드 없이 플레이하려면 모드를 제거하고(설치 프로그램 → **모드 제거**, 또는 `uninstall.bat`) 새 게임 버전을 적어서 [issue를 열어 주세요](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

---

그래도 해결되지 않나요? 모드 버전, 게임 버전, 로그의 `[ModMenu]` 줄을 적어서 [Q&A에서 질문](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)하세요.
