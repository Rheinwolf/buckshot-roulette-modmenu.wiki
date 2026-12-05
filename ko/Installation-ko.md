<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · **한국어** · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 이 페이지는 AI의 도움을 받아 영어에서 번역되었습니다. 기준은 [영어 원문](Installation)이며, 내용이 다르면 영어 원문이 우선합니다. 수정 제안은 언제나 환영합니다: [도움을 주는 방법](Translations-ko#help-with-the-translations).

> [!IMPORTANT]
> 항상 [최신 릴리스](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)를 사용하세요. 기록을 온전히 남기기 위해 예전 버전도 모두 GitHub에 남아 있지만, 그 설치 프로그램에는 알려진 보안 문제가 있습니다: [예전 버전의 알려진 문제](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ko/SECURITY.md#known-problems-in-older-versions)를 보세요.

## <a name="requirements"></a>필요한 것

- Buckshot Roulette, **Windows의 Steam판**(V2.2.0에서 테스트함).
- 직접 보유한 게임. 모드에는 게임 파일이 들어 있지 않습니다.

## <a name="install-with-the-setup-easiest"></a>설치 프로그램으로 설치(가장 쉬움)

1. [최신 릴리스](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)에서 `buckshot-roulette-modmenu-vX.Y.Z-setup.exe`를 다운로드해 실행하세요.
2. 설치 프로그램이 다른 Steam 라이브러리에 있는 경우까지 포함해 게임을 스스로 찾습니다. "Buckshot Roulette를 자동으로 찾지 못했습니다."라고 나오면 **변경...을** 클릭하고 게임 폴더의 `Buckshot Roulette.exe`를 고르세요. 폴더 찾는 법: Steam에서 Buckshot Roulette를 오른쪽 클릭 → **관리** → **로컬 파일 보기**.
3. **설치**를 클릭하세요. "완료!"가 나오면 **게임 시작**을 클릭하고(또는 Steam에서 시작하고) **F1**을 누르세요. 설치 프로그램은 바로 닫아도 됩니다. 계속 열어 둘 필요가 없습니다.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="게임을 찾아 설치할 준비가 된 설치 프로그램">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="설치가 끝난 설치 프로그램: 게임을 시작하고 F1을 누르세요">
</p>

이제 게임 메인 메뉴의 왼쪽 아래, 게임 버전 뒤에 `- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`(설치한 모드 버전 포함)가 표시됩니다.

설치 프로그램은 게임에서 쓰는 언어로 열립니다(아직 게임을 실행한 적이 없으면 Windows 언어). 오른쪽 위의 지구본 버튼으로 16개 언어를 모두 전환할 수 있습니다.

설치 프로그램은 키보드로도 쓸 수 있습니다: **Tab**으로 버튼 사이를 이동하고, **Enter**로 주 작업을 실행하고, **Esc**로 창을 닫습니다.

### <a name="windows-protected-your-pc"></a>"Windows의 PC 보호"

설치 프로그램에는 코드 서명이 없어서 Windows SmartScreen이 처음에 막을 수 있습니다. **추가 정보**를 클릭한 뒤 **실행**을 클릭하세요. 브라우저도 파일을 보관할지 물어볼 수 있습니다.

파일이 진짜인지 확인하려면 체크섬을 [릴리스 노트](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)의 SHA256과 비교하세요:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

설치 프로그램의 소스 코드는 저장소의 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)이고, 문구는 [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs)에 있습니다. exe를 실행하고 싶지 않다면 아래의 zip 파일을 쓰세요.

### <a name="no-write-access-to-the-game-folder"></a>"게임 폴더에 쓰기 권한이 없습니다."

Steam은 흔히 `C:\Program Files (x86)`에 설치되어 있고, 여기에는 관리자 권한이 필요합니다. 그러면 설치 프로그램이 **관리자 권한으로 실행** 버튼을 보여 줍니다: 클릭하고 Windows의 확인 창에서 승인하세요.

## <a name="install-with-the-zip-installbat"></a>zip 파일로 설치(install.bat)

1. [최신 릴리스](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)에서 `buckshot-roulette-modmenu-vX.Y.Z.zip`을 다운로드해 압축을 푸세요.
2. **`install.bat`을** 더블 클릭하세요. 다른 Steam 라이브러리에 있는 경우까지 포함해 Steam 설치 위치를 스스로 찾습니다.
3. 게임을 시작하고 **F1**을 누르세요.

### <a name="installbat-cant-find-the-game"></a>install.bat이 게임을 찾지 못함

PowerShell에서 설치 프로그램을 실행하고 `Buckshot Roulette.exe`가 있는 폴더를 지정하세요:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat이 "No write access to the game folder"라고 표시함

`install.bat`을 오른쪽 클릭하고 **관리자 권한으로 실행**을 고르세요.

## <a name="what-the-installers-change"></a>설치 프로그램이 바꾸는 것

설치 프로그램과 `install.bat`은 정확히 같은 일을 합니다:

| 위치 | 파일 | 설명 |
|---|---|---|
| 게임 폴더 | `mods\buckshot_modmenu.gd` | 모드 본체. |
| 게임 폴더 | `override.cfg` | 시작할 때 모드를 불러오라고 게임에 알려 줍니다. |
| 게임 폴더 | `override.cfg.bak` | 이미 `override.cfg`가 있었던 경우에만: 원래 파일이며, 제거할 때 복원됩니다. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | 모드 설정. 옵션을 바꾸면 만들어집니다. |

게임 파일은 하나도 바뀌지 않고, 아무것도 다운로드하지 않으며, PC의 다른 어떤 것도 건드리지 않습니다. 안전을 위해 게임 폴더, `mods` 폴더 또는 이 파일 중 하나가 링크(심볼릭 링크, 정션 또는 하드 링크)이면 둘 다 작업을 거부하고, 작업하는 동안 폴더를 열어 두므로 다른 곳에 쓰도록 방향을 바꿀 수 없습니다.

## <a name="update"></a>업데이트

최신 설치 프로그램을 다운로드해 실행하세요: 설치된 버전을 보여 주고 **X.Y.Z 버전으로 업데이트**를 제안합니다. 또는 새 zip 파일을 다운로드해 `install.bat`을 다시 실행하세요. 어느 쪽이든 모드 파일만 바뀌고 설정은 그대로 남습니다.

## <a name="uninstall"></a>제거

설치 프로그램을 실행해 **모드 제거**를 클릭한 뒤 **예, 제거합니다**를 클릭하세요. 또는 zip 파일의 **`uninstall.bat`을** 더블 클릭하세요. 둘 다 `override.cfg`를 제거하고(이 모드가 쓴 경우에만), 백업한 `override.cfg`를 복원하며, 모드 파일, 모드 설정, 디버그 로그를 삭제합니다.

직접 하려면: 게임을 닫고 게임 폴더의 `override.cfg`와 `mods\buckshot_modmenu.gd`를 삭제하세요.

## <a name="manual-installation"></a>수동 설치

1. 게임 폴더(`Buckshot Roulette.exe`가 있는 곳)에 `mods` 폴더를 만들고 거기에 `mods/buckshot_modmenu.gd`를 복사하세요.
2. exe 옆에 `override.cfg` 파일을 만드세요(BOM 없는 UTF-8). 경로는 **절대 경로**여야 하고 슬래시 `/`를 써야 합니다:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

다른 모드의 `override.cfg`가 이미 있다면 파일을 바꾸지 말고 그 `[autoload]` 섹션에 `BuckshotModMenu=...` 줄을 추가하세요.

그래도 안 되나요? [문제 해결](Troubleshooting-ko)을 보거나 [Q&A에서 질문](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)하세요.
