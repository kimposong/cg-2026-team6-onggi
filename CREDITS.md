# CREDITS — 자료 출처와 라이선스

이 콘텐츠에 쓴 모든 외부 자료와 팀 제작 자료의 출처와 라이선스입니다.

---

## 1. 라이브러리와 글꼴

| 자료 | 출처 | 라이선스 | 사용 위치 |
|---|---|---|---|
| gl-matrix 3.4.3 | https://glmatrix.net/ · CDN `cdn.jsdelivr.net/npm/gl-matrix@3.4.3` | MIT License | `index.html` (벡터·행렬 계산 전체) |
| 배달의민족 주아체 (`assets/fonts/bmjua.ttf`) | ㈜우아한형제들 — 공식 배포 https://www.woowahan.com/fonts · 무료 폰트 배포처 https://www.sandollcloud.com/free-font/210/BM-JUA | 배달의민족 글꼴 라이선스 — 상업적·비상업적 제작물(웹페이지, 앱 UI, 임베딩 포함)에 사용 가능, 글꼴 파일(otf/ttf) 자체의 유료 판매 금지, 출처 표기 권장. 지식재산권은 ㈜우아한형제들 | 모든 캔버스 글자 기본 글꼴 (`src/main.js` → `ui.setFont`, `src/scenes/start.js`, 7단계 카드) |
| 기기 기본 글꼴 (Noto Sans KR / Apple SD Gothic Neo / 맑은 고딕) | 관람객 기기에 설치된 글꼴을 이름으로만 부름 (파일 포함 안 함) | 해당 없음 | 주아체를 받기 전, 주아체에 없는 글자(이모지 등) |

---

## 2. 그림 (`assets/`)

| 자료 | 출처 | 라이선스 | 사용 위치 |
|---|---|---|---|
| **화면 그림 전체** — 배경 `backgrounds/`, 배너·버튼·팝업·재료 칸 `ui/`, 재료 `items/`, 단계별 그림 `stages/`(게이지, 슬라이더·대나무 도구 커서, 잿물 색 원, 가마·불·온도계, 「나만의 옹기카드」 틀), 시작·설명·로딩·마무리 화면 `screens/`, 박물관 옹기 카드의 디자인(틀·글자) `cards/` | 팀 제작 (김서연) — 생성형 AI **ChatGPT(OpenAI GPT)·Claude(Anthropic)** 로 제작 | 팀 소유 — OpenAI·Anthropic 이용 약관에 따라 생성물을 사용 | 모든 화면 (`src/main.js`, `src/shared/workbench.js`, `src/shared/overlay.js`, `src/scenes/*`) |
| **박물관 옹기 카드 속 유물 사진** `cards/card-museum-*.png` (소래기·시루·굼탱이·겹단지·죽절단지) | 부천시립박물관 소장품, 연계 기관 제공 (부천문화재단 「박물관 PBL」) | 연계 기관 제공 자료 — 이 프로젝트 안에서만 사용, 다른 용도로 쓸 때는 기관과 별도 협의 | 시작 화면 카드 넘기기 (`src/scenes/start.js` `CARDS`) |

---

## 3. 소리

| 자료 | 출처 | 라이선스 | 사용 위치 |
|---|---|---|---|
| 배경음 `sounds/bgm-main.mp3` | Pixabay https://pixabay.com | Pixabay Content License (https://pixabay.com/service/license-summary/) — 상업적·비상업적 사용, 수정 가능, 출처 표기 의무 없음, 원본 그대로 단독 판매·배포 금지 | 전체 배경음 |
| 효과음 `sounds/ui-button-click.mp3`, `start-card-swipe.mp3`, `stage1-pour-water.mp3`, `stage2-clay-tap.mp3`, `stage6-add-firewood.mp3`, `stage6-fire-loop.mp3`, `stage6-result-good.mp3`, `stage6-result-fail.mp3`, `stage7-camera-shutter.mp3` | Pixabay https://pixabay.com | Pixabay Content License (위와 같음). `stage6-fire-loop.mp3` 는 반복 재생용으로 잘라 씀 | 버튼, 시작 화면 카드 넘기기, 1·2·6·7단계 |

---

## 4. 고증·설명 내용의 참고 자료

화면의 설명 문구(완료 팝업의 「옹기장이 한마디」, 로딩 화면 「알고 있나요?」, 박물관 카드 설명)와 표현 방식(잿물 위 손그림, 벽 두께 등)을 정할 때 참고한 자료입니다. 문장을 그대로 옮기지 않고 교육용으로 다시 썼습니다. 기관의 공식 검토는 받지 않았습니다.

| 자료 | 출처 | 참고한 내용 | 반영 위치 |
|---|---|---|---|
| 부천시립박물관 상설전시 안내 | https://www.bcmuseum.or.kr/ko/pages/exhi_permanent | 옹기전시실 구성, 점말 옹기 마을 | 기획, 시작 화면, 마무리 안내 |
| 국가유산청 「흙을 다루는 솜씨, 옹기장」 | 국가유산청 | 타림질로 벽을 세우고 도개·수레로 두드려 두께를 다듬음 | 3단계 쌓기, 벽 두께(`Pot.WALL_T`) |
| 국가유산청 「진흙과 잿물로 그릇을 빚는 장인, 옹기장」 · 국가유산진흥원 국가유산이야기 | 국가유산청, 국가유산진흥원 | 잿물을 바른 뒤 손가락으로 무늬를 그림("환을 친다"), 그린 자리에는 유약이 묻지 않음 | 4·5단계 문양과 잿물 표현 (`potShader.js`) |
| 《옹기》 | 국립민속박물관 | 파상문을 도구로 찍는 방식과 손가락으로 그리는 방식 | 4단계 |
| 배보늬, 조선시대 영남지방 옹기 연구 | 학위논문 | 조선 전기 옹기는 기벽이 얇고 후기로 갈수록 두꺼워짐 | 벽 두께 참고 |
| Onggi through the ages | Ceramics Monthly | 큰 항아리의 마지막 가래는 전을 접어 세우려고 더 두껍게 만듦 | 벽 두께 참고 |

---

## 5. 코드

| 자료 | 출처 | 라이선스 | 사용 위치 |
|---|---|---|---|
| 전체 소스 코드 (`src/`, `index.html`) | 팀 직접 작성 | 팀 소유 | 전체 |
| 글자 → 텍스처 방식 (`src/core/text.js`) | 컴퓨터그래픽스 수업 11주차 강의 코드 기반 | 수업 자료 | 캔버스 글자 |
| 회전체·카메라·Phong 셰이더 구조 | 컴퓨터그래픽스 수업 실습·개인 과제 코드 기반 | 수업 자료 | `src/core/mesh.js`, `src/core/camera.js`, `src/shared/potShader.js` |

AI 도구(Claude 등)로 작성을 도운 코드가 있으며, 팀이 검토하고 설명할 수 있는 범위에서만 사용했습니다.

