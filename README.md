# AnyThingISee

Windows와 Apple Silicon에서 사용하는 로컬 디스어셈블러·디컴파일러입니다.
현재 Free Edition을 무료로 제공합니다. 다운로드 화면의 버전과 Preview 표시를 확인하십시오.

**[Windows x64 바로 다운로드](https://kkinomalo.com/api/download/anythingisee/windows-x64)** · **[Mac Apple Silicon 바로 다운로드](https://kkinomalo.com/api/download/anythingisee/macos-arm64)**

[다운로드·설치 안내](https://kkinomalo.com/ko/download) · [릴리스 및 변경 사항](https://github.com/kkinomalo/AnyThingISee-releases/releases) · [현재 버전·파일 크기·SHA-256](downloads/current.json)

다운로드 링크는 검증된 같은 버전의 Windows·Mac 설치 파일로 연결됩니다. 새 버전이 게시되면 링크 주소를 바꾸지 않아도 갱신됩니다.

이 저장소에는 설치 파일, 공개 다운로드 정보, 사용 안내와 약관만 공개합니다. AnyThingISee의 개발 소스와 빌드 저장소는 비공개입니다. GitHub의 `Source code (zip)` 또는 `Source code (tar.gz)`는 이 배포 저장소의 문서·메타데이터이며 프로그램 소스가 아닙니다.

설치 파일에는 실행에 필요한 스크립트와 화면 리소스가 포함됩니다. 소스 비공개 사용권이 배포된 모든 파일을 열어볼 수 없게 만드는 것은 아닙니다.

## 지원 환경

| 항목 | 지원 |
| --- | --- |
| Windows | Windows 10/11 x64, .NET Framework 4.6.2 이상, WebView2 Runtime |
| Mac | Apple Silicon, macOS 15 이상 |
| 기본 분석 대상 | x64 PE 및 ELF |
| 인터페이스 | 영어·한국어·일본어 |
| 별도 Ghidra·Java 설치 | 필요 없음 |

Apple Silicon에서 실행된다는 뜻이 ARM64/Mach-O 분석까지 지원한다는 뜻은 아닙니다. 세부 지원 범위와 미해결 사항은 각 릴리스를 참고하십시오.

## 설치

Windows에서는 EXE를 실행하고 언어 선택 → Free Edition 사용권 동의 → 설치를 진행합니다. WebView2가 필요하다는 안내가 나오면 [Microsoft의 Evergreen Runtime x64](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)를 설치하십시오. 설치 프로그램이 런타임을 임의로 내려받지는 않습니다.

Mac에서는 PKG를 열고 안내에 따라 설치합니다. 현재 Preview는 Developer ID 서명·공증 전입니다. 신뢰하는 다운로드가 개발자 확인 문제로 차단되면 열기를 한 번 시도한 뒤 **시스템 설정 → 개인정보 보호 및 보안 → 확인 없이 열기**를 사용할 수 있습니다. [Apple의 실행 안내](https://support.apple.com/102445)를 참고하십시오. Mac 파일 드래그 앤 드롭은 알려진 문제이므로 **파일 열기** 버튼을 사용하십시오.

## 처음 사용하기

1. **Open file / 파일 열기**에서 분석할 파일을 선택합니다. 파일을 열어 분석하는 동작 자체는 대상 프로그램을 실행하지 않습니다.
2. 함수 목록에서 함수를 선택하고 **C 의사코드**, **어셈블리**, **그래프**를 확인합니다.
3. 연결된 함수 이름으로 이동하거나 데이터 이름에서 원본 바이트를 확인합니다.
4. 명령어를 선택해 **패치**를 열고 변경 내용을 확인합니다. 패치 결과는 별도 파일로 내보냅니다.
5. **설정**에서 언어와 표시 옵션을 바꾸고 **도움말**에서 기능과 단축키를 검색합니다.

## 복원 결과와 검증 범위

릴리스에는 C 표현 개선, 원본/복원 코드 비교, 함수·데이터 이동 및 패치 검사 결과를 기록합니다. 유한한 입력에서 검사를 통과한 것이 모든 프로그램의 완전한 복원을 보장하지는 않습니다. 일부 콜백 인자·반환형에는 추가 타입 근거가 필요합니다. 중요한 판단은 연결된 원본 어셈블리와 함께 확인하십시오.

문제 제보는 [Issues](https://github.com/kkinomalo/AnyThingISee-releases/issues)에 제품 버전, 운영체제, 재현 순서와 오류 내용을 적어 주십시오. 비공개 바이너리, 자격 증명, 플래그 또는 개인정보는 공개 이슈에 첨부하지 마십시오.

## 사용권

개인과 조직 모두 업무·상업적 목적을 포함해 현재 Free Edition을 무료로 사용할 수 있습니다. 자체 소스는 비공개 사용권을 따릅니다. 향후 유료 에디션은 별도 조건으로 제공할 수 있지만 현재 무료 버전의 사용권을 소급해서 유료화하지 않습니다.

[한국어 약관](licenses/AnyThingISee-Free-ko.txt) · [English license](licenses/AnyThingISee-Free-en.txt) · [日本語の利用規約](licenses/AnyThingISee-Free-ja.txt) · [외부 구성요소 고지](THIRD-PARTY-NOTICES.md)

외부 구성요소에는 각각의 라이선스가 적용되며 해당 문서는 설치 파일에도 포함됩니다.

## 파일 무결성

설치 파일의 SHA-256은 [현재 다운로드 정보](downloads/current.json) 및 해당 릴리스의 `SHA256SUMS.txt`에 있습니다. 내려받은 파일의 해시와 비교하십시오.

Windows PowerShell:

```powershell
Get-FileHash -LiteralPath '설치파일의 전체 경로.exe' -Algorithm SHA256
```

Mac Terminal:

```sh
shasum -a 256 '/설치파일의 전체 경로.pkg'
```

## English quick start

Download the Windows x64 EXE or Apple Silicon PKG above, accept the Free Edition agreement, and open an x64 PE or ELF from the app. Select a function to inspect linked C, assembly and graph views. Patch export writes a separate file. English, Korean and Japanese interfaces are available.

Current preview installers are unsigned; the Mac package is not notarized. macOS 15+ is required. Use Open File on Mac because file drag-and-drop remains a known issue. Consult the release notes for validation scope and remaining inference limitations. The proprietary application source remains private; third-party components retain their licenses.
