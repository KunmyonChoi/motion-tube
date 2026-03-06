# MotionTube — 시스템 아키텍처 (System Architecture)

> **상태**: 기획 진행 중
> **최초 작성**: 2026-03-06

---

## 1. 전체 시스템 구성도

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client (Browser)                         │
│                                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Template    │  │  Script      │  │   Preview / Editor   │  │
│  │  Studio      │  │  Workbench   │  │   (Remotion Player)  │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS / WebSocket
┌────────────────────────────▼────────────────────────────────────┐
│                      Next.js API Layer                          │
│                                                                 │
│  /api/templates   /api/scripts    /api/media   /api/render      │
└──────┬──────────────────┬─────────────┬────────────────┬────────┘
       │                  │             │                │
┌──────▼──────┐  ┌────────▼────┐  ┌────▼─────┐  ┌──────▼──────┐
│  Template   │  │  LLM Script │  │  Media   │  │  Render     │
│  Service    │  │  Service    │  │  Service │  │  Service    │
└──────┬──────┘  └────────┬────┘  └────┬─────┘  └──────┬──────┘
       │                  │             │                │
       │           ┌──────▼──────┐  ┌──▼──────────┐    │
       │           │ Claude API  │  │  VLM API    │    │
       │           │ (LLM)       │  │  + FFmpeg   │    │
       │           └─────────────┘  └─────────────┘    │
       │                                                │
┌──────▼────────────────────────────────────────────────▼──────┐
│                     Data Layer                                │
│                                                               │
│  ┌─────────────────┐   ┌──────────────────┐                  │
│  │   PostgreSQL    │   │   Object Storage │                  │
│  │   + pgvector    │   │   (S3 compatible)│                  │
│  │                 │   │                  │                  │
│  │  · templates    │   │  · raw media     │                  │
│  │  · projects     │   │  · clip segments │                  │
│  │  · scripts      │   │  · thumbnails    │                  │
│  │  · media_assets │   │  · export files  │                  │
│  │  · segments     │   └──────────────────┘                  │
│  └─────────────────┘                                         │
└───────────────────────────────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Render Worker  │
                    │  (Remotion      │
                    │   Lambda /      │
                    │   Self-hosted)  │
                    └─────────────────┘
```

---

## 2. 서비스 컴포넌트 상세

### 2.1 Template Service (템플릿 서비스)

**역할**: Remotion 기반 템플릿의 등록, 조회, 버전 관리

```
템플릿 = Remotion Composition + JSON Schema

┌─────────────────────────────────────┐
│  Template Registry                  │
│                                     │
│  template_id: "news-lower-third-v1" │
│  ├── remotion_component: string     │  ← 컴포넌트 코드 경로
│  ├── props_schema: JSONSchema       │  ← 허용 props 정의
│  ├── slot_definitions: SlotDef[]    │  ← 미디어/텍스트 슬롯
│  ├── cg_elements: CGElement[]       │  ← 로고, 자막 등
│  └── preview_thumbnail: url        │
└─────────────────────────────────────┘
```

### 2.2 LLM Script Service (대본 정제 서비스)

**역할**: 원본 대본을 템플릿 구조에 맞는 구조화된 데이터로 변환

```
처리 흐름:
원본 대본 텍스트
    │
    ▼ Claude API (claude-sonnet-4-6)
    │   prompt: "다음 대본을 [템플릿 슬롯 스키마]에 맞게
    │            씬으로 분리하고, 각 씬의 하단자막(lower_third),
    │            좌상단 티커(ticker), 예상 duration을 추출하라"
    │
    ▼
StructuredScript {
  scenes: [
    {
      scene_id: "s001",
      narration: "...",
      lower_third: { title: "...", subtitle: "..." },
      ticker: "...",
      estimated_duration_sec: 8,
      cue_points: [{ time: 2.0, cg: "lower_third_in" }]
    }
  ]
}
```

### 2.3 Media Service (미디어 분석 서비스)

**역할**: 업로드된 영상/이미지 분석, 세그먼트화, 메타데이터 추출

```
처리 흐름:
원본 영상 파일
    │
    ▼ FFmpeg (장면 전환 감지, 프레임 샘플링)
    │
    ├── 클립 세그먼트 목록 (start_time, end_time, thumbnail)
    │
    ▼ VLM (Claude vision / GPT-4V)
    │   각 세그먼트의 대표 프레임들을 분석
    │
    ▼
MediaSegment {
  segment_id: "seg_001",
  source_file: "interview_01.mp4",
  start_time: 10.5,
  end_time: 18.2,
  thumbnail_url: "...",
  metadata: {
    description: "인터뷰이가 카메라를 보며 발언하는 장면",
    keywords: ["인터뷰", "실내", "정면"],
    scene_type: "interview" | "b-roll" | "graphic" | "document",
    dominant_colors: ["#1a1a2e", "#e8d5b7"],
    embedding_vector: [0.12, 0.34, ...]  // pgvector 저장
  }
}
```

### 2.4 Candidate Selection Service (후보 선정 서비스)

**역할**: 씬별 대본 내용과 미디어 라이브러리를 매핑하여 후보 복수 선정

```
입력: scene.narration + scene.keywords
    │
    ▼ 1단계: 벡터 유사도 검색 (pgvector cosine similarity)
    │
    ▼ 2단계: LLM 재순위화 (re-ranking)
    │   "다음 나레이션에 어울리는 영상 후보를 점수와 이유와 함께 순위를 매겨라"
    │
    ▼
CandidateSet {
  scene_id: "s001",
  candidates: [
    {
      rank: 1,
      segment_id: "seg_042",
      relevance_score: 0.87,
      reason: "인터뷰 발언 장면으로 나레이션과 직접 연결됨"
    },
    { rank: 2, ... },
    { rank: 3, ... }
  ]
}
```

### 2.5 Render Service (렌더 서비스)

**역할**: 최종 확정된 제작 데이터를 바탕으로 영상 파일 생성

```
입력: ProductionJSON (최종 확정본)
    │
    ▼ Remotion SSR renderMedia()
    │   · 템플릿 컴포넌트 로드
    │   · props 주입 (자막, 미디어 URL, 타이밍)
    │
    ▼ S3에 결과 업로드
    │
    ▼ 완료 알림 (웹소켓 / 폴링)
```

---

## 3. 데이터 모델 (Database Schema 개요)

```sql
-- 템플릿
templates (
  id, name, version, category,
  props_schema JSONB,
  slot_definitions JSONB,
  remotion_entry_path TEXT,
  created_at, updated_at
)

-- 프로젝트 (제작 단위)
projects (
  id, title, template_id,
  status: 'draft' | 'in_review' | 'mastered' | 'exported',
  created_by, created_at, updated_at
)

-- 정제된 대본
scripts (
  id, project_id,
  raw_text TEXT,
  structured_data JSONB,  -- StructuredScript
  llm_model TEXT, llm_prompt_version TEXT,
  created_at
)

-- 미디어 자산
media_assets (
  id, project_id,
  original_filename TEXT,
  storage_url TEXT,
  asset_type: 'video' | 'image',
  analyzed BOOLEAN,
  created_at
)

-- 분석된 세그먼트
media_segments (
  id, asset_id,
  start_time FLOAT, end_time FLOAT,
  thumbnail_url TEXT,
  metadata JSONB,
  embedding vector(1536),  -- pgvector
  created_at
)

-- 제작 JSON (버전별 스냅샷)
productions (
  id, project_id, version INT,
  production_json JSONB,  -- ProductionJSON 전체
  is_master BOOLEAN,
  created_at
)
```

---

## 4. 프론트엔드 라우팅 구조

```
/                           → 랜딩 / 프로젝트 목록
/projects/new               → 새 프로젝트 (템플릿 선택)
/projects/[id]              → 프로젝트 대시보드

/projects/[id]/script       → [2단계] 대본 정제 워크벤치
/projects/[id]/media        → [3단계] 미디어 라이브러리
/projects/[id]/candidates   → [4단계] 후보 자동 선정 결과
/projects/[id]/preview      → [7단계] 프리뷰 & 후보 전환
/projects/[id]/edit         → [8단계] 에디팅 & 타이밍 조정
/projects/[id]/export       → [9단계] Export 설정 & 진행

/templates                  → 템플릿 갤러리
/templates/[id]/edit        → 템플릿 에디터 (개발자용)
```

---

## 5. Remotion 통합 전략

### 5.1 템플릿 컴포넌트 구조

```typescript
// 모든 템플릿이 따르는 공통 Props 인터페이스
interface TemplateBaseProps {
  scenes: SceneData[];
  brandConfig: BrandConfig;
  renderMode: 'preview' | 'export';
}

// 예: 뉴스 Lower Third 템플릿
const NewsLowerThirdTemplate: React.FC<NewsLowerThirdProps> = ({
  scenes, brandConfig, renderMode
}) => {
  const { fps, durationInFrames, frame } = useCurrentFrame(); // Remotion hook
  // ... 씬별 타이밍 계산 및 CG 렌더
};
```

### 5.2 프리뷰 vs 렌더 분리

```
프리뷰 (브라우저)           렌더 (서버)
─────────────────           ──────────────────
Remotion <Player>           remotion renderMedia()
실시간 인터랙션              서버사이드 렌더
후보 전환 UI                 최종 확정 데이터 사용
빠른 피드백                  고품질 출력
```

### 5.3 미디어 처리 고려사항

- 브라우저 프리뷰 시: 압축된 프록시(proxy) 파일 사용
- 최종 렌더 시: 원본 고화질 파일 사용
- S3 signed URL을 통한 미디어 접근

---

## 6. 보안 및 인프라 고려사항

- 미디어 파일: S3 private bucket + CloudFront signed URL
- API 인증: JWT (NextAuth.js 또는 Clerk)
- LLM API 키: 서버 사이드에서만 사용 (환경변수)
- 렌더 작업: 비동기 큐 처리 (BullMQ 또는 AWS SQS)
- 비용 통제: 렌더 시간, VLM 호출 수 per-user 제한 (rate limiting)

---

*관련 문서: [PLANNING.md](./PLANNING.md), [PIPELINE_SPEC.md](./PIPELINE_SPEC.md), [JSON_SCHEMA.md](./JSON_SCHEMA.md)*
