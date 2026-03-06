# MotionTube — 템플릿 시스템 명세 (Template System Spec)

> **상태**: 기획 진행 중
> **최초 작성**: 2026-03-06

---

## 1. 템플릿 시스템 개요

### 설계 원칙
1. **데이터-뷰 분리**: ProductionJSON(데이터)과 Remotion 컴포넌트(뷰)를 완전히 분리
2. **타입 안전성**: TypeScript 인터페이스로 props 계약 보장
3. **재사용성**: 동일 컴포넌트를 다양한 브랜드에 재적용 가능
4. **프리뷰-렌더 일관성**: 브라우저 프리뷰와 최종 렌더 결과 동일

### 템플릿 = 컴포넌트 코드 + 메타 JSON

```
templates/
├── news-lower-third/
│   ├── template.json          ← 메타데이터, 슬롯 정의, props 스키마
│   ├── NewsLowerThird.tsx     ← Remotion 컴포넌트
│   ├── components/            ← 서브 컴포넌트
│   │   ├── LowerThird.tsx
│   │   ├── Ticker.tsx
│   │   ├── LogoBug.tsx
│   │   └── MediaSlot.tsx
│   └── preview.jpg            ← 템플릿 미리보기 이미지
│
├── corporate-explainer/
│   ├── template.json
│   ├── CorporateExplainer.tsx
│   └── ...
│
└── infographic-data/
    ├── template.json
    ├── InfoGraphicData.tsx
    └── ...
```

---

## 2. template.json 스키마

```typescript
interface TemplateManifest {
  // 식별
  id: string;                    // "news-lower-third-v1"
  name: string;                  // "뉴스 하단 자막 템플릿"
  version: string;               // "1.2.0" (semver)
  category: TemplateCategory;
  description: string;

  // 호환성
  min_format_version: string;    // 지원하는 최소 ProductionJSON 버전

  // Remotion 설정
  remotion: {
    entry_component: string;     // 컴포넌트 파일 경로
    default_fps: 25 | 30;
    default_resolution: "1920x1080" | "3840x2160";
    default_duration_mode: "auto" | "fixed";
  };

  // 슬롯 정의
  slots: SlotDefinition[];

  // CG 요소 목록
  cg_elements: CGElementDefinition[];

  // 템플릿 수준 설정 스키마
  config_schema: JSONSchema;

  // 프리뷰
  preview_image: string;
  demo_production_url?: string;  // 샘플 ProductionJSON URL
}

type TemplateCategory =
  | "news"           // 뉴스/보도
  | "corporate"      // 기업 설명
  | "infographic"    // 인포그래픽
  | "documentary"    // 다큐멘터리
  | "youtube"        // 유튜브 스타일

interface SlotDefinition {
  slot_id: string;
  slot_type: "video" | "image" | "text" | "data_chart";
  label: string;                 // UI에 표시될 이름
  required: boolean;
  // 영상/이미지 슬롯의 경우
  aspect_ratio?: string;         // "16:9", "9:16", "1:1"
  max_duration_sec?: number;
  // 텍스트 슬롯의 경우
  max_length?: number;
  multiline?: boolean;
}

interface CGElementDefinition {
  element_id: string;
  element_type: CGElementType;
  label: string;
  default_visible: boolean;
  position: CGPosition;
  style_overridable: boolean;    // 브랜드 설정으로 오버라이드 가능 여부
}

type CGElementType =
  | "lower_third"
  | "ticker"
  | "logo_bug"
  | "chapter_title"
  | "fullscreen_graphic"
  | "bar_chart"
  | "line_chart"
  | "pie_chart"
  | "counter"

interface CGPosition {
  area: "top-left" | "top-center" | "top-right"
       | "middle-left" | "middle-center" | "middle-right"
       | "bottom-left" | "bottom-center" | "bottom-right"
       | "fullscreen";
  x_offset?: number;             // px 또는 % 오버라이드
  y_offset?: number;
}
```

---

## 3. 기본 템플릿 카탈로그

### 3.1 뉴스 하단 자막 (News Lower Third)

```
┌─────────────────────────────────────────────┐
│ [LOGO]                                      │  ← 우상단 로고
│                                             │
│           [메인 미디어 영역]                  │
│                                             │
│  ┌────────────────────────┐                 │
│  │ 김철수                  │  ← Lower Third  │
│  │ 환경부 대기환경정책과 과장│                 │
│  └────────────────────────┘                 │
│  ▐ 미세먼지 농도 15% 감소 (전년 대비) ▌       │  ← 하단 티커
└─────────────────────────────────────────────┘

슬롯: main_video (필수), insert_image (선택)
CG: logo_bug, lower_third, ticker
```

### 3.2 기업 설명 영상 (Corporate Explainer)

```
┌─────────────────────────────────────────────┐
│ [LOGO]              [날짜/기관명]             │
├─────────────────────────────────────────────┤
│              ┌──────────────────┐           │
│  [사이드      │   메인 미디어    │           │
│   텍스트      │   영역           │           │
│   패널]       │                 │           │
│              └──────────────────┘           │
├─────────────────────────────────────────────┤
│  ■■■ 챕터 타이틀 ■■■                        │
└─────────────────────────────────────────────┘

슬롯: main_video, side_image, side_text
CG: logo_bug, chapter_title, sidebar_text
```

### 3.3 인포그래픽 데이터 (Infographic Data)

```
┌─────────────────────────────────────────────┐
│ [LOGO]           [제목]                      │
├──────────────────┬──────────────────────────┤
│                  │                          │
│   [차트/그래프]   │   [데이터 설명 텍스트]    │
│   애니메이션      │                          │
│                  │   ▲ 15%                  │
├──────────────────┴──────────────────────────┤
│  [출처/footnote]                             │
└─────────────────────────────────────────────┘

슬롯: chart_data (필수), background_image (선택)
CG: logo_bug, title, counter, footnote
```

### 3.4 인터뷰 풀스크린 (Interview Fullscreen)

```
┌─────────────────────────────────────────────┐
│                                             │
│          [인터뷰 영상 - 전체 화면]            │
│                                             │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │ 김철수                               │   │  ← Lower Third
│  │ 환경부 대기환경정책과 과장             │   │
│  └──────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘

슬롯: interview_video (필수)
CG: lower_third (크고 강조된 버전)
```

---

## 4. Remotion 컴포넌트 가이드라인

### 4.1 기본 구조

```typescript
import { Composition, useCurrentFrame, useVideoConfig,
         interpolate, spring, Video, Img, AbsoluteFill } from "remotion";

// 모든 MotionTube 템플릿이 구현해야 하는 인터페이스
interface MotionTubeTemplateProps {
  scenes: SceneData[];
  brand: BrandConfig;
  renderMode: "preview" | "export";
  // 템플릿별 추가 config
  config: Record<string, unknown>;
}

// 컴포넌트 예시
const NewsLowerThirdTemplate: React.FC<MotionTubeTemplateProps> = ({
  scenes, brand, renderMode, config
}) => {
  const frame = useCurrentFrame();
  const { fps, durationInFrames } = useVideoConfig();

  // 현재 프레임에 해당하는 씬 찾기
  const currentSceneInfo = getCurrentScene(scenes, frame, fps);
  const { scene, sceneStartFrame, sceneLocalFrame } = currentSceneInfo;

  return (
    <AbsoluteFill>
      {/* 메인 미디어 */}
      <MediaSlotRenderer
        slot={scene.media_slots.find(s => s.slot_id === "main_video")}
        renderMode={renderMode}
      />

      {/* CG 레이어 (미디어 위에 오버레이) */}
      <CGLayer
        scene={scene}
        brand={brand}
        localFrame={sceneLocalFrame}
        fps={fps}
      />
    </AbsoluteFill>
  );
};
```

### 4.2 타이밍 유틸리티

```typescript
// 씬 배열을 프레임 기준으로 변환하는 유틸
function buildFrameMap(scenes: SceneData[], fps: number): FrameMap {
  let currentFrame = 0;
  return scenes.map(scene => {
    const startFrame = currentFrame;
    const durationFrames = Math.round(scene.timing.duration_sec * fps);
    currentFrame += durationFrames;
    return {
      scene,
      startFrame,
      endFrame: currentFrame - 1,
      durationFrames,
      // 큐포인트를 프레임으로 변환
      cuePointFrames: scene.timing.cue_points.map(cp => ({
        ...cp,
        frame: startFrame + Math.round(cp.time_offset_sec * fps)
      }))
    };
  });
}

// CG 애니메이션 진입/퇴장 처리
function getCGVisibility(
  cueIn: number,   // 프레임
  cueOut: number,  // 프레임
  currentFrame: number,
  fps: number
): number {  // 0.0 ~ 1.0 opacity
  const animFrames = Math.round(0.3 * fps);  // 0.3초 페이드
  if (currentFrame < cueIn || currentFrame > cueOut) return 0;
  const fadeIn = interpolate(currentFrame, [cueIn, cueIn + animFrames], [0, 1], { extrapolateRight: "clamp" });
  const fadeOut = interpolate(currentFrame, [cueOut - animFrames, cueOut], [1, 0], { extrapolateLeft: "clamp" });
  return Math.min(fadeIn, fadeOut);
}
```

### 4.3 미디어 처리 (프리뷰 vs 렌더)

```typescript
// 렌더모드에 따라 다른 미디어 URL 사용
function getMediaUrl(
  candidate: SelectedAsset,
  renderMode: "preview" | "export"
): string {
  if (renderMode === "export") {
    return candidate.segment?.original_url ?? "";
  }
  // 프리뷰: 저용량 프록시 사용
  return candidate.segment?.proxy_url ?? "";
}
```

---

## 5. 템플릿 개발 워크플로우

```
1. 디자이너: Figma에서 CG 레이아웃 설계
        ↓
2. 개발자: Remotion 컴포넌트로 구현
        ↓
3. template.json 작성 (슬롯 정의, CG 요소 목록)
        ↓
4. 샘플 ProductionJSON으로 로컬 테스트
   npx remotion preview
        ↓
5. 템플릿 등록 (DB + 컴포넌트 파일)
        ↓
6. 사용자 프리뷰 테스트
        ↓
7. 템플릿 갤러리에 공개
```

---

## 6. 향후 기능: 템플릿 에디터 (Visual Template Editor)

비개발자도 기본 레이아웃 조정이 가능한 시각적 에디터 (MVP 이후):

```
편집 가능 항목:
- CG 요소의 위치/크기 드래그 조정
- 색상/폰트 변경 (브랜드 설정 수준)
- 슬롯 영역 비율 조정

편집 불가 항목 (코드 레벨):
- 애니메이션 로직
- 새 CG 요소 타입 추가
- 복잡한 레이아웃 변경
```

---

*관련 문서: [ARCHITECTURE.md](./ARCHITECTURE.md), [JSON_SCHEMA.md](./JSON_SCHEMA.md)*
