# DESIGN.md — KMCU Dream 사다리 호주 ETA 안내

기준: VoltAgent/awesome-design-md 의 Notion DESIGN.md (문서·가이드형).
빌려 온 것은 체계(간격 단위, 글자 크기 단계, 색의 역할, 헤어라인 중심 컴포넌트)뿐이다. Notion의 보라색·일러스트·문구는 쓰지 않는다.

## 1. 목적
- 보는 사람: 계명문화대 KMCU Dream 사다리 호주 연수에 가는 학생 (휴대폰으로 봄)
- 할 행동 하나: AustralianETA 앱을 설치해 본인이 직접 ETA를 신청한다
- 실제 자료: 호주 내무부 공식 안내, Google Play 앱 화면, 참고 블로그 절차

## 2. 분위기
대학 국제교류처가 출국 오리엔테이션 때 나눠 주는 인쇄용 안내문. 흰 종이에 검은 글, 빨간 펜으로 표시한 주의 사항 정도의 색.

## 3. 색 (역할별)
| 역할 | 값 | 비고 |
|---|---|---|
| canvas | #ffffff | 본문 배경 |
| surface | #f6f5f4 | 표 머리, 코드형 버튼 이름 |
| hairline | #e5e3df | 구분선, 테두리 |
| ink | #1a1a1a | 제목 |
| charcoal | #37352f | 본문 |
| slate | #5d5b54 | 보조 글 |
| brand | #4e5a62 | KMCU 로고 회색. 헤더 글자, 링크 |
| accent | #d7282f | 계명 엠블럼 빨강. 단계 번호, 주의 표시, CTA. 강조 색은 이것 하나 |

다크 모드: canvas #191919, surface #232323, hairline #2f2f2f, ink #f1f1ef, charcoal #d9d8d5, slate #9b9a97, brand #aeb8bf, accent #ef5a5f.

## 4. 글자
- Pretendard (cdn.jsdelivr), 대체 Malgun Gothic
- 본문 17px / 1.75, `word-break: keep-all`
- h1 40px(모바일 30px) / -0.03em, h2 26px / -0.02em, h3 18px / -0.01em
- 보조 14px, 캡션 13px
- 숫자·금액: `font-variant-numeric: tabular-nums`

## 5. 간격·모서리
- 간격 단위 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64
- 섹션 위아래 48px, 본문 최대 폭 720px, 좌우 여백 20px
- 모서리 반경 6px 하나로 통일. 그림자 없음 (휴대폰 화면 사진만 1px 테두리)

## 6. 컴포넌트
- 단계: 왼쪽 빨간 숫자 + 본문, 데스크톱에서는 오른쪽에 앱 화면 사진(폭 200px)
- 표: 헤어라인 테두리, 머리 행 surface
- 주의: 왼쪽 3px 빨간 선 + 글. 배경색 없음
- CTA: 빨간 바탕 흰 글자 버튼. 앱 설치 한 가지 행동만
- 체크리스트: 기본 체크박스 + 글. accent-color만 지정

## 하지 않을 것
- 그라데이션 배경·글자, 유리 효과, 큰 그림자, 과한 둥근 모서리
- 이모지·반짝이 아이콘
- 아이콘+제목+두 줄 설명 카드 3~4개 나열
- 모든 섹션 가운데 정렬
- '~의 모든 것', '완벽한', '한눈에', '손쉽게', '지금 바로 시작하세요' 같은 문구, 느낌표 남발
- 지어낸 통계·후기·로고
