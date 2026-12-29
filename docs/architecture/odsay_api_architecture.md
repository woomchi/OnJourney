# ODsay 연동 구현 기준서

> 일반 대중교통 경로는 Kakao Transit을 사용합니다. 이 문서는 코드에서 확인한 ODsay 호출 지점과 쿼터 경계를 기록합니다.
> 구현 확인 기준: 2026-12-30

## 1. 호출 지점

| 호출 지점 | ODsay 사용 | 현재 동작 |
| --- | --- | --- |
| `/api/directions/intercity` | 장거리 대중교통 경로 | 직선거리 60km 이상 또는 도서 지역 이동일 때 `searchPubTransPathT`; 섬 연계는 `maasRP` |
| `/api/bus/positions` 내부 `BusPositionService` | 버스 노선/상세 정류장 경로 데이터 | `searchBusLane`, `busLaneDetail`을 통해 노선 메타데이터 조회 |
| `/api/transit/schedule` | 선택적 첫 구간 경로 | 좌표가 전달된 경우 서킷 브레이커를 통해 `searchPubTransPathT` 호출 가능. 열차/버스 운행 시간표 요청은 비활성 |
| 도보 경로 | 일반 경로는 Kakao Walking | ODsay 도보 서비스는 호환용으로 남아 있으나 현재 경로 API에서 호출하지 않음 |

시간표 조회 API는 호출하지 않습니다. 열차역 ID는 정적 매핑을 사용하고, 시간표 결과는 차단된 상태를 반환합니다. 지하철 시간표는 ODsay 대신 지역별 서비스와 로컬 데이터로 조회합니다.

## 2. 장거리 경로 흐름

1. `/api/directions/intercity`에서 요청값을 검증합니다.
2. `isIntercityEligible`이 직선거리 60km 이상 또는 섬 연계 여부를 판정합니다. 대상이 아니면 빈 결과를 반환합니다.
3. 좌표를 소수점 2자리로 정규화한 키로 14일 메모리/로컬 파일 캐시를 조회합니다.
4. 캐시 미스일 때 `OdsayQuotaGuard`가 일일 25회 하드캡을 확인합니다.
5. 육상 장거리에는 `searchPubTransPathT`, 제주·도서 연계에는 `maasRP`를 호출하고, 결과가 있으면 캐시에 저장합니다.

쿼터 가드는 ODsay 응답 성공 후 사용량을 기록합니다. 저장 위치가 프로세스 메모리와 로컬 파일이므로 서버리스 다중 인스턴스에서 전역 25회 제한을 보장하지 않습니다. 14일 경로 캐시도 Redis가 아닌 프로세스 메모리와 로컬 파일에 저장됩니다.

## 3. 공통 어댑터 및 보호 장치

`OdsayAdapter`는 Referer를 설정하고 `externalFetch`로 요청합니다. 어댑터 요청은 `odsayRateLimiter`를 통과하며, 제한은 최대 동시 2건, 요청 시작 간 최소 150ms입니다. 429 응답 감지 시 약 2.5초 쿨다운을 적용합니다. HTTP 및 본문 오류는 도메인 오류로 변환합니다.

서킷 브레이커는 연속 3회 실패 시 OPEN, 10초 후 HALF_OPEN을 시도하도록 설정되어 있습니다. 현재 확인된 사용처는 선택적 첫 구간 ODsay 조회와 호환용 ODsay 도보 서비스입니다. `/api/directions/intercity`의 장거리 경로 본 호출은 `OdsayAdapter`와 쿼터 가드를 사용하지만 서킷 브레이커로 감싸지 않습니다.

## 4. 쿼터 정책과 제한

- 일일 25회 하드캡은 `/api/directions/intercity` 경로에 적용됩니다.
- 이 가드는 `/api/directions/intercity`에만 연결되어 있습니다. `BusPositionService`의 버스 노선 메타데이터와 `/api/transit/schedule`의 선택적 첫 구간 경로는 이 가드에 포함되지 않습니다.
- `/api/transit/schedule`의 열차/버스 시간표 조회는 비활성화되어 있고, 열차역 이름의 ODsay 동적 검색도 차단되어 있습니다.
- Redis 기반의 전역 쿼터 계수기나 파일 캐시 무효화 연동은 구현되어 있지 않습니다.
- 사용처, 캐시 정책, 쿼터 범위가 바뀌면 이 문서와 `src/lib/infrastructure/odsayAdapter.ts`, `src/lib/infrastructure/odsayQuotaGuard.ts`를 함께 갱신합니다.
