# 시그넷웨딩 사이트 (signetwedding.com)

- `index.html` : 고객용 사이트 (소개, 가격, 할인, 예약 신청, My Lounge)
- `ledger.html` : 예식별 축의대 장부 (signetwedding.com/ledger#토큰, 로그인 없이 링크로)
- `admin/index.html` : 관리자 화면 (signetwedding.com/admin, Firebase 이메일 로그인)
- `netlify.toml` : Netlify 배포 설정
- `firestore.rules` : 예약 DB 보안 규칙 (Firebase 콘솔에 적용)

## 수정·배포 방법
1. Claude에게 말로 요청 → Claude가 브랜치에서 고치고 Pull Request를 엽니다.
2. Netlify가 미리보기 주소를 자동으로 만들어 줍니다. 확인 후 "올려줘".
3. main에 합쳐지면 Netlify가 1분 안에 signetwedding.com에 반영합니다.
4. 문제가 생기면 Netlify의 Deploys에서 이전 버전으로 바로 되돌릴 수 있습니다.

## 데이터 구조 (Firestore, 프로젝트 ggotgilmosim)
`artifacts/kkotgilmosim-v11/public/data/`
- `reservations/{예약번호}` : 예약. 새 예약은 10자리 예약번호가 문서 ID. 사이트에서 만들기만 하고, 읽기는 관리자·운영 스크립트만. 고객 확인·수정은 운영 시스템의 "내 예약" 링크.
- `bookedDates/{YYYY-MM-DD}` : 마감 날짜. 사이트 예약은 `{createdAt}`, 운영 스크립트(DM·전화 가예약)는 `{source: "ops"}`. 가예약 만료·취소 때 운영 스크립트가 삭제.
- `referralCodes/{짝꿍코드}` : `{ maskedName, count }` 짝꿍 코드 확인과 추천 횟수
- `managers/{id}` : 스태프
- `admins/{uid}` : 관리자 계정 목록 (콘솔에서만 추가)
- `syncReaders/{uid}` : 시트 동기화 계정 (읽기 전용)

## 할인 정책 (2026-12-06 확정)
20% 이벤트 2개(2027 하반기 7~12월 예식 / 2027-03-30까지 계약하고 3개월 안 예식, 다른 할인과 중복, 상한 없음) · 얼리버드 2만 · 날짜 확정(72시간 가예약 안 계약) 2만 · 비수기/평일 3만 · 짝꿍 추천 3만/회 누적 · 추천받은 분 1만 · 계약 인증 1만 · 후기 최대 2만, 중복 적용, 한 계약 최대 10만원.

## 운영 기준 (사이트 표기)
하루 한 팀 · 72시간 무료 가예약 · 예식 80분 전 도착 · 대표 부부 포함 매니저 1팀 운영 · 예식 30일 전 담당 매니저 인사 · 예식일 1회 무료 변경(30일 전까지) · 봉투/펜/식권함/이름표 시그넷 제공 · 차액 배상(시그넷 과실, 인계 확인서 서명 전까지)
