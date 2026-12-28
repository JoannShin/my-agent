---
name: ref.find
description: 장면 설명 한 줄을 받아 my-agent2/sample/archive.csv의 확인 완료 자료에서 맞는 레퍼런스를 최대 3장 찾고, template.html과 같은 결과 화면으로 보여 준다
---

# ref.find

장면 설명 한 줄을 받아 my-agent2/sample/archive.csv의 확인 완료 자료에서 맞는 레퍼런스를 최대 3장 찾고, template.html과 같은 결과 화면으로 보여 주는 스킬이에요.

## 이 스킬이 하는 일
- 장면 설명 한 줄을 받아 `my-agent2/sample/archive.csv`의 확인 완료 자료에서 맞는 레퍼런스를 최대 3장 찾아요.
- 찾은 레퍼런스를 `template.html`과 같은 결과 화면으로 보여 줘요.
- 확인 완료 자료만 사용하고, 다운로드·저장 없이 링크와 화면 정보를 제공해요.

## 언제 쓰는지
- 장면 설명 한 줄로 확인 완료 레퍼런스를 찾을 때
- `template.html`과 같은 결과 화면으로 검색 결과를 확인할 때
- `my-agent2/sample/archive.csv`의 확인 완료 자료에서 최대 3장을 고를 때

## 작업 순서

| 순서 | 작업 | 출력 | 통과 기준 |
|---|---|---|---|
| 1 | 입력 파싱·검증 | 정규화된 입력 1건 | 장면 설명 1줄과 검색어 1건만 받고, 빈 값이나 검색어 여러 개는 거부해요 |
| 2 | 아카이브 확인·검색 | 확인 완료 후보 최대 3장 | 확인 완료 자료만 남기고, 링크가 열리며 사용 조건이 확인된 자료만 넣어요 |
| 3 | 카드 데이터·표시 규칙 | 카드 7개 필드와 미확인 처리·링크 복사 규칙 | 모든 카드가 7개 필드를 갖추고, 미확인은 빼거나 '확인 필요'로만 표시해요 |
| 4 | 결과 화면 구현·검증 | 외부 라이브러리 없는 app/index.html 하나 | 카드 최대 3장, 링크 열기·복사, 검색 2분 이내를 확인해요 |

### 1. 입력 파싱·검증
- '입력' 값에서 장면 설명 한 줄을 뽑아 scene_description에 넣어요.
- 검색어 1건만 받아 search_term에 넣어요.
- 빈 값이나 검색어가 여러 개면 거부해요.
- 저장 키워드에 검색 단어와 정확히 같은 말이 있으면 그 자료로 골라요. 저장 키워드에 검색 단어와 정확히 같은 말이 없으면 뜻이 같은 말도 찾아요. 예를 들어 "승용차"는 "자동차"와 같은 말로 봐요. 뜻이 비슷하기만 하고 다른 것은 찾지 않아요. 예를 들어 "자전거"는 "자동차"가 아니에요.
- 메모·출처·기록일은 출력에 넣지 않아요.
- 결과는 work/normalized-input.json 하나에 scene_description과 search_term만 담아요.

### 2. 아카이브 확인·검색
- 확인 상태가 '확인 완료'인 자료만 후보로 남겨요.
- 링크가 열리고 사용 조건이 확인된 자료만 넣어요. 링크가 열리지 않거나 조건이 확인되지 않으면 빼요.
- 검색어 핵심 키워드가 맞는 자료만 고르고 최대 3장으로 제한해요.
- 저장 키워드에 검색 단어와 정확히 같은 말이 있으면 그 자료로 골라요. 저장 키워드에 검색 단어와 정확히 같은 말이 없으면 뜻이 같은 말도 찾아요. 예를 들어 "승용차"는 "자동차"와 같은 말로 봐요. 뜻이 비슷하기만 하고 다른 것은 찾지 않아요. 예를 들어 "자전거"는 "자동차"가 아니에요.
- 일치 단어 수가 많은 순서로 정렬해 최대 3장만 남겨요.
- 결과는 work/candidates.json에 담고, 각 후보에 rank, title, link, source, duration, exposure_time, saved_keywords, matched_keywords, status를 넣어요.

### 3. 카드 데이터·표시 규칙
- 카드 7개 필드를 모두 채워요: 제목, 출처/크리에이터, 링크, 길이, 태그, 메모, 왜 이 장면이 맞는지.
- 미확인 자료는 카드에서 빼거나 '확인 필요'로만 표시해요.
- 다운로드·저장 없이 링크 복사만 제공해요.
- 결과는 work/cards.json에 search_term, cards, rules를 담고, cards에는 7개 필드가, rules에는 fields, unconfirmed, link_copy, download, save를 넣어요.

### 4. 결과 화면 구현·검증
- 외부 라이브러리 없이 app/index.html 하나로 만들어요.
- 입력 화면에서 카드 최대 3장이 나오고, 링크 열기와 링크 복사가 돼요.
- 검색 1건이 2분 안에 끝나요.
- 키워드 일치, 출처·링크 일치, 확인 완료 3건을 확인해요.
- 샘플 검색 결과에는 미확인 카드가 없어야 해요. 확인 필요 자료는 '확인 필요'로만 표시해요.
- 결과 화면은 새로 만들지 않고, template.html을 app/index.html로 복사한 뒤 검색칸에 입력한 검색어만 채워 결과가 바로 보이게 해요.
- 검은 배경, 넷플릭스 레드(#e50914), 흰 글자를 바꾸지 않아요.
- 레퍼런스 추가 버튼과 검색어가 없을 때 모두 보여 주는 기능을 없애지 않아요.
- archive.csv의 모든 자료를 화면에 유지해요.
- 레퍼런스는 my-agent2/sample/archive.csv에서 찾고, 이 파일은 고치지 않아요.

## 결과 형식

| 파일 | 형식 | 핵심 규칙 |
|---|---|---|
| work/normalized-input.json | JSON | 장면 설명 1줄과 검색어 1건만 |
| work/candidates.json | JSON | 확인 완료 후보 최대 3장, 저장 키워드는 세미콜론 구분 |
| work/cards.json | JSON | 카드 7개 필드와 미확인·링크 복사 규칙 |
| app/index.html | HTML | 외부 라이브러리 없는 단일 화면, 최대 3장 |

### 정규화된 입력
```json
{
  "scene_description": "비 오는 골목, 네온 반사",
  "search_term": "비 오는 골목, 네온 반사"
}
```

### 후보
```json
{
  "search_term": "비 오는 골목, 네온 반사",
  "search_words": ["비", "오는", "골목", "네온", "반사"],
  "match_rule": "저장 키워드에 검색 단어와 정확히 같은 말이 있으면 그 자료로 고르고, 정확히 같은 말이 없으면 뜻이 같은 말도 찾아요. 예를 들어 \"승용차\"는 \"자동차\"와 같은 말로 봐요. 뜻이 비슷하기만 하고 다른 것은 찾지 않아요.",
  "candidates": [
    {
      "rank": 1,
      "title": "Rainy Night Walk in Shinjuku & Kabukicho, Tokyo | 4K Neon Ambience",
      "link": "https://www.youtube.com/watch?v=KBiRbwhbPpo",
      "source": "Rainscape Japan",
      "duration": "1:54:33",
      "exposure_time": "0:20",
      "saved_keywords": ["네온", "비", "거리", "밤", "우산", "횡단보도", "반사"],
      "matched_keywords": ["네온", "비", "반사"],
      "status": "확인 완료"
    }
  ]
}
```

### 카드
```json
{
  "search_term": "비 오는 골목, 네온 반사",
  "cards": [
    {
      "title": "Rainy Night Walk in Shinjuku & Kabukicho, Tokyo | 4K Neon Ambience",
      "source": "Rainscape Japan",
      "link": "https://www.youtube.com/watch?v=KBiRbwhbPpo",
      "duration": "1:54:33",
      "tags": ["네온", "비", "거리", "밤", "우산", "횡단보도", "반사"],
      "memo": "0:20 구간부터 볼 수 있는 비 오는 밤 신주쿠·가부키초 골목의 4K 네온 앰비언스 영상이에요.",
      "why_this_scene": "비 오는 밤의 네온 불빛과 골목 풍경이 '비 오는 골목, 네온 반사'와 가장 잘 맞아요."
    }
  ],
  "rules": {
    "fields": ["제목", "출처/크리에이터", "링크", "길이", "태그", "메모", "왜 이 장면이 맞는지"],
    "unconfirmed": "확인 상태가 '확인 필요'인 자료는 카드에서 빼거나 '확인 필요'로만 표시",
    "link_copy": "다운로드·저장 없이 링크 복사만 제공",
    "download": false,
    "save": false
  }
}
```

## 확인 체크리스트
- 입력 1건에 장면 설명 1줄과 검색어 1건만 있어요.
- 후보는 확인 완료 자료만 있고 링크가 열려요.
- 카드 7개 필드가 모두 채워져 있어요.
- 검색 결과가 최대 3장이고 키워드가 정확히 맞거나 뜻이 같은 말이 있어요.
- 링크 복사 버튼이 동작하고 다운로드·저장은 없어요.
- 확인 필요 자료는 '확인 필요'로만 표시돼요.

## 예시
- 입력은 "비 오는 골목, 네온 반사"예요.
- 검색 단어는 비, 오는, 골목, 네온, 반사예요.
- 확인 완료 카드 2장이 최대 3장 안에서 나와요.
- 1위는 Rainy Night Walk in Shinjuku & Kabukicho, Tokyo | 4K Neon Ambience이고, 일치 키워드는 네온, 비, 반사예요.
- 2위는 [4K Rain Walk] Experience the Magic of Walking in the Rain on Seoul Street, 비오는날의 혜화동 거리이고, 일치 키워드는 비예요.
