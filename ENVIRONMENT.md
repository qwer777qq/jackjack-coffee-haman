# 환경설정·의존성 안내

이 묶음은 MD 지시문입니다. 다운로드만으로 로그인·API 연결·모델 설치·영상 생성·게시가 실행되지 않습니다.

## 경로 바꾸기

문서의 경로는 공유를 위한 예시입니다. 사용 중인 PC의 실제 경로로 바꾼 뒤 명령을 실행하세요.

|문서 예시|사용자가 지정할 값|
|---|---|
|`C:/Work/JackjackCoffee`|짹짹커피 프로젝트 폴더|
|`C:/Work/netflix`|영상 제작 저장소 체크아웃|
|`C:/Users/YOUR_USER/.codex/skills`|설치된 스킬 폴더|
|`C:/Users/YOUR_USER/.codex/repos`|로컬 도구 저장소 폴더|
|`C:/Users/YOUR_USER/AppData/Local/PortalSearchCollector/runtime/Scripts/python.exe`|기존 검색 수집기의 검증된 Python|
|`C:/Work/JackjackCoffee/assets/jackjack-haman-15s-v9.mp4`|사용자가 별도로 제공한 승인 영상|

PowerShell에서 사용 가능한 기본값 예시:

```powershell
$projectRoot = 'C:/Work/JackjackCoffee'
$skillsRoot = Join-Path $env:USERPROFILE '.codex/skills'
$kwPython = Join-Path $env:LOCALAPPDATA 'PortalSearchCollector/runtime/Scripts/python.exe'
$kwRunner = Join-Path $skillsRoot 'goni-keyword/scripts/run.py'

# 설치 경로 확인 후 현재 도움말 조회
Test-Path -LiteralPath $kwPython
Test-Path -LiteralPath $kwRunner
# 위 두 값이 True이고 사용 환경이 준비된 경우에만 실행
# & $kwPython -X utf8 $kwRunner --help
```

문서 속 명령의 `[새 작업 폴더]`, `[주제]`, `YOUR_USER` 등은 실행 전 교체해야 합니다. 검색 환경과 영상 제작 환경의 Python·모델·의존성은 서로 다를 수 있습니다.

## 스킬·코드·인증

- 로컬 `.codex/skills`의 설치 스킬은 이 문서 ZIP에 자동으로 포함되지 않습니다. 해당 운영 환경에서 적용 가능한 스킬을 읽고, 없는 파일은 접근 가능한 원본과 설치 안내를 확인하세요.
- `qwer777qq/goni-keyword`는 공개 API에서404였으므로 접근 권한이 필요할 수 있습니다. 문서 링크를 안다고 코드 접근이나 검색 키가 제공되는 것은 아닙니다.
- `consolework/platform-keyword-strategy`, `qwer777qq/netflix`, `qwer777qq/muse-pickle-cardnews-studio`의 확인 버전과 역할은 GitHub 안내 문서에 있습니다. 설치·실행 전에 해당 저장소의 이용 조건과 현재 help를 확인하세요.
- 기존 API 인증은 해당 PC의 원래 수집기와 보안 저장소를 통해 사용합니다. 인증 파일·키·토큰을 GitHub나 새 PC로 복사하지 않습니다.
- 승인 영상·사진·로고는 따로 전달받아야 합니다. 공개 참고 영상의 음악·목소리·화면을 내려받아 재현하지 않습니다.

## 공개본에서 일반화한 부분

개인 절대 경로, 내부 관리 ID, 검색봇 신원과 과거 권한 요청 이력은 실행자가 확인하도록 일반화했습니다. 공개 매장명·주소·공식 채널 링크와 운영 기준은 유지했습니다. 예전 로그인 상태를 현재 접근 권한으로 간주하지 않습니다.
