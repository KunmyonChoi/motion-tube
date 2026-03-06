# MotionTube — ProductionJSON 스키마 명세 (JSON Schema Spec)

> **상태**: 기획 진행 중
> **최초 작성**: 2026-03-06

---

## 개요

**ProductionJSON**은 MotionTube 제작 워크플로우의 핵심 데이터 포맷이다.

- 대본 정보, 미디어 후보, CG 설정, 타이밍을 하나의 파일에 담는다
- 버전 관리가 가능한 구조 (draft → reviewed → master)
- 템플릿과 분리되어 있어 동일 데이터로 다른 템플릿 적용 가능
- 사람이 읽을 수 있고(human-readable), 버전 관리 시스템(git)에 적합

---

## 최상위 구조

```jsonc
{
  "$schema": "https://motiontube.io/schemas/production/v1.json",
  "format_version": "1.0",

  // ── 메타데이터 ──────────────────────────────────
  "meta": { ... },

  // ── 브랜드/스타일 설정 ───────────────────────────
  "brand": { ... },

  // ── 템플릿 참조 ──────────────────────────────────
  "template": { ... },

  // ── 씬 배열 (핵심) ──────────────────────────────
  "scenes": [ ... ],

  // ── 글로벌 자산 ──────────────────────────────────
  "assets": { ... },

  // ── 렌더 설정 ────────────────────────────────────
  "render": { ... }
}
```

---

## 전체 스키마 (TypeScript 타입으로 표현)

```typescript
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 최상위
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface ProductionJSON {
  $schema: string;
  format_version: "1.0";
  meta: ProductionMeta;
  brand: BrandConfig;
  template: TemplateRef;
  scenes: Scene[];
  assets: GlobalAssets;
  render: RenderConfig;
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 메타데이터
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface ProductionMeta {
  production_id: string;           // "prod_abc123"
  project_id: string;              // "proj_xyz789"
  title: string;                   // "서울시 미세먼지 대책 발표"
  version: number;                 // 1, 2, 3 ...
  status: "draft" | "reviewed" | "master";
  created_at: string;              // ISO 8601
  updated_at: string;
  created_by: string;              // 사용자 ID
  tags: string[];                  // ["뉴스", "환경", "서울시"]
  notes?: string;                  // 에디터 메모
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 브랜드 설정
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface BrandConfig {
  logo_url: string;                // 방송사/기업 로고 URL
  primary_color: string;           // "#0066CC" (hex)
  secondary_color: string;         // "#FFFFFF"
  accent_color: string;            // "#FF6600"
  font_family_main: string;        // "NotoSansKR"
  font_family_accent: string;      // "NotoSerifKR"
  watermark?: {
    url: string;
    opacity: number;               // 0.0 ~ 1.0
    position: "top-right" | "top-left" | "bottom-right" | "bottom-left";
  };
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 템플릿 참조
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface TemplateRef {
  template_id: string;             // "news-lower-third-v1"
  template_version: string;        // "1.2.0"
  // 템플릿별 추가 설정 (템플릿이 정의한 schema에 따름)
  config: Record<string, unknown>;
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 씬 (핵심 단위)
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface Scene {
  scene_id: string;                // "s001"
  order: number;                   // 1, 2, 3 ...
  label?: string;                  // 사용자 지정 레이블 "오프닝"

  // 나레이션
  narration: string;               // 실제 낭독 텍스트
  narration_audio_url?: string;    // TTS 또는 녹음된 나레이션

  // 타이밍
  timing: SceneTiming;

  // CG 요소
  cg: SceneCG;

  // 미디어 슬롯들
  media_slots: MediaSlot[];

  // 인포그래픽 (선택)
  infographic?: InfographicData;

  // AI 생성 정보 (참고용, 편집 시 무시 가능)
  ai_hints?: {
    keywords: string[];
    scene_type_suggestion: string;
    notes: string;
  };
}

// ── 타이밍 ──────────────────────────────────────────
interface SceneTiming {
  duration_sec: number;            // 씬 길이 (초)
  // CG 큐포인트 (씬 시작 기준 상대 시간)
  cue_points: CuePoint[];
}

interface CuePoint {
  time_offset_sec: number;         // 씬 시작으로부터의 초
  action: CueAction;
  target_slot_id?: string;         // 어떤 슬롯에 대한 큐인지
}

type CueAction =
  | "lower_third_in"
  | "lower_third_out"
  | "ticker_in"
  | "ticker_out"
  | "logo_in"
  | "logo_out"
  | "infographic_in"
  | "infographic_out"
  | "media_cut"
  | "transition_in"
  | "transition_out";

// ── CG 요소 ─────────────────────────────────────────
interface SceneCG {
  lower_third?: LowerThirdCG | null;
  ticker?: TickerCG | null;
  chapter_title?: ChapterTitleCG | null;
  logo_visible?: boolean;
}

interface LowerThirdCG {
  title: string;                   // "김철수"
  subtitle: string;                // "환경부 대기환경정책과 과장"
  style?: "default" | "minimal" | "bold";
}

interface TickerCG {
  text: string;                    // "미세먼지 농도 15% 감소 (전년 대비)"
  scroll?: boolean;                // 스크롤 여부 (기본: false)
  repeat?: boolean;                // 반복 여부
}

interface ChapterTitleCG {
  title: string;
  subtitle?: string;
  display_duration_sec?: number;   // 기본: 3초
}

// ── 미디어 슬롯 ─────────────────────────────────────
interface MediaSlot {
  slot_id: string;                 // "main_video", "insert_image"
  slot_type: "video" | "image";
  required: boolean;

  // 선택된 최종 에셋 (마스터링 후 확정)
  selected_asset?: SelectedAsset | null;

  // 후보 목록 (AI 선정 + 수동 추가)
  candidates: MediaCandidate[];
}

interface MediaCandidate {
  candidate_id: string;
  rank: number;                    // 1이 최우선
  source: "ai" | "manual";        // 선정 출처

  // 영상 후보의 경우
  segment?: {
    segment_id: string;
    source_filename: string;
    start_time: number;
    end_time: number;
    duration: number;
    thumbnail_url: string;
    proxy_url: string;
    original_url: string;
  };

  // 이미지 후보의 경우
  image?: {
    asset_id: string;
    filename: string;
    url: string;
    thumbnail_url: string;
    width: number;
    height: number;
  };

  relevance_score?: number;        // 0.0 ~ 1.0
  relevance_reason?: string;       // AI 선정 이유
}

interface SelectedAsset {
  candidate_id: string;            // 어떤 후보를 선택했는지 참조
  // 트리밍 (영상 후보의 경우)
  trim?: {
    in_point_sec: number;
    out_point_sec: number;
  };
  // 이미지 표시 방식
  fit?: "cover" | "contain" | "fill";
}

// ── 인포그래픽 ──────────────────────────────────────
type InfographicData =
  | BarChartData
  | LineChartData
  | CounterData
  | PieChartData;

interface BarChartData {
  type: "bar_chart";
  title: string;
  unit: string;
  data: Array<{ label: string; value: number; color?: string }>;
  animation_duration_sec: number;
}

interface CounterData {
  type: "counter";
  label: string;
  from: number;
  to: number;
  unit: string;                    // "%", "억원", "명"
  decimal_places: number;
  animation_duration_sec: number;
}

interface LineChartData {
  type: "line_chart";
  title: string;
  x_label: string;
  y_label: string;
  series: Array<{
    name: string;
    color: string;
    data: Array<{ x: string | number; y: number }>;
  }>;
  animation_duration_sec: number;
}

interface PieChartData {
  type: "pie_chart";
  title: string;
  data: Array<{ label: string; value: number; color: string }>;
  animation_duration_sec: number;
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 글로벌 자산
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface GlobalAssets {
  background_music?: {
    url: string;
    volume: number;                // 0.0 ~ 1.0
    fade_in_sec: number;
    fade_out_sec: number;
  };
  opening_jingle?: {
    url: string;
    duration_sec: number;
  };
  closing_slate?: {
    type: "black" | "logo" | "custom";
    duration_sec: number;
    custom_url?: string;
  };
}

// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
// 렌더 설정
// ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
interface RenderConfig {
  resolution: "1920x1080" | "3840x2160" | "1280x720";
  fps: 24 | 25 | 30 | 60;
  codec: "h264" | "h265" | "prores";
  pixel_format?: "yuv420p" | "yuv422p" | "yuv444p";
  audio_sample_rate?: 48000 | 44100;
  audio_bitrate_kbps?: 192 | 256 | 320;
}
```

---

## 실제 예시 (뉴스 영상)

```json
{
  "$schema": "https://motiontube.io/schemas/production/v1.json",
  "format_version": "1.0",
  "meta": {
    "production_id": "prod_20260306_001",
    "project_id": "proj_dust_report",
    "title": "서울시 미세먼지 대책 발표",
    "version": 2,
    "status": "draft",
    "created_at": "2026-03-06T09:00:00Z",
    "updated_at": "2026-03-06T11:30:00Z",
    "created_by": "user_pd_001",
    "tags": ["뉴스", "환경", "서울시"],
    "notes": "석간 뉴스 리포트, 45초 목표"
  },
  "brand": {
    "logo_url": "https://storage.../logos/channel_logo.svg",
    "primary_color": "#003087",
    "secondary_color": "#FFFFFF",
    "accent_color": "#FFD700",
    "font_family_main": "NotoSansKR",
    "font_family_accent": "NotoSansKR"
  },
  "template": {
    "template_id": "news-lower-third-v1",
    "template_version": "1.2.0",
    "config": {
      "lower_third_position": "bottom-left",
      "ticker_position": "bottom",
      "logo_position": "top-right"
    }
  },
  "scenes": [
    {
      "scene_id": "s001",
      "order": 1,
      "label": "오프닝",
      "narration": "안녕하십니까. 오늘은 서울시의 미세먼지 대책에 대해 알아보겠습니다.",
      "timing": {
        "duration_sec": 6,
        "cue_points": [
          { "time_offset_sec": 0.0, "action": "ticker_in", "target_slot_id": "ticker" },
          { "time_offset_sec": 5.5, "action": "ticker_out", "target_slot_id": "ticker" }
        ]
      },
      "cg": {
        "lower_third": null,
        "ticker": {
          "text": "서울시 미세먼지 대책 발표",
          "scroll": false
        },
        "logo_visible": true
      },
      "media_slots": [
        {
          "slot_id": "main_video",
          "slot_type": "video",
          "required": true,
          "selected_asset": {
            "candidate_id": "cand_001_1",
            "trim": { "in_point_sec": 0.0, "out_point_sec": 6.0 }
          },
          "candidates": [
            {
              "candidate_id": "cand_001_1",
              "rank": 1,
              "source": "ai",
              "segment": {
                "segment_id": "seg_aerial_seoul",
                "source_filename": "seoul_aerial_broll.mp4",
                "start_time": 45.0,
                "end_time": 55.0,
                "duration": 10.0,
                "thumbnail_url": "https://storage.../thumb_seg_aerial.jpg",
                "proxy_url": "https://storage.../proxy_seg_aerial.mp4",
                "original_url": "https://storage.../original_seg_aerial.mp4"
              },
              "relevance_score": 0.82,
              "relevance_reason": "서울 항공 촬영 영상으로 뉴스 오프닝에 적합"
            },
            {
              "candidate_id": "cand_001_2",
              "rank": 2,
              "source": "ai",
              "segment": {
                "segment_id": "seg_seoul_street",
                "source_filename": "seoul_street_broll.mp4",
                "start_time": 12.0,
                "end_time": 22.0,
                "duration": 10.0,
                "thumbnail_url": "https://storage.../thumb_seg_street.jpg",
                "proxy_url": "https://storage.../proxy_seg_street.mp4",
                "original_url": "https://storage.../original_seg_street.mp4"
              },
              "relevance_score": 0.71,
              "relevance_reason": "서울 거리 풍경으로 미세먼지 관련 분위기 표현 가능"
            }
          ]
        }
      ],
      "ai_hints": {
        "keywords": ["서울시", "미세먼지", "오프닝"],
        "scene_type_suggestion": "b-roll",
        "notes": "개방적인 서울 전경 또는 하늘 장면 권장"
      }
    },
    {
      "scene_id": "s003",
      "order": 3,
      "label": "인터뷰",
      "narration": "환경부 김철수 과장은 '전기차 보급 확대가 주효했다'고 말했습니다.",
      "timing": {
        "duration_sec": 7,
        "cue_points": [
          { "time_offset_sec": 0.5, "action": "lower_third_in", "target_slot_id": "lower_third" },
          { "time_offset_sec": 4.0, "action": "lower_third_out", "target_slot_id": "lower_third" }
        ]
      },
      "cg": {
        "lower_third": {
          "title": "김철수",
          "subtitle": "환경부 대기환경정책과 과장",
          "style": "default"
        },
        "ticker": null,
        "logo_visible": true
      },
      "media_slots": [
        {
          "slot_id": "main_video",
          "slot_type": "video",
          "required": true,
          "selected_asset": null,
          "candidates": [
            {
              "candidate_id": "cand_003_1",
              "rank": 1,
              "source": "ai",
              "segment": {
                "segment_id": "seg_interview_kim",
                "source_filename": "interview_envmin_20260305.mp4",
                "start_time": 125.3,
                "end_time": 133.8,
                "duration": 8.5,
                "thumbnail_url": "https://storage.../thumb_interview_kim.jpg",
                "proxy_url": "https://storage.../proxy_interview_kim.mp4",
                "original_url": "https://storage.../original_interview_kim.mp4"
              },
              "relevance_score": 0.95,
              "relevance_reason": "환경부 관계자 인터뷰 장면, 나레이션과 직접 대응"
            }
          ]
        }
      ]
    }
  ],
  "assets": {
    "background_music": null,
    "closing_slate": {
      "type": "logo",
      "duration_sec": 2.0
    }
  },
  "render": {
    "resolution": "1920x1080",
    "fps": 30,
    "codec": "h264",
    "audio_sample_rate": 48000
  }
}
```

---

## 스키마 버전 관리 정책

| 버전 | 변경 규칙 |
|------|-----------|
| Patch (1.0.x) | 필드 추가 (하위 호환) |
| Minor (1.x.0) | 기존 필드 변경, 새 슬롯 타입 추가 |
| Major (x.0.0) | 구조적 변경, 하위 비호환 |

---

## 파일 네이밍 규칙

```
{production_id}_v{version}_{status}.production.json

예시:
prod_20260306_001_v1_draft.production.json
prod_20260306_001_v2_reviewed.production.json
prod_20260306_001_v3_master.production.json
```

---

*관련 문서: [PIPELINE_SPEC.md](./PIPELINE_SPEC.md), [TEMPLATE_SPEC.md](./TEMPLATE_SPEC.md)*
