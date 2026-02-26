# Tetris-Next: Strategic Plan & High-Level Blueprint

## Executive Summary

Next.js (TypeScript) + Canvas 2D 기반의 클래식 테트리스 웹 게임.
포트폴리오/학습 목적으로, 현대 테트리스 가이드라인(SRS, 7-bag)을 적용한 싱글플레이어 게임.
레트로 픽셀아트 스타일로 웹 브라우저 전용 배포.

## Goals

- 표준 테트리스 가이드라인(SRS 회전, 7-bag, wall kick) 준수
- Canvas 2D로 부드러운 60fps 게임 루프 구현
- 레트로 픽셀아트 시각 스타일
- 깔끔한 코드 아키텍처 (게임 엔진 / 렌더러 / UI 분리)
- 포트폴리오 품질의 완성도

## Non-Goals (Scope Out)

- Hold 기능
- Ghost piece (착지 위치 미리보기)
- 사운드/음악
- 멀티플레이어/온라인 대전
- 모바일 터치 조작
- 리더보드/백엔드 서버

---

## Requirements Summary

### Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | 10×20 보드 + 상단 숨김 2줄 (내부 10×22) | High |
| FR-02 | 7-bag 랜덤 시스템 | High |
| FR-03 | SRS 회전 + 기본 wall kick | High |
| FR-04 | ←/→ 좌우 이동 | High |
| FR-05 | ↓ 소프트드롭 (1pt/cell) | High |
| FR-06 | Space 하드드롭 (2pt/cell) | High |
| FR-07 | ↑ 시계방향(CW) 회전 | High |
| FR-08 | Z 반시계방향(CCW) 회전 | High |
| FR-09 | P 일시정지 / R 재시작 | Medium |
| FR-10 | 점수/레벨/라인 표시 | High |
| FR-11 | Next 피스 3개 미리보기 | High |
| FR-12 | 게임 오버 판정 (Lock Out) | High |

### Non-Functional Requirements

- **성능**: 60fps Canvas 렌더링, 입력 지연 < 16ms
- **브라우저**: Chrome, Firefox, Safari, Edge 최신 버전
- **반응형**: 데스크톱 브라우저 기본, 고정 비율 Canvas

---

## High-Level Architecture (C4 Level 1)

```
┌─────────────────────────────────────────────┐
│                  Browser                     │
│                                              │
│  ┌──────────────────────────────────────┐   │
│  │          Next.js App Shell           │   │
│  │  ┌─────────┐  ┌──────────────────┐   │   │
│  │  │  React   │  │   Canvas 2D      │   │   │
│  │  │   UI     │←→│   Game Board     │   │   │
│  │  │ Panel    │  │                  │   │   │
│  │  └─────────┘  └──────────────────┘   │   │
│  │       ↑               ↑              │   │
│  │       │    Events     │              │   │
│  │       └───────┐  ┌───┘              │   │
│  │               ▼  ▼                   │   │
│  │  ┌──────────────────────────────┐    │   │
│  │  │    Game Engine (Pure TS)     │    │   │
│  │  │  Board │ Piece │ Rotation    │    │   │
│  │  │  Scoring │ Randomizer        │    │   │
│  │  └──────────────────────────────┘    │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  ┌──────────────┐                           │
│  │ Keyboard Input│                          │
│  └──────────────┘                           │
└─────────────────────────────────────────────┘
```

### 핵심 레이어

| Layer | 역할 | 기술 |
|-------|------|------|
| **Game Engine** | 순수 게임 로직 (React 의존 없음) | TypeScript |
| **Renderer** | Canvas 2D 보드 렌더링 | Canvas API |
| **UI Shell** | 점수/레벨/다음피스 등 정보 패널 | React Components |
| **App Shell** | 라우팅, 레이아웃, 메타데이터 | Next.js App Router |

---

## Technology Stack

| Category | Choice | Rationale |
|----------|--------|-----------|
| Framework | Next.js 15 (App Router) | React 기반, SSR 메타데이터, 포트폴리오 배포 용이 |
| Language | TypeScript (strict) | 타입 안전성, 게임 상태 모델링 |
| Rendering | Canvas 2D API | 픽셀 단위 제어, 레트로 스타일 적합 |
| Styling | CSS Modules or Tailwind | UI 패널 스타일링 |
| Deploy | Vercel | Next.js 최적 배포 플랫폼 |
| Font | 픽셀 폰트 (Press Start 2P 등) | 레트로 분위기 |

---

## Key Architecture Decisions

### ADR-001: Pure TS Engine + React Shell 분리

- **Context**: Canvas 게임 루프와 React 렌더 사이클이 충돌할 수 있음
- **Decision**: 게임 로직을 순수 TypeScript로 분리, React는 UI Shell만 담당
- **Rationale**: requestAnimationFrame 루프가 React와 독립 동작, 게임 로직 단위 테스트 가능
- **Consequence**: Engine → UI 상태 전달을 위한 콜백/이벤트 패턴 필요

### ADR-002: Client-Side Only 렌더링

- **Context**: Canvas, keyboard 이벤트는 브라우저 전용 API
- **Decision**: `'use client'` + `dynamic import (ssr: false)` 패턴 사용
- **Rationale**: Next.js 공식 가이드 패턴, SSR 충돌 방지
- **Consequence**: 게임 컴포넌트는 CSR, 레이아웃/메타데이터는 SSR 유지

### ADR-003: Canvas(Board) + HTML(Info Panel) 하이브리드

- **Context**: 보드는 픽셀 렌더링, 점수/레벨은 텍스트 UI
- **Decision**: 보드 → Canvas, 정보 패널 → React HTML 컴포넌트
- **Rationale**: 각 영역에 최적 기술 적용, 접근성 향상
- **Consequence**: Canvas 크기와 HTML 레이아웃 조화 필요

---

## Component Structure

```
src/
├── app/                        # Next.js App Router
│   ├── layout.tsx              # Root layout + metadata + pixel font
│   ├── page.tsx                # Main page (dynamic import)
│   └── globals.css             # Global styles, pixel font import
│
├── game/                       # Pure Game Engine (No React)
│   ├── types.ts                # 모든 타입 정의
│   ├── constants.ts            # 보드 크기, SRS 데이터, 속도 테이블
│   ├── board.ts                # Board 상태, 충돌 감지, 라인 클리어
│   ├── piece.ts                # 테트로미노 정의, 모양 데이터
│   ├── rotation.ts             # SRS 회전 + wall kick 로직
│   ├── randomizer.ts           # 7-bag 랜덤 시스템
│   ├── scoring.ts              # 점수 계산, 레벨 진행
│   ├── input.ts                # 키보드 입력 처리
│   └── engine.ts               # 메인 게임 루프, 상태 머신
│
├── renderer/                   # Canvas 렌더링
│   ├── board-renderer.ts       # 보드 + 피스 Canvas 렌더링
│   └── colors.ts               # 레트로 컬러 팔레트
│
├── components/                 # React UI Components
│   ├── TetrisGame.tsx          # 메인 게임 컴포넌트 (Canvas + UI 조합)
│   ├── GameBoard.tsx           # Canvas 마운트 컴포넌트
│   ├── ScorePanel.tsx          # 점수/레벨/라인 표시
│   ├── NextPreview.tsx         # Next 3 피스 미리보기
│   └── GameOverlay.tsx         # 일시정지/게임오버 오버레이
│
└── hooks/                      # Custom Hooks
    └── useGameEngine.ts        # 게임 엔진 생명주기 관리
```

---

## Data Model (Core Types)

```typescript
// 게임 상태 머신
type GameState = 'idle' | 'playing' | 'paused' | 'gameOver';

// 테트로미노 타입
type PieceType = 'I' | 'O' | 'T' | 'S' | 'Z' | 'J' | 'L';

// 회전 상태 (SRS 표준)
type RotationState = 0 | 1 | 2 | 3; // 0=spawn, 1=CW, 2=180, 3=CCW

// 보드 셀 (0=빈칸, PieceType=잠긴 블록)
type Cell = PieceType | null;

// 보드 그리드 (22행 × 10열, 상위 2행 숨김)
type Board = Cell[][];

// 게임 UI 상태 (Engine → React 전달)
interface GameUIState {
  score: number;
  level: number;
  lines: number;
  nextPieces: PieceType[];  // 3개
  gameState: GameState;
}
```

---

## Scoring & Level System

| Action | Points |
|--------|--------|
| Single (1줄) | 100 × level |
| Double (2줄) | 300 × level |
| Triple (3줄) | 500 × level |
| Tetris (4줄) | 800 × level |
| Soft Drop | 1 × cells |
| Hard Drop | 2 × cells |

- **레벨업**: 10줄 클리어마다 레벨 +1
- **시작 레벨**: 1
- **속도**: 레벨별 자동 낙하 간격 감소 (1000ms → 레벨에 따라 감소)

---

## Implementation Phases

### Phase 1: 프로젝트 셋업 & 코어 타입
- Next.js 프로젝트 초기화 (TypeScript, App Router)
- 타입 정의 (types.ts)
- 상수 정의 (constants.ts — SRS 데이터, 피스 모양, 컬러)
- 테트로미노 데이터 (piece.ts)

### Phase 2: 게임 엔진 코어
- Board 로직 (grid, 충돌 감지, 라인 클리어)
- SRS 회전 + wall kick (rotation.ts)
- 7-bag 랜덤 시스템 (randomizer.ts)
- 피스 이동 (좌/우/아래/하드드롭)

### Phase 3: 게임 루프 & 스코어링
- requestAnimationFrame 기반 게임 루프
- 자동 낙하 (gravity) + 레벨별 속도
- 점수/레벨 시스템
- Lock delay (기본 500ms)
- 게임 상태 머신 (idle/playing/paused/gameOver)

### Phase 4: 렌더링 & UI
- Canvas 렌더러 (보드, 활성 피스, 잠긴 블록)
- 레트로 픽셀아트 컬러 팔레트
- React UI 패널 (점수/레벨/라인)
- Next 3 피스 미리보기
- 키보드 입력 연결
- 일시정지/게임오버 오버레이

### Phase 5: 마무리
- 반응형 Canvas 크기 조정
- 픽셀 폰트 적용
- 라인 클리어 애니메이션 (간단한 플래시)
- 시작 화면

---

## Risk Register

| Risk | 확률 | 영향 | 완화 전략 |
|------|------|------|-----------|
| SRS wall kick 구현 버그 | 중 | 높음 | 공식 SRS 데이터 테이블 사용, 단위 테스트 |
| Canvas 렌더링 성능 | 낮음 | 중 | 단순 2D, dirty rect 최적화 가능 |
| 키보드 입력 반응성 | 낮음 | 중 | 네이티브 keydown 이벤트 사용 |
| Next.js SSR 충돌 | 낮음 | 높음 | 'use client' + dynamic(ssr:false) 패턴 |
| Canvas 크기 반응형 이슈 | 중 | 낮음 | 고정 비율 + CSS transform 스케일링 |

---

## Success Criteria

- [ ] 10×20 보드에서 테트리스 플레이 가능
- [ ] 7종 테트로미노가 SRS 회전으로 정상 동작
- [ ] Wall kick이 표준 SRS 데이터에 따라 동작
- [ ] 7-bag 랜덤으로 피스 출현
- [ ] 점수/레벨/라인이 정확히 계산됨
- [ ] Next 3 피스가 정확히 표시됨
- [ ] 모든 키보드 조작이 반응
- [ ] 일시정지/재시작 정상 동작
- [ ] 게임 오버 판정 정상 동작
- [ ] 60fps 부드러운 렌더링
- [ ] 레트로 픽셀아트 스타일 적용
