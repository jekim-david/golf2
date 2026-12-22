# Third-party notices

밸런스 골프는 아래 외부 구성 요소를 사용합니다. 이 구성 요소들은 각자의 라이선스를 따르며, 저장소의 LICENSE(모든 권리 보유)는 이 구성 요소들에는 적용되지 않습니다.

## three.js (r128)
- 용도: 3D 렌더링 엔진 (cdnjs에서 불러옴)
- 라이선스: MIT License
- 출처: https://github.com/mrdoob/three.js

```
The MIT License

Copyright © 2010-2021 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## Jua (글꼴)
- 용도: 게임 화면 글꼴 (Google Fonts에서 불러옴)
- 디자인: Woowahan Brothers
- 라이선스: SIL Open Font License 1.1 — https://openfontlicense.org
- 출처: https://fonts.google.com/specimen/Jua

## Poly Haven 사진 자료 (assets 폴더)
- 용도: 하늘 배경과 조명, 잔디·모래 질감, 나뭇잎·솔잎·나무껍질 질감
- 라이선스: CC0 1.0 (퍼블릭 도메인, 상업적 사용 가능, 출처 표시 의무 없음) — https://polyhaven.com/license
- 원본: Kloofendal 48d Partly Cloudy (Pure Sky), Leafy Grass, Sand 01, Bark Brown 02, Tree Small 02(잎), Fir Tree 01(솔잎), Belfast Sunset (Pure Sky)(노을 하늘), Lichen Rock(바위) — https://polyhaven.com
- 게임용으로 크기를 줄이고 잘라 다시 구성했습니다.

## MakeHuman 선수 모델 (assets/golfer_m.glb, golfer_f.glb)
- 용도: 남녀 선수의 몸, 얼굴, 머리카락, 옷, 신발
- 제작: MakeHuman 커뮤니티의 MPFB(Blender 확장)로 생성, makehuman_system_assets_cc0 자료 사용
- 라이선스: MakeHuman으로 만든 모델과 CC0 자료집은 CC0 1.0 (상업적 사용 가능) — https://www.makehumancommunity.org/content/license_explanation.html
- 옷 색은 골프웨어에 맞게 다시 칠했습니다. MPFB 프로그램 자체(GPL)는 게임에 포함되지 않습니다.

## glTF 불러오기 (three.js GLTFLoader, MIT)
- three.js와 같은 MIT 라이선스, jsDelivr에서 불러옴

## 직접 제작한 요소
선수 동작(스윙), 모자·선바이저·선글라스, 클럽, 코스 배치와 지형, 나무 형태, 바다와 설산 배경, 효과음, 아이콘은 게임 코드 안에서 직접 생성됩니다.

## 실사 나무·덤불 (Poly Haven, CC0 1.0)
- trees_c.webp, trees_n.webp: tree_small_02, island_tree_01, island_tree_02, fir_sapling_medium, searsia_burchellii 모델을 이미지로 구워 만들었습니다 — https://polyhaven.com

## 잔디 질감 (ambientCG, CC0 1.0)
- turf.jpg(Grass005), rough.jpg(Grass004) — https://ambientcg.com
