# 비인간 생태 관계 지도

독산동 데이터센터와 안양천 사이의 땅을 대기, 동물, 식생, 도시 환경, 토양, 수계 여섯 층으로 분해한 축측 투영 지도입니다.
연세대학교 DSN8000-01 사회혁신디자인연구 팀 프로젝트 자료입니다.

지금 보이는 건물, 도로, 하천 모양은 **개념 모델**이며 실제 독산동 공간정보가 아닙니다.

## 보는 법

저장소 Settings → Pages에서 Branch를 `main`, 폴더를 `/ (root)`로 지정하면 `https://<계정>.github.io/<저장소>/`에서 열립니다.

## 고치는 법

| 바꿀 것 | 파일 |
|---|---|
| 화면, 비인간 요소, 연결 관계 | `index.html` (요소 목록은 `const E=[`, 연결은 `const REL=[`) |
| 현장 사진 | `photos/` 폴더와 `photos/photos.json` |
| 실제 지도 바탕 | `data/base.geojson` |

### 현장 사진 추가

1. 사진 파일을 `photos/` 폴더에 올립니다. 파일 이름은 영문, 숫자, `_`, `-`만 씁니다.
2. `photos/photos.json` 배열에 한 항목을 추가합니다. 사이트의 현장 사진 탭에서 사진을 고르고 위치를 찍으면 이 내용을 만들어 줍니다.

```json
[
  {"file": "anyang_bridge.jpg", "place": "안양천 교량 아래", "note": "배설물 흔적 확인", "element": "otter", "x": -250, "z": -40}
]
```

`element` 값: river, reclaim, drain, imperv, rsoil, dc, units, rail, homes, reed, restore, trees, otter, warbler, insects, fish, sound, railnoise, heat, light

`x`는 -300~300, `z`는 -200~200입니다.

### 실제 OSM 바탕으로 바꾸기

1. overpass-turbo.eu에서 독산동 724-4 주변을 화면에 맞춥니다.
2. 아래 질의를 실행합니다.

```
[out:json];(way["building"]({{bbox}});way["highway"]({{bbox}});way["railway"]({{bbox}});way["waterway"]({{bbox}});way["natural"]({{bbox}});way["landuse"]({{bbox}});way["leisure"]({{bbox}}););out geom;
```

3. Export → GeoJSON으로 받아 `data/base.geojson` 이름으로 올립니다.

바탕을 바꿔도 비인간 요소와 압력의 위치는 개념 배치로 남습니다.

## 근거 수준

- 관찰 기록: 현장조사나 인터뷰이가 직접 관찰한 것
- 문헌·자료: 행정 자료, 문헌, 전문가 답변으로 확인한 것
- 잠재·미검증: 영향이 있을 수 있으나 자료가 없는 것

수달 흔적은 보호를 위해 구간 단위로만 표시합니다. 정확한 출현 지점은 올리지 마세요.
