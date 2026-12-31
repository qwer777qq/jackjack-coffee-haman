# GitHub 버전·로컬 실행 정보


## 2026-12-31 원격 메타데이터 재확인

확인 시각: 2026-12-31 11:46 KST 무렵. 인증된 GitHub CLI/API로 아래 원격 메타데이터를 읽었다. 이 확인은 코드를 새로 실행·설치하거나 모든 로컬 체크아웃을 재검증한 것이 아니다.

|저장소|확인 결과|
|---|---|
|qwer777qq/netflix|원격 HEAD `4251e3450f4d17817ec22b595de76148b0823596`|
|qwer777qq/muse-pickle-cardnews-studio|원격 HEAD `4741db6375602fd39b3232da04ab5abf4cd7aa58`|
|consolework/platform-keyword-strategy|원격 HEAD `c5b0a945cf01a7d23319c8868d194623154244eb`|
|qwer777qq/goni-keyword|권한 있는 계정에서 비공개 저장소의 존재 확인. 이번에는 원격 HEAD·코드를 가져오지 않음|

고니 키워드의 과거 공개 API404는 저장소 부재를 뜻하지 않는다. 일반 공개 독자는 접근 권한이 필요하다. 아래 `5764c86...`은2026-12-30에 확인한 로컬 HEAD이며 이번 원격 최신값으로 쓰지 않는다. 비공개 코드·인증값은 이 공개 배포에 포함하지 않는다.

## 2026-12-30의 기존 로컬·고정 링크 확인 기록


확인: 2026-12-30 17:56 KST. 공개 GitHub REST API의 저장소 기본 브랜치·커밋과 로컬 Git 상태를 읽기 전용으로 확인했다. 저장소 수정·업데이트·모델 설치·생성은 하지 않았다.

| 역할 | GitHub | 확인한 SHA | 확인 범위 |
|---|---|---|---|
|고니 키워드|[qwer777qq/goni-keyword](https://github.com/qwer777qq/goni-keyword)|`5764c86e5efb5d1eedf2ffd0dddd10dfe591bbed`|공개 API 404로 원격 최신 미확인. 로컬 HEAD이며 작업 트리 변경 없음|
|플랫폼 키워드 전략|[consolework/platform-keyword-strategy](https://github.com/consolework/platform-keyword-strategy)|`c5b0a945cf01a7d23319c8868d194623154244eb`|공개 API main과 로컬 HEAD 일치, 작업 트리 변경 없음|
|영상 제작|[qwer777qq/netflix](https://github.com/qwer777qq/netflix)|`4251e3450f4d17817ec22b595de76148b0823596`|공개 API main과 로컬 HEAD 일치, 작업 트리 변경 없음|
|뮤즈·피클|[qwer777qq/muse-pickle-cardnews-studio](https://github.com/qwer777qq/muse-pickle-cardnews-studio)|`4741db6375602fd39b3232da04ab5abf4cd7aa58`|공개 API main 확인. 설치 vendor 전체 바이트 일치는 미검증|

## 파일 존재를 확인한 고정 링크

- [영상 cinematic-kit 스킬](https://github.com/qwer777qq/netflix/blob/4251e3450f4d17817ec22b595de76148b0823596/video/cinematic-kit/SKILL.md)
- [영상 showhost-kit 스킬](https://github.com/qwer777qq/netflix/blob/4251e3450f4d17817ec22b595de76148b0823596/video/showhost-kit/SKILL.md)
- [뮤즈·피클 맛집 프롬프트01](https://github.com/qwer777qq/muse-pickle-cardnews-studio/blob/4741db6375602fd39b3232da04ab5abf4cd7aa58/video/prompts/01.md)
- [플랫폼 키워드 전략 스킬](https://github.com/consolework/platform-keyword-strategy/blob/c5b0a945cf01a7d23319c8868d194623154244eb/skill/SKILL.md)

위 파일들의 고정 커밋 경로 존재를 공개 API로 확인했다. 이번 문서 작성이 각 파일의 모든 코드를 실행·감사했다는 뜻은 아니다. 아래 역할·명령은 설치 스킬과 기존 실행 인계를 바탕으로 정리했으며 실제 실행 시 help를 다시 읽는다.

## 저장소별 역할

### 고니 키워드

- 정본: https://github.com/qwer777qq/goni-keyword
- 로컬: `C:/Users/YOUR_USER/.codex/repos/goni-keyword`
- 진입점: `C:/Users/YOUR_USER/.codex/skills/goni-keyword/scripts/run.py`
- 역할: volume·related·benchmark·content·social·research 및 상태 점검의 공용 요청 라우팅.
- 현재 권한 있는 계정에서 비공개 저장소의 존재만 재확인했다. 과거 로컬 SHA와 현재 원격 HEAD 검증을 분리하며 일반 공개 접근을 보장하지 않는다.
- 검색 계정의 토큰이 있다고 게시 계정 권한까지 있다고 보지 않는다.

### 플랫폼 키워드 전략

- 정본: https://github.com/consolework/platform-keyword-strategy
- 로컬: `C:/Users/YOUR_USER/.codex/repos/platform-keyword-strategy`
- 실행 래퍼: `C:/Users/YOUR_USER/.codex/skills/platform-keyword-strategy/scripts/run_with_local_keys.py`
- 역할: 공급자별 원문·검색 의도·태그 후보를 묶어 채널 전략에 사용.
- `google` 자동완성은 Google Ads 월 검색량이 아니다. 구현되지 않은 공급자를 연결 완료로 설명하지 않는다.
- 무료 범위·유료 Apify 경로·실제 플랫폼 API를 구분한다. 기본은 요청 범위의 무료 소스다.

### Netflix 이름의 사용자 영상 저장소

- 정본: https://github.com/qwer777qq/netflix
- 로컬: `C:/Work/netflix`
- 읽을 파일: `video/cinematic-kit/SKILL.md`, `video/cinematic-kit/references/quality.md`, `video/LOCAL_DIRECTOR.md`, `video/GENERATION.md`, 필요 시 `video/showhost-kit/SKILL.md`.
- 역할: 실제 자산·컷·음성·자막 조립, 장면 생성 경로 확인, 색·음성·출력 검수.
- 인물 없는 영상의 sequence 경로와 원테이크·실제 시연의 showhost 경로는 작업에 맞춰 선택한다. 쇼호스트·강의 템플릿을 카페 기본값으로 강제하지 않는다.
- 4K 출력과 네이티브4K, 10비트SDR와 HDR, 모델 설치와 실제 추론, 기술 검사와 실제 청취를 구분한다.
- 이전 기록의 `1ed6bee`·`c7f2e2c`는 과거 버전이다. 이번 확인은 `4251e345`이며 당시 로컬 변경은 없었다. 이후 다시 달라질 수 있다.

### 뮤즈·피클

- 정본: https://github.com/qwer777qq/muse-pickle-cardnews-studio/tree/main/video/prompts
- 로컬 스킬: `C:/Users/YOUR_USER/.codex/skills/muse-pickle-video/SKILL.md`
- 설치 vendor: `C:/Users/YOUR_USER/.codex/skills/muse-pickle-video/vendor/video`
- 역할: 분야별 콘티·카메라 프리셋·키프레임·후보 클립 조립.
- 맛집 프롬프트의 예시 인물·메뉴·가격·공간·과거 조회수는 짹짹의 사실이 아니다.
- motion.py의2D 이동, still 백엔드, 디졸브만으로 실제 피사체 동작을 새로 만들었다고 하지 않는다. 사용 가능한 실제 생성 백엔드와 영상 소스를 확인한다.

## 실행 전 읽기 전용 확인

```powershell
$filmRepo = 'C:/Work/netflix'
git -C $filmRepo rev-parse HEAD
git -C $filmRepo status --short

$kwPython = 'C:/Users/YOUR_USER/AppData/Local/PortalSearchCollector/runtime/Scripts/python.exe'
$kwRunner = 'C:/Users/YOUR_USER/.codex/skills/goni-keyword/scripts/run.py'
& $kwPython -X utf8 $kwRunner --help

# 영상 엔진은 해당 저장소에서 검증된 Python 환경을 선택한 후 실행
# 검색용 kwPython 환경에 영상 의존성이 있다고 가정하지 않는다.
Push-Location -LiteralPath $filmRepo
try {
    python -m video.workflow --help
} finally {
    Pop-Location
}
```

## 영상 조립 명령 템플릿

다음은 기존 인계의 명령 계약이다. 현재 help 확인 및 실제 제작 요청이 선행되어야 한다. 대괄호를 실제 작업 경로로 바꾸고 빈 레시피를 최종 결과로 납품하지 않는다.

```powershell
python -m video.workflow studio-init '[새 작업 폴더]/studio.json' --format shortform
# 생성 레시피에 실제 승인 소스·타임코드·음성·자막을 채운 후
python -m video.workflow studio-run '[새 작업 폴더]/studio.json' --out '[새 작업 폴더]/attempt-1'
python -m video.workflow voice-audit '[최종 MP4 절대 경로]' --out '[새 작업 폴더]/voice-audit.json'
```

키·토큰·DPAPI 파일·개인 음성은 GitHub나 이 문서 묶음에 넣지 않는다. 저장소 링크 제공은 모델·API 이용 권한 또는 유료 사용 승인을 의미하지 않는다.
