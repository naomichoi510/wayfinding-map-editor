# 실내지도 시설 편집기

SVG 실내지도를 열고, 피그마 범례(Map Components · 실내지도)의 아이콘과 매장 라벨을 올려 편집하는 HTML 파일 하나짜리 편집기입니다.

- `index.html`을 브라우저로 열면 됩니다. 인터넷·설치 필요 없음.
- station-indoor-map 스킬로 만든 SVG와 피그마에서 내보낸 SVG(글자 외곽선 포함)의 기존 아이콘·글자·블록도 선택해서 옮기기, 한국어·영어 글자 고치기, 삭제가 됩니다.
- 저장한 SVG는 원본 지도에 `map-additions` 그룹(stores / facilities / icons / labels)이 더해진 형태이며, 다시 열면 이어서 편집할 수 있습니다.

## CMS 안에 넣어 쓰기 (embed 모드)

`index.html?embed=1` 로 열면 위쪽 머리줄이 숨겨지고 왼쪽 도구 패널에 `층` 목록이 나타납니다. 관리자 화면(CMS)과는 `postMessage` 로만 주고받으며, 지도 데이터 처리·저장·좌표 계산 코드는 그대로입니다.

- CMS → 편집기: `wf:floors {floors:[{id,name,code}], selectedId}`, `wf:load {svgText, name}`
- 편집기 → CMS: `wf:ready`, `wf:select-floor {floorId}`, `wf:add-floor`, `wf:floor-menu {floorId, action}` (`edit` · `replace-svg` · `replace-plan` · `delete`), `wf:changed {svgText}`
- 부모 창의 origin 은 `parentOrigin` 쿼리로 지정할 수 있고, 없으면 편집기와 같은 origin(self.origin) 만 받습니다.
