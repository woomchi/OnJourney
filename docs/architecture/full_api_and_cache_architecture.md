# API 호출 및 캐시 아키텍처 구현 기준서

> 이 문서는 현재 라우트와 서비스 구현을 요약합니다. 모든 기능이 동일한 캐시 계층이나 실패 대체 동작을 사용하는 것은 아닙니다.
> 구현 확인 기준: 2026-12-30

## 1. 요청 흐름

```mermaid
flowchart LR
    Client[Next.js UI / TanStack Query / Zustand]
    Routes[Next.js API Routes]
    Services[도메인 서비스]
    Cache[기능별 캐시]
    Providers[Kakao / Naver / ODsay / 공공 API / Supabase]

    Client --> Routes --> Services --> Cache
    Cache --> Providers
    Services --> Providers
```

라우트는 입력 검증과 응답 구성을 담당하고, 외부 서비스 호출과 도메인 처리는 `src/lib/services/`, `src/lib/transit/`, `src/lib/infrastructure/`에 나뉘어 있습니다. 검증 및 응답 방식은 라우트마다 다르며 API 호출마다 캐시와 오류 처리도 다르므로 아래 표를 서비스별 기준으로 사용합니다.

## 2. 주요 라우트와 실제 제공자

| 라우트 | 서비스 및 제공자 | 현재 캐시·대체 동작 |
| --- | --- | --- |
| `/api/directions/public` | `kakaoTransitService` → Kakao Transit | `unstable_cache` 1시간. 좌표는 소수점 4자리로 정규화. 경로 없음은 빈 결과, 일시 오류는 예외 처리 |
| `/api/directions/car` | `directionsOrchestrator` → Naver Directions 5 (차량), Kakao Walking (도보) | 차량 fetch 캐시 4시간/30분 동적 TTL. 도보는 `unstable_cache` 1시간. API 실패 시 예상 경로/직선 경로 fallback |
| `/api/directions/walk-detail` | Kakao Walking | `unstable_cache` 1시간 |
| `/api/directions/intercity` | ODsay 장거리 경로 | 60km 이상 또는 도서 지역 조건. 메모리 + 로컬 파일 14일 캐시, ODsay 일일 25회 가드 |
| `/api/directions-waypoints` | Naver Directions 5 경유지 경로 | Next.js fetch 캐시 1시간 |
| `/api/subway/total` | 서울시 전역 실시간 도착 정보 | Upstash Redis → Single-Flight → `unstable_cache`, 각각 15초 TTL |
| `/api/subway/positions` | 서울시 실시간 위치 및 지역별 시간표 서비스 | 수도권 열차 위치는 위와 같은 15초 캐시. 지역별 시간표는 별도 서비스/정적 데이터 |
| `/api/subway/realtime` | 서울시 단일 역 도착 정보 | 응답은 `no-store`; 전역 Redis 캐시 경로와 동일하지 않음 |
| `/api/bus/positions` | `BusPositionService` 및 지역별 버스 서비스 | 인메모리 LRU, 일부 정적 노선 파일 캐시. 대구 서비스는 선택적으로 Redis L2 사용 |
| `/api/realtime/bus/[region]/[stationId]` | `RealtimeTransitService` 및 지역별 제공자 | 지역 서비스별로 다름. 대구 도착/노선 데이터는 L1 메모리 + Redis L2, 모든 지역 공통 Redis는 아님 |
| `/api/places` | Kakao Local 및 `placesService` | 장소 검색 fetch 캐시 30초, 인기도 집계 `unstable_cache` 600초 |
| `/api/transit/schedule` | `intercityTransitScheduleService` | 열차/버스 운행 시간표 조회는 비활성 응답. 좌표가 제공되면 ODsay로 첫 구간 경로만 조회할 수 있음 |

## 3. 캐시 계층

### 클라이언트

TanStack Query 기본값은 `staleTime` 30분, `gcTime` 1시간이며 IndexedDB에 성공한 쿼리를 영속화합니다. 실시간 버스·지하철, 노선 위치, 시간표 쿼리는 IndexedDB 영속화 대상에서 제외됩니다. 개별 훅은 기본값을 재정의할 수 있습니다.

### 서버 및 외부 캐시

- Next.js `unstable_cache` 및 `fetch` 캐시는 길찾기, 장소 검색 등 서비스별로 사용하며 TTL은 서로 다릅니다.
- `LruTtlCache`는 버스 위치·노선 데이터 등 일부 서비스의 프로세스 내 캐시입니다.
- 버스 노선 및 시외 경로에는 로컬 파일 기반 캐시도 존재합니다. 이는 인스턴스 간 공유 캐시가 아닙니다.
- Upstash Redis는 현재 지하철 전역 도착/열차 위치와 대구 버스 일부 데이터에서만 사용됩니다. 환경변수가 없거나 Redis 요청이 실패하면 해당 서비스는 Redis 미스 경로로 진행합니다.

따라서 프로젝트 전체를 “클라이언트 → 서버 → Redis”의 공통 3단계 캐시로 설명하지 않습니다. 각 서비스 표의 실제 구성을 기준으로 합니다.

## 4. ODsay 및 캐시 무효화 유의사항

- 일반 대중교통 경로는 Kakao Transit을 사용합니다. ODsay 장거리 경로는 `/api/directions/intercity`에서 조건부로 사용하며, 버스 노선 메타데이터 조회에도 ODsay 어댑터가 사용됩니다.
- ODsay 쿼터 가드는 프로세스 메모리와 로컬 파일에 저장되므로 서버리스 인스턴스 전체의 원자적·공유 카운터가 아닙니다.
- `/api/admin/revalidate`는 Next.js 캐시 태그만 무효화합니다. Redis, 인메모리, 로컬 파일 캐시를 삭제하는 기능은 아닙니다.
- 열차·버스 시간표 데이터는 ODsay에서 조회하지 않습니다. 자세한 ODsay 경계는 [odsay_api_architecture.md](./odsay_api_architecture.md)를 참고합니다.

## 5. 클라이언트 데이터 및 여정 저장

여정 및 인증 데이터는 Supabase와 RLS를 사용하며, 클라이언트 상태는 Zustand 스토어에서 관리합니다. 여정 데이터 영속화와 API 캐시는 서로 다른 저장 경로이므로 동일한 캐시로 취급하지 않습니다.
