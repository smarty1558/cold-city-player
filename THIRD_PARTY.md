# 구성 프로그램과 라이선스

Cold City Player는 Windows x64용 foobar2000에 재생, 검수, 편집 도구를 더하는 독립 프로젝트입니다. 아래 프로그램은 각 저작권자와 배포처의 이용 조건을 따릅니다.

## 설치 파일에 포함하는 자료

| 프로그램 | 배포 자료와 이용 조건 |
| --- | --- |
| [foobar2000 2.26.5](https://www.foobar2000.org/) | [배포 조건](https://www.foobar2000.org/license)에 따라 원본 설치 파일을 사용합니다. |
| [Node.js 24.24.0](https://nodejs.org/dist/v24.24.0/) | [저작권 및 라이선스](https://github.com/nodejs/node/blob/v24.24.0/LICENSE) |
| [7-Zip 26.06](https://www.7-zip.org/) | [라이선스 원문](licenses/7-Zip.txt) · [소스 코드와 배포 파일](https://github.com/ip7z/7zip/releases/tag/26.06). GNU LGPL 및 일부 코드의 별도 조건이 적용됩니다. |
| [RhinE Audio Archive 2.4.4](https://github.com/ericzhang12111-cell/RhinE/releases/tag/v2.4.4) | [MIT 라이선스](https://github.com/ericzhang12111-cell/RhinE/blob/a3e7e45de908928fb7a9a95576d4c0b493862d6f/LICENSE). 포함 폰트의 별도 라이선스를 유지합니다. |

설치 폴더의 `profile/cold-city-data/licenses`에서 관련 고지와 배포처를 확인할 수 있습니다. `profile/themes/audio-archive/licenses`에는 foobar2000 SDK, Columns UI SDK, Signalsmith, libarchive 및 테마의 고지문이 포함됩니다.

## 선택과 설치 방식에 따라 직접 내려받는 도구

- 플레이어 구성요소로 [Columns UI](https://github.com/reupen/columns_ui), [JSplitter](https://github.com/dima-lur/jsplitter), [Waveform Minibar (mod)](https://www.foobar2000.org/components/view/foo_wave_minibar_mod), [YouTube Source](https://fy.3dyd.com/)를 사용합니다.
- 재생과 로컬 파일 처리에 [FFmpeg](https://www.gyan.dev/ffmpeg/builds/)와 [yt-dlp](https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE)를 사용합니다. 권한이 있는 콘텐츠에만 사용하세요.
- 가사 싱크를 선택하면 [Python](https://www.python.org/), [faster-whisper](https://github.com/SYSTRAN/faster-whisper) 및 [음성 인식 모델](https://huggingface.co/Systran/faster-whisper-medium)을 사용합니다.
- ChatGPT 연결에는 [Codex](https://github.com/openai/codex/blob/main/LICENSE)를 사용합니다. Claude 연결은 사용자 PC에서 [공식 Claude Code](https://code.claude.com/docs/en/setup)를 원본 그대로 실행합니다. [사용 조건과 인증 방식](https://code.claude.com/docs/en/legal-and-compliance)은 Anthropic 안내를 확인하세요.
