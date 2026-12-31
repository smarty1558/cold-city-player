# Cold City Player

Windows x64에서 게임 음악을 듣고, 루프 이음새를 다듬고, 믹스를 비교할 수 있는 foobar2000 기반 플레이어입니다.

**[Windows 설치 파일 다운로드](https://github.com/smarty1558/cold-city-player/releases/latest/download/ColdCity-Setup-win-x64.exe)**　[업데이트 내역과 검증 파일](https://github.com/smarty1558/cold-city-player/releases/latest)　[설치·복원 안내](release/guide.md)

![인트로에서 반복이 끝나는 OUT과 메인으로 넘어가는 전환 핀을 따로 지정한 루프 체크 화면](docs/screens/loop.png)

## 처음 실행하기

1. **ColdCity-Setup-win-x64.exe**를 내려받고 설치 폴더를 선택하세요. 기존 foobar2000과 따로 쓸 수 있습니다.
2. 인터넷을 연결하고 **설치**를 누르세요. 기본 선택을 유지하면 약 1.95 GB를 추가로 받습니다. 설치와 임시 파일을 위해 7 GB의 여유 공간을 권장합니다.
3. **실행**을 누르세요. 다음부터는 바탕 화면의 Cold City Player 또는 설치 폴더의 **ColdCity.exe**를 사용하세요.
4. 음악 파일을 더블클릭해 이 플레이어로 열려면 안내 창에서 형식을 고르고 **Windows에서 설정**을 누르세요. Windows에서 원하는 형식에 **Cold City Player**를 지정하세요. 나중에는 **메뉴 → 기본 앱과 파일 연결**에서 바꿀 수 있습니다.

**1.18.7**에서는 다른 창으로 전환할 때 재생 바 양옆과 아래에 밝은 띠가 남던 문제를 수정했습니다. 통합 제목줄을 사용하는 일반 창에 적용됩니다.

**1.18.6**에서는 곡을 넘기거나 다른 곡을 더블클릭할 때 창 상단의 통합 제목줄이 깜빡이는 현상을 줄였습니다.

**1.18.5**부터 재생 순서가 무작위 또는 곡 셔플이면 아카이브에서 CD나 앨범을 더블클릭할 때도 시작 곡을 무작위로 고릅니다. 특정 곡을 선택하면 그 곡부터 재생합니다.

1.18.1 이상에서 자동 업데이트를 켜 둔 경우 재설치할 필요가 없습니다. **종료 후 자동 설치**가 표시되면 트레이에서도 종료하세요.

설치와 자동 업데이트에는 GitHub 계정이나 이메일이 필요 없습니다. 기존 표준판에 적용하려면 [ZIP 설치 방법](release/guide.md)을 따르세요. 릴리스에 표시되는 **Source code**는 이 안내 저장소의 사본입니다.

## 음악 검수

탐색기에서 원하는 재생목록이나 검수 화면에 파일을 끌어 놓으세요. **03 분석**에 두 파일을 함께 놓으면 첫 파일은 A, 다음 파일은 B에 들어갑니다. **시간 맞춤**으로 위치를 일치시킬 수 있습니다. **루프 체크**에서는 각 원음을 인트로·메인·엔딩 칸에 바로 놓을 수 있습니다.

| 하고 싶은 일 | 플레이어에서 여는 곳 |
| --- | --- |
| 인트로, 반복, 전환 지점을 한 샘플씩 조정하기 | 03 분석 → 루프 체크 → 간단 루프 |
| 전환과 꼬리 길이를 여러 트랙으로 편집하기 | 03 분석 → 루프 체크 → 타임라인 |
| 기준곡과 음량을 맞추고 블라인드로 듣기 | 03 분석 → A/B 비교 |
| 구간 음량, True Peak와 납품 전 오류 확인하기 | 03 분석 → 납품 검사 |

[루프·계측·A/B 사용법](docs/guide-118-ko.md)　[타임라인 편집](docs/timeline.md)

<details>
<summary>A/B 비교와 라우드니스 화면 보기</summary>

![시험 신호 두 개의 라우드니스와 True Peak를 표시하는 A/B 비교 화면](docs/screens/monitor.png)

</details>

## AI 계정 연결

상단 **메뉴 → AI 연결**에서 ChatGPT 또는 Claude를 선택하세요. 각 서비스의 공식 도구로 로그인합니다. Claude를 선택하면 **Claude 모델**에서 계정 기본값, Sonnet, Opus, Haiku를 고를 수 있습니다. 사용 가능 모델과 한도는 계정에 따라 달라집니다. [로그인 방법과 전송 범위](release/guide.md#ai-계정-연결)

재생과 로컬 오디오 검수는 AI 계정 없이 쓸 수 있습니다.

## 건의함

**[기능 건의](https://github.com/smarty1558/cold-city-player/issues/new?template=suggestion.yml)**　[오류 제보](https://github.com/smarty1558/cold-city-player/issues/new?template=bug.yml)　[접수 목록](https://github.com/smarty1558/cold-city-player/issues)

플레이어 상단의 말풍선도 이곳으로 연결됩니다. 오류가 나면 **말풍선 우클릭 → 진단 기록 저장**으로 이 PC에만 기록을 저장할 수 있습니다. 자동으로 전송하지 않습니다. 글을 쓰려면 GitHub 로그인이 필요합니다. 모든 글과 첨부 파일은 공개됩니다. 공유 내용을 먼저 확인하고 계정 정보, 개인 경로, 음원, 프로필이나 원본 로그는 올리지 마세요.

[설치에 사용하는 프로그램과 라이선스](THIRD_PARTY.md)
