<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · **한국어** · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 이 페이지는 AI의 도움을 받아 영어에서 번역되었습니다. 기준은 [영어 원문](Translations)이며, 내용이 다르면 영어 원문이 우선합니다. 수정 제안은 언제나 환영합니다: [도움을 주는 방법](Translations-ko#help-with-the-translations).

모드는 게임이 실행 중에 바뀌더라도 **게임 자체의 언어 설정**을 자동으로 따라갑니다. 따로 설정할 것은 없습니다.

## <a name="supported-languages"></a>지원하는 언어

| 언어 | 게임 안의 코드 |
|---|---|
| 영어 | `EN` |
| 에스토니아어 | `EE` |
| 러시아어 | `RU` |
| 스페인어(라틴 아메리카) | `ES LATAM` |
| 스페인어(스페인) | `ES` |
| 프랑스어 | `FR` |
| 이탈리아어 | `IT` |
| 일본어 | `JA` |
| 한국어 | `KO` |
| 폴란드어 | `PL` |
| 포르투갈어 | `PT` |
| 독일어 | `DE` |
| 튀르키예어 | `TR` |
| 우크라이나어 | `UA` |
| 중국어 간체 | `ZHS` |
| 중국어 번체 | `ZHT` |

나중에 게임이 모드가 모르는 언어를 쓰면 모드는 영어로 바뀝니다.

## <a name="the-setup"></a>설치 프로그램

설치 프로그램 창도 같은 16개 언어를 지원합니다. 열릴 때 다음 순서로 언어를 고릅니다:

1. 게임에서 설정한 언어(게임의 옵션 파일에서 읽습니다. 설치 프로그램은 이 파일을 바꾸지 않습니다),
2. 아직 게임을 실행한 적이 없으면: Windows 표시 언어,
3. 그 밖에는 영어.

오른쪽 위의 지구본 버튼으로 마우스나 키보드(Tab으로 버튼까지 이동, Enter, 방향키, Enter)로 언제든 언어를 바꿀 수 있습니다. `install.bat`과 `uninstall.bat`은 영어로만 나옵니다.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="영어로 된 설치 프로그램, 16개 언어 목록을 연 상태">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="같은 설치 프로그램을 일본어로">
</p>

번역은 가능한 한 게임 자체의 용어를 씁니다. 예를 들어 실탄과 공포탄, 딜러, 인버터, "Double or Nothing"입니다. 치트와 모드 페이지의 아이템 이름은 게임 자체의 번역에서 그대로 가져왔습니다. 모드는 게임 자체의 글꼴을 쓰므로 이 언어들은 모두 제대로 표시됩니다.

## <a name="this-wiki-and-the-documentation"></a>이 위키와 문서

이 위키와 저장소의 문서(README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md, CODE_OF_CONDUCT.md)는 같은 16개 언어로 읽을 수 있습니다: 각 페이지 위쪽의 언어 바나 사이드바의 목록을 쓰세요. 저장소에서는 번역이 [`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations) 폴더에 언어마다 폴더 하나씩 들어 있습니다. 이 번역들은 AI의 도움으로 만들어졌습니다. 영어가 계속 기준 버전입니다: 번역과 내용이 다르면 영어 페이지가 맞습니다.

## <a name="help-with-the-translations"></a>번역 돕기

번역은 이 모드를 위해 쓴 것이며 아직 원어민의 확인을 받지 않았습니다. 이 언어들 중 하나를 할 줄 아는 분의 도움을 진심으로 환영합니다:

- **짧은 피드백:** [번역 피드백 스레드](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3)에 답글을 남겨 주세요.
- **구체적인 수정:** issue 양식 [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml)를 쓰세요.
- **큰 변경:** pull request를 열어 주세요. 모드의 문구는 `mods/buckshot_modmenu.gd` 끝부분의 `STRINGS` 표에, 설치 프로그램의 문구는 `setup/Strings.cs`에 있습니다. [CONTRIBUTING.md의 번역 규칙](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ko/CONTRIBUTING.md#translations)을 보세요.
- **위키와 문서:** 위키는 협력자만 편집할 수 있으므로, 위키 페이지는 Translation fix 양식에 페이지 이름을 적어서 알려 주세요. 저장소 문서는 `translations` 안의 그 파일만 바꾸는 pull request를 열어 주세요. [CONTRIBUTING.md의 문서 부분](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ko/CONTRIBUTING.md#the-documentation)을 보세요.

issue, 토론, pull request는 여러분의 언어로 써도 됩니다.
