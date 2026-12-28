# 레퍼런스 아카이브 자동 정리

## 과제 이름
레퍼런스 아카이브 자동 정리

## 누가 쓰는지
광고 연출가 신채현 1명 (이번 주 범위: 본인 1명)

## 폴더 구성
- `index.html` — 현황판 (과제 한 줄, 지금과 목표, 로드맵, 막힌 것, 결과물 링크)
- `topic.html` — 주제 페이지 (과제 소개, 입력·출력·제약조건, 성공 기준)
- `agents-plan.md` — 과제 계획
- `app/` — 앱 관련 파일
  - `index-red.html`
  - `index.html`
- `eval/` — 평가 관련 파일
  - `cases-30.csv`
  - `cases.csv`
  - `run1-old.csv`
  - `score-30.html`
  - `score.html`
- `talk/` — 대화 관련 파일
  - `intro.html`
  - `roadmap.html`
- `ref.find/` — 참고 찾기 관련 파일
  - `SKILL.md`
  - `template.html`
- `ref.keep/` — 참고 유지 관련 파일
  - `SKILL.md`
- `sample/` — 샘플 입력 파일 (`input-1.txt`, `input-2.txt`, `archive.csv`)
- `github-publish/` — GitHub 업로드 도우미 (`gh.sh`, `SKILL.md`)

## 실행 방법
- `topic.html`과 `index.html`은 브라우저에서 바로 열 수 있는 HTML 파일입니다.
- `github-publish/gh.sh`로 GitHub 작업을 합니다.
  - `bash github-publish/gh.sh whoami` — 저장된 토큰의 계정 이름을 확인합니다.
  - `bash github-publish/gh.sh start [저장소 이름]` — 저장소가 없으면 공개 저장소를 만들고 이 폴더를 연결합니다.
  - `bash github-publish/gh.sh pages` — GitHub Pages를 켜고 공개 주소를 보여 줍니다.
  - `bash github-publish/gh.sh check` — 업로드 전 검사로, 올라갈 파일에 토큰이나 키가 있는지 확인합니다.

## 아직
- agents-plan.md: 주제 페이지에 언급되나 이 폴더에서의 위치는 아직 확인하지 않았습니다.
- 원본 이름 유지 점수: topic.html의 성공 기준에서 '아직'으로 표기되어 있습니다.
- 재검색 시간·카드 정보 정확성의 측정 점수: index.html에서 '아직'입니다.
