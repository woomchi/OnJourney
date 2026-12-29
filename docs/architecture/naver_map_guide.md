# 네이버 지도 React 구현 기준서

> 현재 지도 구성은 `react-naver-maps`의 `NavermapsProvider`와 `<NaverMap>`을 사용합니다. 이 문서는 현재 지도 인스턴스·이벤트·카메라 처리 패턴을 요약합니다.
> 구현 확인 기준: 2026-12-30

## 1. 지도 인스턴스와 컴포넌트 구조

- `QueryProvider`가 앱 하위에 `NavermapsProvider`를 제공합니다.
- `MapArea`는 `react-naver-maps`의 `<NaverMap>`을 렌더링하고, `ref` 콜백으로 지도 인스턴스를 받아 React 상태에 보관합니다. 직접 `new naver.maps.Map()`을 생성하지 않습니다.
- 마커와 경로는 `MapMarkers`, `MapRoutes` 등 하위 컴포넌트로 분리되어 있습니다.
- 카메라 이동과 bounds 처리는 `useMapCamera` 훅에 모여 있습니다. 새 카메라 기능은 이 훅과 기존 bounds 유틸리티를 우선 활용합니다.

## 2. SDK 이벤트 등록 및 해제

네이버 지도 이벤트는 `naver.maps.Event.addListener`로 등록하고, effect 정리 함수에서 각 listener를 `removeListener`로 해제합니다. 현재 `MapArea`는 드래그 시작/종료, `idle`, 클릭 이벤트를 처리하며, idle 지오코딩은 `useGeocodeOnIdle`로 분리되어 있습니다.

```ts
useEffect(() => {
  if (!map || !window.naver?.maps) return;

  const listener = window.naver.maps.Event.addListener(map, 'idle', handleIdle);
  return () => window.naver.maps.Event.removeListener(listener);
}, [map, handleIdle]);
```

이벤트 콜백에서 Zustand 상태를 반복 갱신할 때는 값 변경 여부를 비교해 불필요한 업데이트와 렌더 반복을 막습니다.

## 3. 카메라와 반응형 패딩

- `useMapCamera`가 `panTo`, `fitBounds`, 구간/여정 포커스를 처리합니다.
- 지도 패딩은 `useMapPadding`에서 계산합니다. `useMapCamera`는 최신 패딩을 ref에 보관해 카메라 명령이 오래된 값을 사용하지 않도록 합니다.
- fit 동작은 입력 bounds 검증, 이전에 적용한 bounds/데이터 비교, 화면 크기 변화량 확인으로 중복 실행을 제한합니다.
- 지연 실행 타이머는 ref에 보관하고 cleanup에서 정리합니다. 컴포넌트가 언마운트되거나 입력이 바뀌어도 오래된 카메라 작업이 남지 않게 합니다.

## 4. 변경 시 지침

1. 지도를 새로 생성하지 말고 `<NaverMap>`에서 전달되는 인스턴스를 사용합니다.
2. SDK 이벤트는 이벤트 리스너 패턴으로 등록하고 반드시 해제합니다.
3. UI 상태 변경과 SDK 카메라 명령을 분리하고, 카메라 제어는 `useMapCamera`에 추가합니다.
4. bounds/좌표를 적용하기 전에 유효성을 확인하고, 같은 상태를 이벤트마다 다시 기록하지 않습니다.
5. 프레임 단위 UI 애니메이션과 카메라 이동을 동기화하지 않습니다. 패딩이 바뀌면 계산된 패딩을 지도 옵션으로 갱신하고, 기존 카메라 중복 방지 로직을 따릅니다.

`MapArea.tsx`의 과거 라인 번호와 당시 무한 루프 분석은 [이전 가이드](./archive/naver_map_guide_previous.md)에 보존되어 있으며 현재 코드 위치나 수정 지침으로 사용하지 않습니다.
