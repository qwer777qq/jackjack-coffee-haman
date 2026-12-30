# 검색 API 부서 — 5~50km 상세 프롬프트와 명령

## 복붙 요청문

```text
짹짹커피 함안점의 이번 콘텐츠를 위해 검색 API 조사를 실행해 줘.
소재·주제: [실제 파일·메뉴·질문]
대상 채널: [지정 채널]
요청 부서: [채널 담당명]
기존 결과: [있으면 파일 경로]

공통 API 메모 → api-workflow-router → goni-keyword와 quick-start → title-thumbnail-benchmark → 필요한 플랫폼 전략 스킬 순서로 읽어라.
기존 같은 작업의 최신 결과부터 확인하고 채널·주제·시점이 달라진 부분만 추가 조사해라.
실제 상호·주소 ‘경남 함안군 법수면 주물2길121’를 확인하고 대표 좌표의 출처를 남겨라.
5·10·15·20·25·30·35·40·45·50km 반경 후보를 만들고 후보 지역 좌표와 실제 직선거리로 분류해라. 도로 이동시간은 별도 출처가 있을 때만 기입해라.
반경별 누적 집계인지 거리 구간별 집계인지 명시하고 중복을 관리해라. 권장 출력은 0~5 / 5~10 / … / 45~50km 구간표와 채널별 최종 후보표다.
현재 메뉴 목록을 확인하고 각 메뉴·서비스마다 지역+품목, 지역+방문 목적, 고객 질문형으로 후보를 구성해라. 지역명·메뉴를 조합했다는 이유만으로 검색량이 있다고 가정하지 마라.
월 검색량이 필요한 경우 volume으로 연관어와 함께 조회하고 정확 일치 반환어의 PC·모바일 값을 보존해라. <10·미반환·0·오류를 구분해라.
연관어만 related, 유튜브 조회수 후보 benchmark, 포털 원문 content, SNS 원문 social, 함께 조사하면 research를 선택해라. 모든 명령을 같은 입력에 무조건 반복하지 마라.
같은 고객·고민·형식의 원문을 직접 확인해 제목·첫 화면·전개·CTA를 비교해라. 실제 수치가 없으면 고조회 검증 미완료라고 써라.
채널별 메인1·세부1~3·제목/첫 줄 후보3개·실제 내용의 답·CTA·태그 후보를 작성해라. 블로그·카페10태그, 나머지5태그를 기준으로 지원 기능을 구분해라.
검색 API의 수요·반응 표본으로 추천 알고리즘 내부 가중치나 노출 보장을 만들어내지 마라.
```

## PowerShell 명령

현재 runner의 help에서 volume·related·benchmark·content·social·research·health·doctor와 --department·--keyword·--providers·--request-file·--output-root·--plan을 확인했다. 공급자 이름은 현 스킬의 정확한 값만 사용한다.

```powershell
$kwPython = 'C:/Users/YOUR_USER/AppData/Local/PortalSearchCollector/runtime/Scripts/python.exe'
$kwRunner = 'C:/Users/YOUR_USER/.codex/skills/goni-keyword/scripts/run.py'
$kwDept = '짹짹함안_검색'
$kwQuery = '함안 브런치 카페'

& $kwPython -X utf8 $kwRunner --help
# 요청 라우팅만 점검: 실제 조사 아님
& $kwPython -X utf8 $kwRunner research --department $kwDept --keyword $kwQuery --plan

# 아래는 목적에 맞는 명령 하나부터 선택 실행
& $kwPython -X utf8 $kwRunner volume --department $kwDept --keyword $kwQuery
& $kwPython -X utf8 $kwRunner related --department $kwDept --keyword $kwQuery
& $kwPython -X utf8 $kwRunner benchmark --department $kwDept --keyword $kwQuery
& $kwPython -X utf8 $kwRunner content --department $kwDept --keyword $kwQuery
& $kwPython -X utf8 $kwRunner social --department $kwDept --keyword $kwQuery
& $kwPython -X utf8 $kwRunner research --department $kwDept --keyword $kwQuery
```

기본 결과: `%LOCALAPPDATA%/GoniKeyword/results/<부서>/<요청ID>/result.json`. 파일 경로와 실제 조회 시각을 인계한다. 인증 파일 자체를 내보내지 않는다.

## 추가 통합 전략 — 필요한 경우에만

```powershell
$strategyRunner = 'C:/Users/YOUR_USER/.codex/skills/platform-keyword-strategy/scripts/run_with_local_keys.py'
& $kwPython -X utf8 $strategyRunner --help
& $kwPython -X utf8 $strategyRunner '함안 브런치 카페' --only free --out '[새 작업 폴더 절대 경로]/strategy.json'
```

새 출력 폴더와 현재 CLI 옵션을 먼저 확인한다. 기존 결과를 덮어쓰지 않는다. 공용 Meta 직접 API와 유료 Apify는 다른 경로다. 무승인 유료 수집을 실행하지 않는다.

## 반드시 남길 두 표

|거리 구간|지역·좌표 근거|실제 거리|메뉴·서비스|정확 검색어|공급자|지표명·값|시각|반환 상태|
|---|---|---|---|---|---|---|---|---|
|[0~5km 등]|[출처]|[직선/도로 구분]|[실제 메뉴]|[조회어]|[API/대체]|[월간/조회 등]|[KST]|[성공/미반환 등]|

|포털|원문 URL|게시일·조회 시각|실제 수치|표지·첫 줄 관찰|메인1·세부1~3|적용할 구조|미확인|
|---|---|---|---|---|---|---|---|
|[대상]|[원문]|[시간]|[지표명 포함]|[직접 본 것]|[후보]|[문구 복제 제외]|[범위]|

반경 후보나 문안은 검색 결과가 아니라 제안일 수 있으므로 표에서 실측·추론·미확인을 구분한다. 이번 문서 작성 중에는 새 키워드 검색량 조사를 실행하지 않았다.
