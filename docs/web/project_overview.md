# OnJourney — 프로젝트 개요 & 현황

> **온저니(On-Journey)** — 다중 경유지 경로 최적화 서비스  
> 슬로건: *"당신의 모든 이동이 온전히, 여정이 되도록."*  
> 문서 현행화: 2026-12-30 · 최종 기능 개발: 2026-09-21 (Phase 13)
> **프로젝트 상태: 🔒 개발 종료 (Archived)** — 2026-08-28 1차 종료 후 개발을 재개했으며, 최종 이력은 Phase 13입니다. 회고록: [`docs/history/retrospective.md`](../history/retrospective.md)

---

## 1. 서비스 개요

n개의 방문지를 추가하고 드래그 앤 드롭으로 순서를 조정하면, 구간별 최적 경로와 이동수단을 자동 생성해주는 지도 기반 웹앱입니다.

**브랜드 철학:** 한국어 '온전히'와 영어 'On-Journey'의 언어유희. 문 밖을 나서는 순간부터 목적지에 닿기까지의 모든 평범한 이동을 하나의 소중한 여정으로 대한다는 철학을 담고 있습니다.

### 주요 타겟 유스케이스

| 유형 | 문제 | 해결 |
|------|------|------|
| 🎒 통학/출퇴근 | 매번 앱을 켜서 실시간 도착 정보 검색 | 경로를 '여정'으로 저장, 클릭 한 번으로 즉시 확인 |
| ✈ 뚜벅이 여행객 | 낯선 지역에서 경유지마다 경로 재검색 | 경유지 한 번에 저장 → 구간별 대중교통 정보 일괄 제공 |

---

## 2. 기술 스택

| 분류 | 기술 |
|------|------|
| 프레임워크 | Next.js 16.3.4 (App Router) + TypeScript 5 |
| 스타일링 | Tailwind CSS v4 + `shadcn/ui` (`@radix-ui/react-dialog`) |
| 지도 | `react-naver-maps` |
| 클라이언트 상태 | Zustand v5 (슬라이스 패턴: `journeyDataSlice` / `mapSlice` / `uiSlice`) |
| 서버 상태 | TanStack React Query v5 (persist 포함) |
| 백엔드/DB | Supabase (PostgreSQL + Auth) |
| 드래그 앤 드롭 | `@dnd-kit` (core / sortable / modifiers) |
| 애니메이션 | `framer-motion` v12 |
| GeoSpatial | `@turf/*` (bearing, distance, PIP, line-slice 등) |

### 외부 API 연동 현황

| API | 용도 | 상태 |
|-----|------|------|
| Kakao Transit | 일반 대중교통 경로·폴리라인 | ✅ |
| 네이버 Directions 5 | 차량 경로 (단일/다중 경유지) | ✅ |
| Kakao Mobility Walking | 일반 도보 경로·폴리라인 | ✅ |
| ODsay | 조건부 장거리 대중교통 경로, 버스 노선 메타데이터 | ✅ (제한적 사용) |
| **카카오 로컬 (키워드/카테고리 검색)** | 장소 검색 (네이버 → 카카오로 전환) | ✅ |
| 서울시 실시간 지하철 API | 지하철 실시간 도착 | ✅ |
| **서울시 실시간 열차 위치 API** | 열차 위치 조회 및 노선도 뷰 | ✅ |
| TAGO 전국 버스 도착 API | 버스 실시간 도착 | ✅ |
| 경기도 버스 도착 API | 경기도 버스 이중 조회 | ✅ |
| **부산 시내버스 실시간 API** | 부산 버스 도착 조회 | ✅ |
| **인천 버스 실시간 API** | 인천 버스 도착 조회 | ✅ |
| **대전 버스·지하철 실시간 API** | 대전 버스·도시철도 도착 조회 | ✅ |
| **Kakao Mobility Walking API** | 실제 도보 경로 탐색 | ✅ |

### 주요 의존성

| 패키지 | 용도 |
|--------|------|
| `react-naver-maps` | 지도 렌더링 |
| `zustand` | 클라이언트 상태 |
| `@tanstack/react-query` + persist | 서버 데이터 캐싱·영속화 |
| `@supabase/supabase-js` + `@supabase/ssr` | Supabase 연동 |
| `fast-xml-parser` | 공공 API XML 파싱 |
| `shadcn/ui` + `lucide-react` | UI 컴포넌트 |
| `date-fns` + `use-debounce` | 날짜/검색 유틸 |
| `xlsx` | 철도 운행거리 정적 데이터 처리 |
| `@dnd-kit/*` | 드래그 앤 드롭 (HTML5 Native DnD에서 전환) |
| `framer-motion` | 바텀 시트·애니메이션 |
| `@turf/*` | 지오스패셜 연산 (bearing, PIP, line-slice 등) |
| `idb-keyval` | IndexedDB 기반 쿼리 영속화 |
| `pg` | DB 마이그레이션 스크립트용 |
| `zod` | API 입력 스키마 검증 |

---

## 3. 구현 완료된 핵심 기능 (최종)

| 기능 | 상태 | 비고 |
|------|------|------|
| 여정 목록/전환 관리 | ✅ | 여러 여정 목록 확인 및 전환 |
| 여정 정보 수정 | ✅ | 여정명, 날짜, 이동수단 수정 모달 |
| 장소 검색 & 추가 | ✅ | 카카오 로컬 API + 현 지도 기준 재검색 + 카테고리 검색 |
| 드래그 앤 드롭 순서 조정 | ✅ | `@dnd-kit` 기반 / DB 동기화 |
| 장소/여정 다중 삭제 | ✅ | 편집 모드 체크박스 기반 일괄 삭제 |
| 지도 마커 연동 | ✅ | 순번 마커, 줌 이동, 그라디언트 핀 |
| 구간별 이동 경로 | ✅ | Kakao Transit (일반 대중교통) + Naver Directions 5 (차량) + Kakao Mobility Walking (도보); ODsay는 조건부 장거리 경로 |
| 이동 경로 시각화 | ✅ | 교통수단별 폴리라인, 방향 화살표, 환승 마커 |
| 이동 대안 선택 | ✅ | 대중교통/차량/도보 카테고리별 아코디언, DB 동기화 |
| 상세 경로 안내 패널 | ✅ | 대중교통 step-by-step / 차량 turn-by-turn |
| 세그먼트/스텝 포커스 | ✅ | 구간 클릭 → 하이라이트 + 줌 인 |
| 실시간 지하철 도착 및 시간표 | ✅ | 서울시 실시간 API와 지역별 서비스·로컬 시간표 데이터 |
| 실시간 버스 도착 정보 | ✅ | TAGO + 경기도 API 이중 조회 |
| 장거리 경로 및 예매처 링크 | ✅ | 조건에 맞는 ODsay 경로와 예매 링크 제공 |
| 모바일 PWA | ✅ | PWA Manifest + 바텀 시트 (`CustomBottomSheet`) |
| **도보 경로 (Kakao Mobility Walking API)** | ✅ | 실제 보행 경로 + 직선 경로 Fallback |
| **출발 시간 기반 경로 탐색** | ✅ | `DepartureTimePicker` UI + 3시간 단위 캐시 그룹화 |
| **지형 분류 (산/해변)** | ✅ | GeoJSON + Turf.js BBox+PIP 2단계 검증 |
| **검색 패턴 기반 장소 추천** | ✅ | `searchPatternService` + Gaussian Decay 거리 점수 |
| **카테고리 검색 칩** | ✅ | `MapCategoryChips`가 카테고리 검색어를 설정하고 새 검색을 실행; 결과 태그 기반 클라이언트 필터링은 미연결 |
| **GPS 트래킹** | ✅ (복구) | `useGPSTracking` hook 재구현 |
| **지하철 ETA 정밀 파싱** | ✅ | `SubwayMessageParser` (NFD 정규화, 다중 공백/자모 처리) |
| **클라이언트-서버 시각 동기화** | ✅ | `TimeOffsetManager` (RTT 보정, syncConfidence 산출) |
| **지하철 실시간 노선도 현황 뷰** | ✅ | `SubwayLineMapSheet` + `subwayPositionService` (열차 위치 타임라인 시각화) |
| **인천 버스 실시간 도착** | ✅ | `IncheonBusService` 연동 |
| **대전 버스·도시철도 실시간 도착** | ✅ | 대전 버스·지하철 실시간 정보 통합 |
| **버스 노선도 뷰** | ✅ | 버스 노선 실시간 현황 시트/모달 |
| **지하철 분기선 관리** | ✅ | 분기 노선 분기 방향 관리 방식 도입 |
| **여정 공유** | ✅ | `is_public` RLS 확장 + `/share/[journeyId]` SSR 뷰어 + 공유 토글/복사 모달 |
| **URL 기반 UI 상태 관리** | ✅ | `useUrlState` — 뒤로가기/앞으로가기 + 딥링크 지원 |

### 미완성 또는 비활성 기능

| 기능 | 비고 |
|------|------|
| 열차·고속/시외버스 운행 시간표 조회 | ODsay 쿼터 보호를 위해 비활성화. 예매처 링크는 제공하지만 시간표 결과는 제공하지 않음 |
| 여정 후기 기능 | 여정 복수 선택 → 후기 작성 |
| 여정 캘린더 | 캘린더 뷰에서 일정 시각화 |
| 택시 모드 | 대중교통/택시/자차 3모드 개편 |
| 역간거리 DB 자동 동기화 | 공공 API 연동 기반 주간 자동 업데이트 |
| SEO 최적화 | OpenGraph, JSON-LD, sitemap.xml 추가 |

---

## 4. 주요 아키텍처 파일

### 상태 관리

| 파일 | 설명 |
|------|------|
| `src/stores/slices/journeyDataSlice.ts` | 여정·장소 데이터 상태 슬라이스 |
| `src/stores/slices/mapSlice.ts` | 지도 상태 슬라이스 |
| `src/stores/slices/uiSlice.ts` | UI 상태 슬라이스 |
| `src/stores/journey-store.ts` | 여정 스토어 진입점 |
| `src/stores/map-store.ts` | 지도 스토어 진입점 |

### 핵심 서비스 레이어 (`src/lib/services/`)

| 파일 | 설명 |
|------|------|
| `directions/directionsOrchestrator.ts` | 차량 + 도보 통합 경로 오케스트레이터 |
| `directions/car/carRouteService.ts` | 네이버 Directions 5 차량 경로 |
| `directions/transit/kakaoTransitService.ts` | 카카오 대중교통 경로 (시내/광역) |
| `directions/transit/odsayTransitService.ts` | ODsay 장거리/시외 멀티모달 경로 (기차/고속버스/항공) |

| `directions/walk/kakaoWalkingService.ts` | Kakao Mobility Walking API 도보 경로 |
| `directions/walk/odsayWalkingService.ts` | ODsay 호환용 도보 경로 서비스 (현재 경로 API에서 미사용) |
| `directions/walk/walkFallbackService.ts` | 도보 Fallback (직선 거리 기반) |
| `directionsWaypointsService.ts` | 네이버 NCP 경유지 최적 경로 탐색 |
| `serverDirectionsService.ts` | 경로 탐색 서비스 파사드 (하위 호환 re-export) |
| `naverMapRouteService.ts` | 지도 유틸 (폴리라인 렌더러, Haversine) |
| `subwayService.ts` | 지하철 실시간·시간표 조회 및 정차역 순서 목록 |
| `subwayRealtimeService.ts` | 지하철 실시간 도착 서비스 (위치 API 조인 ETA 보정) |
| `subwayPositionService.ts` | 지하철 실시간 열차 위치 서비스 (15초 인메모리 캐시) |
| `subwayTotalRealtimeService.ts` | 지하철 전역 실시간 통합 서비스 |
| `daejeonSubwayService.ts` | 대전 도시철도 실시간 도착 서비스 |
| `busPositionService.ts` | 버스 실시간 위치 및 노선도 서비스 |
| `placesService.ts` | 카카오 API 장소 검색 + Gaussian Decay 랭킹 + 멀티 파이프라인 (v3) |
| `searchPatternService.ts` | 검색어 패턴 분석 + 카테고리 매핑 |
| `intercityTransitScheduleService.ts` | 장거리 시간표 응답 (시간표 조회 비활성, 좌표가 있으면 ODsay 첫 구간 경로 조회 가능) |
| `directionsService.ts` | 경로 탐색 통합 클라이언트 진입점 |
| `subwayMessageParser.ts` | 지하철 실시간 메시지(`arvlMsg2`) 정밀 파싱 (NFD 정규화, 신뢰도 산출) |

### 인프라 레이어 (`src/lib/infrastructure/`)

| 파일 | 설명 |
|------|------|
| `odsayAdapter.ts` | ODsay API Adapter + 도메인 에러 클래스 |
| `circuitBreaker.ts` | Circuit Breaker 패턴 (ODsay 장애 보호) |
| `odsayRateLimiter.ts` | ODsay 전용 요청 속도 제한기 |
| `subwayCacheService.ts` | 지하철 실시간 API 캐시 (Next.js unstable_cache 15초 워커 공유) |
| `busRoutePersistentCache.ts` | 버스 정류소 노선 정적 정보 파일시스템(로컬) 30일 영속 캐시 |

### 유틸리티 (`src/lib/utils/`)

| 파일 | 설명 |
|------|------|
| `lruCache.ts` | LRU + TTL 기반 인메모리 캐시 클래스 (`LruTtlCache`) |
| `routeUtils.ts` | 경로 관련 유틸 |
| `journeyUtils.ts` | 여정 관련 유틸 |
| `externalFetch.ts` | 외부 API 공통 Fetch 래퍼 |
| `timeOffsetManager.ts` | 클라이언트-서버 시각 오프셋 Singleton 관리 (지하철 ETA 보정) |
| `geoUtils.ts` | 지리 연산 유틸 |
| `busRegionUtils.ts` | 버스 지역 분류 유틸 |

### 피처 컴포넌트 (`src/features/`)

| 파일/디렉터리 | 설명 |
|------|------|
| `features/map/MapArea.tsx` | 네이버 지도 컴포넌트 (폴리라인, 마커, 포커스) |
| `features/map/MapMarkers.tsx` | 지도 마커 관리 |
| `features/map/MapRoutes.tsx` | 경로 폴리라인 렌더링 |
| `features/map/MapOverlays.tsx` | 지도 오버레이 |
| `features/map/MapFloatingControls.tsx` | 지도 플로팅 컨트롤 |
| `features/map/useMapCamera.ts` | 지도 카메라/줌 제어 훅 |
| `features/route/AlternativeRoutePanel.tsx` | 대안 이동 수단 패널 |
| `features/route/RouteGuidePanel.tsx` | 상세 경로 안내 패널 |
| `features/route/RoutePanels.tsx` | 경로 패널 조합 |
| `features/route/BusLineMapPanel.tsx` | 실시간 버스 노선도 및 위치 패널 |
| `features/route/SubwayLineMapPanel.tsx` | 실시간 지하철 노선도 및 열차 위치 패널 |

### UI 컴포넌트 (`src/components/`)

| 파일/디렉터리 | 설명 |
|------|------|
| `sidebar/JourneySidebar.tsx` | 사이드바 진입점 (여정/장소 관리) |
| `sidebar/ActiveJourneySidebar.tsx` | 활성 여정 전용 사이드바 |
| `sidebar/JourneyListSidebar.tsx` | 여정 목록 사이드바 |
| `sidebar/SearchOverlay.tsx` | 검색 오버레이 |
| `sidebar/FixedJourneyTimelineSheet.tsx` | 여정 타임라인 바텀 시트 (모바일) |
| `sidebar/JourneyPlayerHeader.tsx` | 여정 플레이어 헤더 |
| `sidebar/SidebarBottomActions.tsx` | 사이드바 하단 액션 버튼 |
| `common/CustomBottomSheet.tsx` | 통합 바텀 시트 컴포넌트 (framer-motion) |
| `places/PlaceCard.tsx` | 장소 카드 |
| `places/PlaceList.tsx` | 장소 목록 |
| `places/SegmentInfo.tsx` | 구간 이동 정보 |
| `places/TimelineNode.tsx` | 타임라인 노드 UI |
| `places/FittedDuration.tsx` | 소요시간 적응형 표시 |
| `transit/IntercityTransitScheduleWidget.tsx` | 장거리 노선 스케줄 위젯 |
| `transit/RealtimeArrivalCard.tsx` | 실시간 도착 정보 카드 |
| `transit/SegmentBusRealtimeChip.tsx` | 구간 버스 실시간 칩 |
| `transit/SegmentSubwayRealtimeChip.tsx` | 구간 지하철 실시간 칩 (노선도 뷰 트리거) |
| `transit/ReliabilityBadge.tsx` | 실시간 데이터 신뢰도 배지 |
| `route/RouteSegmentCard.tsx` | 경로 구간 카드 |
| `route/RouteSegmentCardStack.tsx` | 구간 카드 스택 레이아웃 |
| `route/RouteTimelineGaugeBar.tsx` | 경로 타임라인 게이지 바 |
| `route/PlaybackBar.tsx` | 재생 컨트롤 바 |
| `route/FareBreakdownTooltip.tsx` | 요금 내역 툴팁 |
| `route/CarGuideList.tsx` | 차량 경로 안내 목록 |
| `route/TransitGuideList.tsx` | 대중교통 상세 안내 목록 |
| `map/TransferMarkers.tsx` | 환승 마커 |
| `map/DirectionalStripes.tsx` | 방향 화살표 폴리라인 |
| `map/MapCategoryChips.tsx` | 카테고리 검색어 바로가기 칩 |
| `map/CustomOverlayView.tsx` | 범용 커스텀 오버레이 컴포넌트 |

### API Routes (`src/app/api/`)

| 라우트 | Method | 설명 |
|--------|:---:|------|
| `api/directions/public/` | GET | Kakao Transit 일반 대중교통 경로 |
| `api/directions/car/` | GET | 차량 + 도보 오케스트레이션 경로 (낮 4h / 밤 30m 동적 TTL) |
| `api/directions/walk-detail/` | GET | Kakao Mobility Walking 도보 상세 경로 |
| `api/directions/intercity/` | GET | 조건부 ODsay 장거리 대중교통 경로 |
| `api/directions-waypoints/` | GET | 네이버 NCP 경유지 포함 차량 경로 |
| `api/subway/realtime/` | GET | 지하철 역별 실시간 도착 정보 |
| `api/subway/positions/` | GET | 지하철 노선도 및 실시간 열차 위치 (15초 캐시) |
| `api/subway/total/` | GET | 서울시 지하철 전역 일괄 실시간 도착 (15초 캐시) |
| `api/bus/realtime/` | GET | TAGO + 경기도 버스 실시간 도착 |
| `api/bus/positions/` | GET | 버스 실시간 위치 및 노선도 |
| `api/realtime/bus/[region]/[stationId]/` | GET | 지역별 버스 실시간 도착 통합 |
| `api/places/` | GET | 카카오 장소 검색 (멀티 파이프라인 + 태깅) |
| `api/transit/schedule/` | GET | 열차·버스 시간표 조회 비활성; 좌표가 있으면 ODsay 첫 구간 경로 조회 |
| `api/admin/revalidate/` | POST | 관리자 캐시 강제 무효화 |
| `api/auth/naver/callback/` | GET | 네이버 로그인 OAuth 콜백 |

---

## 5. 아키텍처 패턴

- **Circuit Breaker**: ODsay API 연속 실패 시 즉시 Fallback 전환 (CLOSED → OPEN → HALF_OPEN)
- **ODsay 요청 속도 제한**: 동시 요청 2건, 요청 시작 간 최소 150ms, 429 응답 시 약 2.5초 쿨다운
- **ODsay 쿼터 가드**: `/api/directions/intercity`에만 일일 25회 하드캡 적용; 서버리스 인스턴스 간 전역 공유는 보장하지 않음
- **시간대별 동적 캐싱**: 평일/주말 × 낮(06~23시, 4h TTL) / 밤(23~06시, 30m TTL) 차량 경로 캐시
- **출발 시간 캐시 그룹화**: 3시간 단위로 rounding(`toKstCacheKeyGroup`) → 캐시 파편화 최소화
- **다층 인메모리 & 영속 캐싱**:
  - `subwayCacheService.ts`: Next.js `unstable_cache` 기반 15초 워커 공유 캐시
  - `LruTtlCache`: 정류소·노선 메타데이터 O(1) 인메모리 LRU 캐시
  - `busRoutePersistentCache.ts`: 버스 정류소 노선 파일시스템 30일 영속 캐시
- **Gaussian Decay 거리 점수**: 장소 검색 결과 거리 기반 랭킹
- **BBox+PIP 2단계 지형 검사**: O(1) BBox 선검사 후 Turf.js PIP 정밀 검증

---

## 6. 최근 업데이트 이력

### 2026-09-20 ~ 09-21 — Phase 13: 노선·지도 UX 보강 및 도보 경로 복구
- 버스·지하철 노선 뷰 로직 재설계 및 지도 오버레이 스택 도입
- 이동 상세 환승/탑승 마커와 대안 패널·재생 줌 UX 보강
- Kakao Mobility Walking API 기반 도보 길찾기 복구

### 2026-09-19 — Phase 12: 지역 도시철도 시간표 및 도착정보 확대
- 대구 1~3호선·대경선 103개 역 로컬 시간표 DB 및 도착 정보 엔진 구축
- 수도권 주요 광역/지선 철도와 광주 도시철도 시간표·도착 정보 추가
- 버스 정류소 매핑 및 일반 버스 정보 조회 보강

### 2026-09-18 — Phase 11: 버스 노선 위상 매칭 정교화
- **307번 버스 상행·하행 승차 오판정 문제 분석·해결** — `resolveActualBoardingInfo` 다차원 스코어링 로직 보강
- **`findBestMatchingStationIndex` 함수 신설** — ID·ARS 일치 → 명칭 일치 → 퍼지 → GPS 좌표 근접 폴백 4단계 우선순위
- **`tests/transit/busStationTopologyMatching.test.ts` 작성** — 4개 테스트 케이스, 타입 오류 0건, 테스트 전원 통과

### 2026-08-26 ~ 08-28 — Phase 10: 리팩토링 & 공유/URL 라우팅 (1차 개발 마무리)
- **대규모 리팩토링** (`01cd6d4`) — 프로젝트 전반 코드 구조 정리 및 컴포넌트 세부 분리
- **URL 라우팅 상태 관리 도입** (`eaa22cc`) — `useUrlState` 기반 딥링크, 뒤로가기/앞으로가기 연동
- **지하철 실시간 분기선 관리 방식 도입** (`334cdf1`) — 분기 노선 방향 관리 로직
- **지하철 실시간 표기명 파싱 보완** (`f4b4e5e`) — 추가 엣지케이스 처리
- 여정 공유 기능 (`is_public` RLS + `/share/[journeyId]` SSR 뷰어) 완성
- 에이전트 명세(`AGENTS.md`) 최신화 및 테스트 파일 보강

> Phase 10 이후 개발을 재개했습니다. 최종 코드 기능 커밋은 2026-09-21입니다.

### 2026-08-18 ~ 08-19 — Phase 9 연장: 실시간 커버리지 확대 & 버스 노선도 뷰
- **인천 버스 실시간 API 연동** (`6da140a`) — `IncheonBusService`
- **대전 버스·지하철 실시간 정보 도입** (`f6b164a`) — 대전 시내버스 + 도시철도 통합
- **버스 노선도 뷰 도입** (`f6b164a`) — 버스 노선 실시간 현황 시트 구현
- **PWA 실시간 정보 UI/UX 개선** (`7833c75`) — 바텀 시트 실시간 정보 뷰 개편
- 지하철 역간거리 정보 업데이트 및 파일 정리 (`9f09bc6`)
- 지하철 실시간 도착 정보 시스템 리팩토링 (`64d076a`)

### 2026-08-13 ~ 08-17 — Phase 9: 실시간 정확도 고도화 & 검색 엔진 v3
- `SubwayMessageParser` 구현 — `arvlMsg2` 메시지 정밀 파싱 (NFD 정규화, 다중 공백/자모 결합 처리, 신뢰도 점수)
- `TimeOffsetManager` 구현 — 클라이언트-서버 시각 오프셋 동기화 (RTT 보정, ETA 정확도 향상)
- 장소 검색 엔진 v3 적용 — Drop 방식 → `ServiceCategoryTag` 태깅 방식 전환, 멀티 파이프라인 병합
- `MapCategoryChips` 컴포넌트 — 카테고리 검색어 바로가기 (클릭 시 새 검색 실행; 결과 태그 기반 클라이언트 필터링은 미연결)
- 부산 시내버스 실시간 API 연동 (`BusanBusService`)
- UI 컴포넌트 대규모 확충: `HorizontalJourneyTimelineBar`, `ActiveJourneySidebar`, `RealtimeArrivalCard`, `SegmentBusRealtimeChip`, `SegmentSubwayRealtimeChip`, `ReliabilityBadge`, `CustomOverlayView` 등

### 2026-08-12 — 문서 현행화
- `project_overview.md` / `development_log.md` 현재 코드 기준으로 전면 업데이트

### 2026-07-30 — 모바일 UI 미세조정
- 이동 상세(`RouteGuidePanel`) 바텀 시트 최소 스냅 높이 10px 낮춤 (200 → 190px)
- 재생 컨트롤 플로팅바(`JourneyControlFloatingBar`) 화면 하단 기준 위치 10px 낮춤

### 2026-07-28 — 캐싱 전략 고도화
- 시간대별 캐시 키 분리 (평일/주말 × 낮/밤 4구간)
- `departureTime` 파라미터 추가 (3시간 단위 그룹화)
- 시간대별 동적 캐시 만료 시간 적용

### 2026-07-21 — 모바일 PWA & 바텀 시트
- PWA Manifest(`manifest.ts`) 적용 완료
- `framer-motion` 기반 통합 `CustomBottomSheet` 도입
- TIER 0~4 바텀 시트 UX 개선안 전체 반영 완료

### 2026-07-01 ~ 07-05 — 아키텍처 리팩토링
- Zustand v5 슬라이스 패턴 적용 (`mapSlice`, `journeyDataSlice`, `uiSlice`)
- `JourneySidebar` 모놀리식 코드 → `SearchOverlay`, `JourneyListSidebar` 등 분할
- `features/` 디렉터리 도입 (map, route, places 피처 분리)
- 애니메이션 폴리라인 렌더링 최적화

### 2026-06-24 ~ 07-01 — UI/UX & 성능
- `shadcn/ui` 도입, 경로 렌더링 애니메이션, 순서 기반 색상 테마
- HTML5 Native DnD → `@dnd-kit` 전환
- 사이드바 검색 모드 및 추천 기능
- 캐싱·리렌더링 최적화
