# 2027 정밀 MBTI (5축 32유형 · 60문항)

16유형에 다섯 번째 축(안정 A / 민감 T)을 더한 32유형 검사와 2인 궁합, 유료 심층 리포트를 한 파일로 담은 정적 웹앱입니다. 서버와 빌드 도구가 필요 없고, 검사·결과 계산은 전부 브라우저 안에서 끝납니다. 방문 수만 비공개 GoatCounter로 익명 집계합니다(아래 참고).

- 디자인: **다크 네온 로스트** (`designs/design-1-dark-neon.html`) — 딥블랙 `#0B0B12`, 일렉트릭 퍼플 `#8B5CF6`, 네온 라임 `#C8FF00`
- 기본 언어: **English**. 상단 버튼 또는 `?lang=ko` / `?lang=en` 으로 전환.
- 라이브: https://0227kkot-dev.github.io/mbti-2027/ (저장소 `0227kkot-dev/mbti-2027`, GitHub Pages `main` / root)
- 판매: 검로드 `$7` https://kkotthreads.gumroad.com/l/mbti-2027 · `$9` https://kkotthreads.gumroad.com/l/mbti-2027-pair (구매 영수증에 해제 코드 `MBTI-2027-PRO`)

## 파일

```
index.html          배포용 단일 파일 (폰트 base64 포함, 약 343KB)
build.py            src/* 를 index.html 로 합치는 스크립트
src/
  track.js          비공개 GoatCounter 추적 (페이지 /mbti-2027, 고정 이벤트 6종)
  fonts.css         Archivo Black / Inter / Space Grotesk subset woff2 base64 (embed_fonts.py 생성)
  styles.css        다크 네온 디자인 시스템 + 반응형 + 인쇄
  data-questions.js 60문항 (축마다 12문항, 양쪽 균형 6:6) + 5축 정의 + 리커트 라벨
  data-types.js     16개 기본 성향 + A/T 변형 32유형 (별칭, 팩폭, 강점, 주의점, 섹션 훅)
  data-report.js    유료 리포트 3개 섹션 (연애/돈/일) 블록별 축 문단 + 팁
  data-compat.js    궁합 등급, 축별 해석, 금지어, 팁, 공통 글자 문장
  i18n.js           화면 문구 (EN/KO)
  engine.js         점수 계산, 유형 코드 인코딩/디코딩, 궁합 점수, 상위 궁합 유형
  app.js            화면 조립, 퀴즈 흐름, 차트, 잠금/해제, 카드 PNG, 인쇄
  index.template.html
promo/              검로드 표지·썸네일·핀터레스트·X 이미지 원본 HTML (Playwright로 PNG 내보냄)
test/               Playwright 검증 스크립트
shots/              검토용 스크린샷, 인쇄 샘플 PDF
```

## GoatCounter (비공개 방문·행동 집계)

- 엔드포인트: `https://craftshelf.goatcounter.com/count` (사이트 코드 `craftshelf`, 열람 `Only logged in users`).
  MBTI 방문은 같은 대시보드에 경로 **`/mbti-2027`** 로 쌓입니다.
- 페이지 조회는 경로를 `/mbti-2027` 로 정규화하고, 버튼 행동만 `event/mbti-start`, `event/mbti-complete`,
  `event/mbti-pair`, `event/mbti-buy-solo`(=`$7`), `event/mbti-buy-pair`(=`$9`), `event/mbti-unlock` 으로 보냅니다.
- 쿠키·세션·IP 저장 없음. **유형 코드·답변·`#r=...` 공유 해시는 전송하지 않습니다.** 데모용 `?type=` 값은 주소창에서 즉시 지웁니다.
- `count.js` 는 공개 사이트(https, localhost 아님)에서만 붙습니다. `file://` 와 로컬 서버에서는 외부 요청이 0 입니다.

## 빌드

```bash
python3 src/embed_fonts.py   # 디자인 폰트를 subset 해서 src/fonts.css 생성 (폰트 바꿀 때만)
python3 build.py             # -> index.html
```

## 테스트

로컬 서버를 띄운 뒤 Playwright로 검증합니다.

```bash
python3 -m http.server 8781 &
python3 test/test_app.py http://127.0.0.1:8781/index.html   # 전체 기능 (기본 언어 en, ?lang=ko 포함)
python3 test/test_types.py                                   # 32유형 렌더링/문구 누락 검사
python3 test/test_tracking.py                                # GoatCounter 이벤트·프라이버시 검사
python3 test/test_offline.py                                 # 로컬·file:// 외부 요청 0, 동작
python3 test/shot_neon.py                                    # 검토용 스크린샷
```

이 작업 환경의 Chromium은 `LD_LIBRARY_PATH=/workspace/.cache/chrome/sysroot/usr/lib/x86_64-linux-gnu` 가 필요합니다.

## 검증한 것

- 60문항 클릭 진행, 진행률, 15문항 단위 피드백, 뒤로가기 및 답변 유지, 계산 정확도
- 32유형 코드 왕복 인코딩/디코딩, 6자리 짧은 코드 호환
- 2인 궁합: 점수, 등급, 한 줄 케미, 축별 차이, 금지어, 팁 / 잘못된 코드·내 코드 거부
- 유료 해제(`MBTI-2027-PRO`) 후 4개 섹션 전체, 2인 정밀 궁합, 인쇄/PDF (라이브에서도 해제 확인)
- 기본 언어 English, `?lang=ko` / `?lang=en`, 한국어/영어 전환, 390×844에서 가로 넘침 0 (KO/EN)
- 공유 링크(`#r=코드`)로 들어온 사람의 결과 보기와 궁합
- 카드 PNG 1080×1920 저장 (다크 네온 버전)
- 외부 요청 0(로컬·`file://`), 라이브에서는 GoatCounter 스크립트·비콘만
- GoatCounter 이벤트 6종이 정확히 한 번씩 나가고, payload 에 유형 코드·답변·해시가 없는지
- 검로드 구매 버튼이 실제 상품 URL로 연결, 라이브 URL HTTP 200

## 바꾸는 곳

| 항목 | 위치 |
|---|---|
| 문항 | `src/data-questions.js` |
| 유형 별칭·팩폭·강점 | `src/data-types.js` |
| 유료 리포트 본문 | `src/data-report.js` |
| 궁합 해석/금지어/팁 | `src/data-compat.js` |
| 가격 표시 | `src/i18n.js` `paid.priceSolo/priceDuo` |
| 구매 링크 | `src/app.js` `BUY` |
| 해제 코드 | `src/app.js` `PRO_CODES` |
| 저장 키 | `src/app.js` `LS` |

## 배포

`python3 build.py` 후 저장소 루트의 `index.html` 을 교체하면 GitHub Pages가 다시 빌드합니다(Cron 대신 push 후 1~3분). 2026-12-04 배포 때는 GitHub 연결 토큰이 만료되어 임시 classic PAT로 Contents API를 썼고, 작업 직후 토큰을 삭제하고 401을 확인했습니다.

## 알아둘 점

- 해제 코드는 하나(`MBTI-2027-PRO`)를 공유합니다. 실제 판매에서는 구매별 코드 발급이나 서버 검증이 필요합니다.
- 잠금 화면의 흐림은 CSS라서 개발자 도구로 우회할 수 있습니다. 유료 본문을 실제로 보호하려면 본문을 서버에서 내려주는 구조로 바꿔야 합니다.
- 재미와 참고를 위한 검사이며 의학적 진단이 아닙니다.
