# MotionTube — 제작 파이프라인 상세 스펙 (Production Pipeline Spec)

> **상태**: 기획 진행 중
> **최초 작성**: 2026-03-06

---

## 파이프라인 전체 흐름

```
사용자 입력물                처리 주체              산출물
─────────────                ─────────              ──────
원본 대본 텍스트    →→→  [단계 2: LLM 정제]  →→→  StructuredScript
취재영상/이미지     →→→  [단계 3: VLM 분석]  →→→  MediaLibrary
                          ↓                          ↓
                   [단계 4: 후보 선정]   →→→  CandidateSet
                          ↓
                   [단계 5: JSON 생성]   →→→  ProductionJSON 파일
                          ↓
                   [단계 6: 템플릿 적용] →→→  Remotion Composition
                          ↓
              [단계 7: 프리뷰 & 후보 전환]  →→→  인터랙티브 프리뷰
                          ↓
              [단계 8: 에디팅 & 마스터링]   →→→  Production Master
                          ↓
                   [단계 9: Export]      →→→  MP4 영상 파일
```

---

## 단계 1: 템플릿 정의 (Template Definition)

### 목적
반복 사용 가능한 방송 규격의 영상 레이아웃을 정의한다.

### 입력
- 디자이너/개발자가 직접 작성하는 Remotion 컴포넌트 코드
- 템플릿 메타데이터 (JSON)

### 핵심 개념: 슬롯(Slot)
템플릿 내에서 외부 데이터로 채워질 수 있는 자리를 슬롯이라 한다.

| 슬롯 타입 | 설명 | 예시 |
|-----------|------|------|
| `text` | 자막, 타이틀 텍스트 | 하단 자막 텍스트 |
| `media_video` | 영상 클립 | 메인 B-roll 영역 |
| `media_image` | 이미지 | 인터뷰이 프로필 사진 |
| `data_chart` | 데이터 시각화 | 막대 그래프 |
| `logo` | 로고 이미지 | 방송사 로고 |

### CG 요소 카탈로그

```
방송/뉴스 CG 요소:
├── lower_third           하단 자막 (이름/직함 등)
├── ticker                좌상단 또는 하단 스크롤 텍스트
├── logo_bug              우상단 또는 좌상단 로고
├── chapter_title         챕터/섹션 타이틀 전환
└── fullscreen_graphic    전체 화면 그래픽

인포그래픽 CG 요소:
├── bar_chart             막대 그래프 (애니메이션)
├── line_chart            선 그래프 (애니메이션)
├── pie_chart             원형 그래프
├── counter               숫자 카운트 업 애니메이션
├── map_highlight         지도 하이라이트
└── comparison_table      비교 표
```

### 출력물
- `template.json` (메타데이터)
- `TemplateName.tsx` (Remotion 컴포넌트)

---

## 단계 2: 대본 정제 (Script Refinement)

### 목적
원본 대본을 분석하여 각 씬의 자막 내용, 타이밍 힌트, CG 트리거 포인트를 추출한다.

### 입력
```
원본 대본 (예시):
"안녕하십니까. 오늘은 서울시의 미세먼지 대책에 대해 알아보겠습니다.
서울시는 지난 해 대비 미세먼지 농도가 15% 감소했다고 밝혔습니다.
환경부 김철수 과장은 '전기차 보급 확대가 주효했다'고 말했습니다."
```

### LLM 프롬프트 전략

```
시스템 프롬프트:
당신은 방송 영상 제작 전문가입니다.
주어진 대본을 분석하여 다음 JSON 스키마에 맞게 구조화하세요.

[템플릿 슬롯 스키마 삽입]

요구사항:
1. 자연스러운 문장 단위로 씬을 분리하라
2. 각 씬의 예상 낭독 시간을 계산하라 (한국어 평균 낭독 속도: 분당 350자)
3. lower_third가 필요한 씬 (인물 등장, 기관명 언급)을 식별하라
4. ticker 텍스트가 필요한 씬을 식별하라
5. 각 씬에 키워드 3~5개를 추출하라 (미디어 매핑에 사용)
```

### 출력 (StructuredScript)
```json
{
  "script_id": "scr_abc123",
  "total_estimated_duration_sec": 45,
  "scenes": [
    {
      "scene_id": "s001",
      "narration": "안녕하십니까. 오늘은 서울시의 미세먼지 대책에 대해 알아보겠습니다.",
      "estimated_duration_sec": 6,
      "keywords": ["서울시", "미세먼지", "대책", "뉴스오프닝"],
      "cg": {
        "lower_third": null,
        "ticker": "서울시 미세먼지 대책 발표",
        "chapter_title": null
      },
      "cue_points": [
        { "time_offset_sec": 0.0, "action": "ticker_in" },
        { "time_offset_sec": 5.5, "action": "ticker_out" }
      ]
    },
    {
      "scene_id": "s002",
      "narration": "서울시는 지난 해 대비 미세먼지 농도가 15% 감소했다고 밝혔습니다.",
      "estimated_duration_sec": 7,
      "keywords": ["미세먼지", "농도", "감소", "통계", "서울시"],
      "cg": {
        "lower_third": null,
        "ticker": "미세먼지 농도 15% 감소 (전년 대비)",
        "chapter_title": null
      },
      "infographic_hint": {
        "type": "counter",
        "value": -15,
        "unit": "%",
        "label": "미세먼지 농도 변화"
      }
    },
    {
      "scene_id": "s003",
      "narration": "환경부 김철수 과장은 '전기차 보급 확대가 주효했다'고 말했습니다.",
      "estimated_duration_sec": 7,
      "keywords": ["환경부", "인터뷰", "전기차", "김철수"],
      "cg": {
        "lower_third": {
          "title": "김철수",
          "subtitle": "환경부 대기환경정책과 과장"
        },
        "ticker": null
      },
      "cue_points": [
        { "time_offset_sec": 0.5, "action": "lower_third_in" },
        { "time_offset_sec": 4.0, "action": "lower_third_out" }
      ]
    }
  ]
}
```

### 품질 검증
- LLM 출력에 대한 JSON 스키마 검증 (Zod)
- 씬 수, 총 duration 합계 확인
- 사용자가 정제된 대본을 검토·수정할 수 있는 UI 제공

---

## 단계 3: 미디어 분석 (Media Analysis)

### 목적
취재 영상/이미지를 분석하여 키워드 검색 가능한 클립 라이브러리를 구축한다.

### 입력
- 영상 파일 (MP4, MOV, MXF 등)
- 이미지 파일 (JPG, PNG, TIFF 등)

### 영상 처리 파이프라인

```
1. 업로드 → S3 저장 (원본 보존)
       ↓
2. FFmpeg: 장면 전환 감지
   $ ffmpeg -i input.mp4 -vf "select='gt(scene,0.3)',showinfo" ...
       ↓
3. 클립 세그먼트 분할 (장면 전환점 기준)
       ↓
4. 각 세그먼트에서 대표 프레임 샘플링 (2~3장)
       ↓
5. VLM (Claude) 에 프레임 이미지 전송 → 설명 생성
       ↓
6. 임베딩 생성 (설명 텍스트 → 벡터)
       ↓
7. DB 저장 (세그먼트 메타데이터 + 벡터)
```

### VLM 프롬프트 전략

```
"이 영상 프레임을 분석하여 다음을 JSON으로 응답하세요:
1. scene_type: 'interview'|'b-roll'|'document'|'graphic'|'aerial'|'crowd'
2. description: 장면의 상세한 한국어 설명 (2-3문장)
3. subjects: 등장 인물이나 주요 피사체 목록
4. location_hint: 실내/실외, 장소 유형 추정
5. keywords: 방송 편집자가 검색할 만한 키워드 5-10개
6. mood: 장면의 분위기 (neutral/serious/positive/negative)
7. text_visible: 화면에 보이는 텍스트 (있을 경우)"
```

### 출력 (MediaSegment)
```json
{
  "segment_id": "seg_xyz789",
  "asset_id": "asset_abc",
  "source_filename": "interview_mayor_20260305.mp4",
  "start_time": 125.3,
  "end_time": 133.8,
  "duration": 8.5,
  "thumbnail_url": "https://storage.../thumb_seg_xyz789.jpg",
  "proxy_url": "https://storage.../proxy_seg_xyz789.mp4",
  "original_url": "https://storage.../original_seg_xyz789.mp4",
  "metadata": {
    "scene_type": "interview",
    "description": "정장을 입은 중년 남성이 실내에서 카메라를 바라보며 발언하는 인터뷰 장면. 배경에 블러 처리된 사무실 환경이 보인다.",
    "subjects": ["중년 남성 (발언자)"],
    "location_hint": "실내, 사무실 또는 회의실",
    "keywords": ["인터뷰", "실내", "정면", "발언", "사무실", "남성"],
    "mood": "serious",
    "text_visible": null
  }
}
```

---

## 단계 4: 후보 자동 선정 (Candidate Selection)

### 목적
각 씬의 나레이션·키워드와 미디어 라이브러리를 매핑하여 적합한 미디어 후보를 복수 선정한다.

### 선정 알고리즘

```
씬 키워드 → 텍스트 임베딩
       ↓
pgvector cosine similarity 검색
(TOP 20개 세그먼트 후보)
       ↓
LLM 재순위화 (Re-ranking)
- 씬 나레이션 내용과의 연관성
- 장면 타입 적합성 (인터뷰 씬 → interview 타입 우선)
- 다양성 (중복 세그먼트 지양)
       ↓
상위 3~5개 최종 후보
```

### 후보 선정 시 고려 규칙
1. **인터뷰 씬 규칙**: `cg.lower_third`가 있는 씬은 `scene_type: interview`를 우선
2. **통계/데이터 씬 규칙**: `infographic_hint`가 있는 씬은 그래픽 세그먼트 제외, 인포그래픽 슬롯 사용
3. **다양성 규칙**: 연속된 씬에 동일 세그먼트 사용 방지
4. **시간 규칙**: 후보 세그먼트 길이 ≥ 씬 `estimated_duration_sec`

---

## 단계 5: 제작 파일 생성 (Production JSON Export)

### 목적
대본과 미디어 후보를 하나의 제작 파일로 통합한다.

→ 상세 스키마는 [JSON_SCHEMA.md](./JSON_SCHEMA.md) 참조

### 파일 생성 트리거
- 자동: 단계 4 완료 시 초안 자동 생성
- 수동: 사용자가 "제작 파일 생성" 버튼 클릭

---

## 단계 6: 템플릿 적용 (Template Application)

### 목적
ProductionJSON 데이터를 Remotion 템플릿 컴포넌트의 props로 변환·주입한다.

### 변환 과정
```
ProductionJSON
    │
    ▼ transformToRemotionProps(json, template)
    │   · 씬 배열 → Remotion 프레임 단위로 변환
    │   · media URL → Remotion <Video> / <Img> props
    │   · CG 타이밍 → Remotion interpolate() 값
    │
    ▼
RemotionCompositionProps {
  durationInFrames: 1350,  // 45초 × 30fps
  fps: 30,
  scenes: [...],  // 프레임 기반 타이밍으로 변환
  brand: {...}
}
```

---

## 단계 7: 프리뷰 & 후보 전환 (Preview & Candidate Switching)

### UI 구성

```
┌──────────────────────────────────────────────────────────┐
│                  프리뷰 영역 (16:9)                       │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │                                                    │  │
│  │              Remotion <Player>                     │  │
│  │                                                    │  │
│  └────────────────────────────────────────────────────┘  │
│  [◀◀] [▶] [■] ━━━━━━━━●━━━━━━━━━━━  00:12 / 00:45       │
├──────────────────────────────────────────────────────────┤
│                  씬 목록 (타임라인)                        │
│                                                          │
│  [씬1: 오프닝 6s] [씬2: 통계 7s] [씬3: 인터뷰 7s] ...   │
│       ▲ 선택됨                                           │
├──────────────────────────────────────────────────────────┤
│              미디어 후보 (선택된 씬)                       │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │[후보 1] ★│  │[후보 2]  │  │[후보 3]  │              │
│  │선택됨    │  │          │  │          │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└──────────────────────────────────────────────────────────┘
```

### 인터랙션
- 씬 클릭 → 플레이어 해당 씬으로 이동
- 후보 클릭 → 즉시 프리뷰에 반영 (미디어 교체)
- 후보 드래그 앤 드롭으로 순서 조정

---

## 단계 8: 에디팅 & 마스터링 (Editing & Mastering)

### 제공 기능
1. **타이밍 조정**: 씬 길이, CG 인/아웃 포인트 드래그 조정
2. **미디어 트리밍**: 선택된 세그먼트의 in/out 포인트 조정
3. **CG 텍스트 수정**: lower_third, ticker 텍스트 직접 편집
4. **최종 에셋 확정**: 각 씬의 후보 중 최종 1개 선택

### 마스터링 완료 조건
- 모든 씬에 미디어 에셋이 확정됨
- 총 duration이 허용 범위 내
- CG 텍스트 검토 완료 체크

---

## 단계 9: Export

### 설정 옵션
- 해상도: 1920×1080 (FHD), 3840×2160 (4K)
- 프레임레이트: 25fps (방송), 30fps (유튜브/웹)
- 코덱: H.264, H.265, ProRes (편집용)
- 오디오: 나레이션 포함 여부, 배경음악 믹싱

### 렌더 프로세스
```
1. Production Master JSON 확정본 서버 전송
2. Remotion renderMedia() 호출 (AWS Lambda 또는 자체 서버)
3. 렌더 진행률 실시간 표시 (웹소켓)
4. 완료 후 다운로드 링크 제공 (7일 유효)
```

---

*관련 문서: [ARCHITECTURE.md](./ARCHITECTURE.md), [JSON_SCHEMA.md](./JSON_SCHEMA.md)*
