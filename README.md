# AnyThingISee

Windows용 로컬 디스어셈블러·디컴파일러. 현재 배포는 **Free Edition 0.1.0 Preview**입니다.

[![Windows x64 설치 파일 다운로드](assets/download-windows.svg)](https://github.com/kkinomalo/AnyThingISee-releases/releases/download/v0.1.0/AnyThingISee-0.1.0-windows-x64-setup.exe)

[설치 파일 직접 다운로드](https://github.com/kkinomalo/AnyThingISee-releases/releases/download/v0.1.0/AnyThingISee-0.1.0-windows-x64-setup.exe) · [릴리스 및 변경 사항](https://github.com/kkinomalo/AnyThingISee-releases/releases/tag/v0.1.0) · [다운로드 무결성 확인](https://github.com/kkinomalo/AnyThingISee-releases/releases/download/v0.1.0/SHA256SUMS.txt)

이 저장소는 설치 파일과 사용 안내를 제공하는 배포 전용 저장소입니다. AnyThingISee 자체 개발 소스는 공개하지 않습니다. GitHub가 자동 생성하는 `Source code (zip)`과 `Source code (tar.gz)`에는 이 저장소의 문서와 약관만 들어 있습니다. 프로그램을 설치하려면 위의 EXE를 받으십시오.

설치 파일에는 실행에 필요한 JavaScript·Python 스크립트와 화면 리소스가 포함되며, 이 파일들은 열어볼 수 있습니다. 자체 소스 비공개 정책이 배포 파일 전체를 읽을 수 없게 만드는 것은 아닙니다.

## 지원 환경

| 항목 | 현재 지원 |
| --- | --- |
| 운영체제 | Windows 10/11 x64 |
| 기본 분석 대상 | x64 PE 및 ELF |
| 인터페이스 | 영어·한국어·일본어 |
| 필요 런타임 | .NET Framework 4.6.2 이상, Microsoft Edge WebView2 Runtime |
| 별도 Ghidra·Java 설치 | 필요 없음 |
| macOS / Apple Silicon | 현재 설치 파일에서 지원하지 않음 |

WebView2가 없다는 안내가 나오면 [Microsoft 공식 WebView2 다운로드](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)에서 **Evergreen Runtime x64**를 설치한 뒤 다시 진행하십시오. 설치 프로그램이 해당 런타임을 자동으로 내려받지는 않습니다.

## 설치

1. 위 다운로드 버튼으로 `AnyThingISee-0.1.0-windows-x64-setup.exe`를 받습니다.
2. 설치 파일을 실행하고 언어를 선택합니다.
3. Free Edition 사용권 계약을 읽고 동의한 뒤 설치합니다.
4. 시작 메뉴에서 **AnyThingISee**를 실행합니다. 바탕화면 바로가기는 설치 중 선택할 수 있습니다.

현재 설치 프로그램에는 코드 서명이 없습니다. 실행 경고가 표시되면 아래 SHA-256과 다운로드 출처를 확인하십시오. 보안 기능을 끄거나 출처가 다른 파일을 실행할 필요는 없습니다.

## 처음 사용하기

1. **Open file / 파일 열기**에서 분석할 파일을 선택하거나 창으로 끌어 놓습니다. 파일을 열어 분석하는 것만으로 대상 프로그램이 실행되지는 않습니다.
2. 왼쪽 함수 목록에서 함수를 선택합니다. **C 의사코드**와 **어셈블리**를 함께 보며 연결된 주소를 확인할 수 있습니다.
3. C 코드의 함수 이름을 두 번 클릭하면 대상 함수로 이동합니다. 데이터 이름을 클릭하면 연결된 파일 바이트를 확인합니다.
4. 이름·메모를 보관하려면 프로젝트를 생성하거나 기존 프로젝트를 엽니다. 변수 이름은 두 번 클릭·우클릭 또는 F2로 편집합니다.
5. 명령어를 선택하고 **패치**를 엽니다. 변경 내용을 확인한 다음 패치 결과를 별도 파일로 내보냅니다. C 줄의 우클릭으로 연결된 명령어의 패치 창을 열 수도 있습니다.
6. **설정**에서 언어와 표시 옵션을 바꾸고, **도움말**에서 그래프·바이트 보기·단축키·내보내기 사용법을 검색할 수 있습니다.

## 이 버전의 상태

이 배포는 Preview입니다. 설치 파일 빌드와 패키지 무결성 확인은 완료했지만 이 설치 파일의 설치·제거 동작과 최신 C 변환 변경에 대한 전체 실행 검증은 완료하지 않았습니다. 디컴파일 결과의 타입, 조건, 호출 인자와 반환값은 중요한 판단 전에 원본 어셈블리와 대조하십시오. 모든 바이너리에서 완전한 복원을 보장하지 않습니다.

문제를 제보할 때는 [Issues](https://github.com/kkinomalo/AnyThingISee-releases/issues)에 제품 버전, Windows 버전, 재현 순서와 오류 내용을 남겨 주십시오. 비공개 바이너리, 자격 증명, 플래그나 개인정보는 공개 이슈에 첨부하지 마십시오.

## 사용권

개인과 조직 모두 업무·상업적 목적을 포함해 현재 Free Edition을 무료로 사용할 수 있습니다. 자체 소스는 비공개 사용권을 따르며 오픈소스로 배포하지 않습니다. 향후 유료 에디션은 별도 조건으로 제공할 수 있지만, 현재 무료 버전의 사용권을 소급해서 유료화하지 않습니다.

[한국어 약관](licenses/AnyThingISee-Free-ko.txt) · [English license](licenses/AnyThingISee-Free-en.txt) · [日本語の利用規約](licenses/AnyThingISee-Free-ja.txt) · [외부 구성요소 고지](THIRD-PARTY-NOTICES.md)

외부 구성요소는 각각의 라이선스를 따르며 해당 문서는 설치 파일에도 포함됩니다.

## 파일 확인

파일명: `AnyThingISee-0.1.0-windows-x64-setup.exe`

SHA-256:

```text
8290fe079527806f8df7a59fcb4bd03a1b9783a4f54bb76e1761e087ce7f2ee6
```

다운로드한 파일은 PowerShell에서 다음처럼 확인할 수 있습니다. 파일 경로는 실제 저장 위치에 맞게 지정하십시오.

```powershell
Get-FileHash -LiteralPath "$env:USERPROFILE\Downloads\AnyThingISee-0.1.0-windows-x64-setup.exe" -Algorithm SHA256
```

## English quick start

Download the Windows x64 installer using the button above, accept the Free Edition agreement, and launch AnyThingISee from the Start menu. Open an x64 PE or ELF, choose a function, and use the linked C/assembly and data views. Projects preserve edits and notes. Patch export writes a separate output file. English, Korean and Japanese interfaces are available in Settings.

This is a preview with no code signature. Installation/removal and the latest decompiler changes have not completed runtime validation. Check important decompiler conclusions against the original instructions. The proprietary application source is not published in this distribution repository; third-party components retain their own licenses.
