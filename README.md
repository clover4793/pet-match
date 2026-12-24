# 반려동물 · 집사 궁합 (pet-match)

**clover lab 2호** — 사진 두 장으로 보는 반려동물 × 집사 전생 궁합 리포트.
라이브: https://clover4793.github.io/pet-match/

## 무엇인가

단일 HTML 파일(`index.html`) 하나로 동작하는 무료 웹앱입니다. 외부 API·백엔드·결제 없이 브라우저 안에서만 실행돼요 (방문·클릭 집계용 GoatCounter 스크립트만 외부).

- **사진 2장 로컬 분석**: 업로드한 사진을 64×64로 줄여 평균 밝기, 색온도(R-B), 채도, 명암 대비, 대표 컬러 3색을 기기 안에서 뽑습니다. 사진은 어디에도 전송·저장되지 않아요.
- **분위기 텔레파시 점수**: 두 사진의 색온도 유사도 + 밝기 조화 + 채도 균형으로 계산합니다. 사진이 없어도 입력 정보로 결정론적 점수가 나와요.
- **3축 궁합**: ① 비주얼·분위기 케미 ② 성격·생활 리듬 ③ 간식·산책 주도권.
- **우리 집 실제 서열**: 아이 : 집사 비율 게이지.
- **전생 관계 타이틀**: 강아지 16종 · 고양이 16종.
- **팩폭 3줄 ↔ 순한맛 3줄** 말투 전환.
- **처방 & 오늘의 미션**, **1080×1350 PNG 결과 카드 저장**, **공유하기**(공유 문구에 `우리 아이 전생 궁합, 나도 해보기 👉 https://clover4793.github.io/pet-match/` 포함).
- **이번 주 우리 아이 미션** (재방문 루프): ISO 주차 + 강아지/고양이 종류 + 이름 해시로 매주 바뀌는 집사 미션 1개 + 보상 한 줄(강아지 18종 · 고양이 18종). `미션 완료 체크` 버튼은 `localStorage`(`petmatch_weekly_mission_v1_YYYY-Www`)에 주차별 저장.
- **수익화 수요 테스트 카드 2종** (`localStorage` 알림 찜, 실제 결제 없음 · 실제 결제 창 아님 안내):
  - ② 심화 리포트 · 폰 배경화면 세트 990원 — 오픈 알림 찜하기
  - ③ 우리 아이 커스텀 굿즈(키링 · 부적 키링 · 폰케이스 · 머그컵) — 출시 알림 받기 + 관심 굿즈 1탭 체크(키링/폰케이스/머그컵/부적 키링, 모바일 2×2 배열)
- **방문·클릭 집계**: GoatCounter(`saju2027.goatcounter.com` 재사용). 페이지뷰 경로 `/pet-match/`, 클릭 이벤트는 모두 `click/pet-*` 접두사 (`click/pet-match-view`, `click/pet-save-card`, `click/pet-share-card`, `click/pet-mission`, `click/pet-pay-990-report`, `click/pet-goods-interest`, `click/pet-goods-keyring`, `click/pet-goods-case`, `click/pet-goods-mug`, `click/pet-goods-talisman`, `click/pet-goods-interest-{keyring,case,mug,talisman}`). `window.goatcounter.count` 가드 적용.

## 배포

`main`과 `gh-pages` 브랜치에 같은 `index.html`이 올라가 있으며, GitHub Pages가 `gh-pages`에서 서빙합니다.
`og.png`는 소셜 미리보기 이미지(1200×630)입니다.

재미와 참고용으로만 즐겨주세요 🐾
