# haeundae-diorama

**▶ 디오라마 바로 보기: https://pickytomato.github.io/haeundae-diorama/**

부산 해운대구(약 7.0 × 5.7 km)를 실제 지도와 지형 고도로 만든 3D 디오라마 웹페이지입니다.

## 기능

- OpenStreetMap 기반 건물 4,600여 동, 도로, 해안선, 지형 (높이 1.5배 과장)
- 명소 25곳: 확대 보기, 대표 사진, 운영 정보, 예약 링크, 가까운 지하철역
- 투어 코스 9개: 지역 코스 5개와 계절 테마 4개, 하루 일정 검토 포함
- 계절 전환: 수종별 나무 색, 겨울 낙엽, 동백꽃, 여름 파라솔, 계절별 지면 색
- 시각 막대(00:00~24:00): 계절별 대표일 기준으로 계산한 해의 고도·방위에 맞춰 햇빛, 그림자, 노을, 하늘색, 야간 조명이 바뀜. ▶ 버튼이나 T 키로 하루를 48초에 재생. 투어 중에는 일정표 시각으로 맞춰짐
- 장면 링크: 시각이나 계절을 바꾸면 주소에 담겨, 링크를 열면 같은 장면이 열림 (예: `#cheongsapo?t=1720&s=autumn`)
- 확대 정도에 따른 표시 정리: 멀리서는 대표 명소만 이름을 보이고 나머지는 작은 점으로, 지하철역 표시는 숨김(노선은 모형 판 안쪽만 그림)
- 데스크톱에서 오른쪽 명소 목록 접기 (상태 기억)
- 폰용 가벼운 설정: 해상도 1.5배 상한, 그림자 맵 2048, 나무 약 1.5만 그루(나무 그림자 없음), 지면 텍스처 2048. 화면을 돌리거나 날아가는 동안에는 해상도를 낮추고 멈추면 되돌림
- 지도 이동 도구: 두 번 클릭(터치는 두 번 탭)하면 그 지점으로 다가감, 나침반(누르면 북쪽 정렬), 축척 막대
- 지하철 2호선·동해선 역, 출입구, 노선 표시

## 실행

`index.html`을 브라우저로 열면 됩니다. three.js r128과 OrbitControls는 CDN에서 불러오므로 인터넷 연결이 필요합니다.

## 파일

- `index.html` — 페이지와 3D 장면 코드
- `data.js` — OpenStreetMap과 지형 데이터를 가공한 모형 데이터
- `photos/` — 명소 대표 사진 (Wikimedia Commons)
- `cover.jpg` — 링크 공유 미리보기 이미지 (이 디오라마의 가을 17:20 장면)

## 데이터 출처와 라이선스

- 지도 데이터: © OpenStreetMap 기여자, [ODbL](https://opendatacommons.org/licenses/odbl/) 라이선스. `data.js`와 페이지에 포함된 역·노선 데이터는 OSM 데이터를 가공한 것입니다.
- 고도: Terrain Tiles
- 사진: 각 사진은 원 라이선스를 따릅니다. 페이지의 명소 카드에도 촬영자와 라이선스가 표시됩니다.

| 파일 | 촬영자 | 라이선스 | 원본 |
|---|---|---|---|
| `photos/beach.jpg` | StephNurnberg | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haeundae_Beach_in_Busan.jpg) |
| `photos/dongbaek.jpg` | Mobius6 | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nurimaru_APEC_House_20200522_002.jpg) |
| `photos/bay101.jpg` | Lin Xiangru | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_Bay_101_sign_and_illuminated_sailboat_in_Busan.jpg) |
| `photos/marine-city.jpg` | Brit in Seoul | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Marine_City,_Busan.jpg) |
| `photos/lct.jpg` | A Fun Couple | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haeundae_Beach_and_Haeundae_LCT_The_Sharp.jpg) |
| `photos/blueline.jpg` | VN.NguyenDucDuy | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sky_Capsule_train_at_Haeundae_Blueline_Park,_Busan.jpg) |
| `photos/dalmaji.jpg` | StephNurnberg | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:View_of_Dalmaji_Hill.jpg) |
| `photos/cheongsapo.jpg` | Andrewssi2 | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cheongsapo.jpg) |
| `photos/aquarium.jpg` | Ryan Bodenstein | CC BY 2.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sea_Life_Busan_Aquarium_05.jpg) |
| `photos/gunam.jpg` | Pranay chakraborty 2004 | CC BY 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Crowds_at_the_crosswalk_on_Gunam-ro_Culture_Square,_Haeundae,_at_twilight.jpg) |
| `photos/market.jpg` | HappyMidnight | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haeundae_market_(%ED%95%B4%EC%9A%B4%EB%8C%80%EC%8B%9C%EC%9E%A5).JPG) |
| `photos/onsen.jpg` | Abasaa | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Haeundae_Spa_Center.JPG) |
| `photos/haeridan.jpg` | T21235t | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Duplit-haeridangil-cafe.jpg) |
| `photos/bexco.jpg` | Michiel1972 | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Busan_BEXCO.jpg) |
| `photos/shinsegae.jpg` | Modamoda | CC BY-SA 3.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Shinsegye_Dept_store_Centum_city.JPG) |
| `photos/cinema.jpg` | 399scout | CC BY-SA 4.0 | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Busan_Cinema_Center.jpg) |
