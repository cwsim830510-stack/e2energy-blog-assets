# 오쏠렌(OSOLEN) 태양광 HTML 페이지

한일솔라텍 공식 분양 브랜드 **오쏠렌**용으로 새로 만든 HTML 2종입니다. 모두 단독으로 열리는 자체 완결형(self-contained) 파일이며, 외부 개인정보나 내부 정보 없이 공개용 사업·마케팅 내용만 담고 있습니다.

## 파일 목록

| 파일 | 제작일 | 크기 | 내용 |
|---|---|---|---|
| `osolen-subblog-draft-20261229.html` | 2026-12-29 (로고 반영·시안 문구 정리 2026-12-31) | 2,783,709 bytes (약 2.78 MB) | 「오쏠렌 태양광 분양·정책 연구소」 네이버 블로그 신규 서브 블로그 개설 시안 (서브 블로그 디자인·구성 시안, Noto Sans KR 폰트·오쏠렌 공식 로고 base64 내장 · 상단 배지·프로필 배지·역할 분리 표 삭제본) |
| `osolen-solar-landing.html` | 2026-12-26 (로고 반영 2026-12-31) | 288,004 bytes (약 288 KB) | 「오쏠렌 태양광 연금 수익계산기 · 무료 상담 신청」 랜딩 페이지 (수익 계산기 + 무료 상담 신청 폼, 스크립트·오쏠렌 공식 로고 base64 내장) |

- 제작·확인 시점: 2026-12-31 17:35 KST 기준 최신본
- SHA-256
  - `osolen-subblog-draft-20261229.html`: `a02bfe829e81efcbe337a448f6180c177bad3fa8943522a522ec266659352e14`
  - `osolen-solar-landing.html`: `e37d93d6e052b508f45239226c69194f2cfeb1b966eca96e863f9058908b6305`

## 업데이트 내역 (2026-12-31)

- **서브 블로그 시안 문구 3종 삭제** (오쏠렌 서브 블로그 시안만 해당, 랜딩 페이지는 변경 없음):
  - 상단 배너 배지 `✦ NEW · 네이버 블로그 신규 서브 블로그 개설 시안` 삭제(배지 CSS·장식 아이콘 포함, 제목 위 여백 정리).
  - 프로필 카드 배지 `신규 서브 블로그 · 개설 준비 중` 삭제(배지 CSS 포함, 아바타-제목 간격 16px로 정리).
  - 본문 `본진 vs 서브 블로그 역할 분리` 비교 표 섹션 삭제(표·안내문·관련 CSS·모바일 규칙 포함). 이제 본문은 최신 글 카드 다음에 바로 푸터로 이어집니다.
- **오쏠렌 공식 로고 반영**: `osolen-official-logo-transparent.png`(971×1000)와 공식 로고의 심볼·워드마크를 가로로 나란히 배치한 `osolen-official-logo-horizontal.png`(1258×408, 색·글자 변형 없음)를 base64 PNG로 내장.
  - 랜딩: 상단 고정 헤더(가로 로고 48px, 모바일 34px) · 히어로 상단 흰색 배지(공식 세로 로고) · 푸터(가로 로고 54px).
  - 서브 블로그 시안: 상단 배너 흰색 카드(공식 세로 로고, 모바일에서는 배너 맨 위) · 프로필 아바타 · 푸터(가로 로고).
  - 어두운 배경에는 항상 흰색 카드/배지를 받쳐 차콜 글자가 묻히지 않게 처리.
- **랜딩 계산기 캡션 삭제**: '계산 조건: 100kW · 자기자본 9,000만 원 · 2027 계약시장(146.9원) → 예상 월 순수익 약 55만 원' 문구와 이를 표시하던 요소·스크립트 한 줄 제거(계산기·차트·상담 폼은 그대로).
- **전력 판매 방식 기본값 변경**: `SMP + REC (약 204원/kWh)`를 왼쪽·기본 선택으로, `2027 계약시장 (146.9원/kWh)`을 오른쪽으로 배치. 페이지 첫 화면 숫자·차트·20년 누적은 SMP+REC 기준으로 계산됩니다.

## 바로 보기 / 읽기 URL

기준 저장소: `cwsim830510-stack/e2energy-blog-assets` (public), 브랜치 `main`, 폴더 `osolen-html/`

### 1) 서브 블로그 시안 (`osolen-subblog-draft-20261229.html`)

- GitHub 페이지: https://github.com/cwsim830510-stack/e2energy-blog-assets/blob/main/osolen-html/osolen-subblog-draft-20261229.html
- Raw (텍스트로 읽기 좋음): https://raw.githubusercontent.com/cwsim830510-stack/e2energy-blog-assets/main/osolen-html/osolen-subblog-draft-20261229.html
- jsDelivr CDN: https://cdn.jsdelivr.net/gh/cwsim830510-stack/e2energy-blog-assets@main/osolen-html/osolen-subblog-draft-20261229.html

### 2) 수익계산기 랜딩 페이지 (`osolen-solar-landing.html`)

- GitHub 페이지: https://github.com/cwsim830510-stack/e2energy-blog-assets/blob/main/osolen-html/osolen-solar-landing.html
- Raw (텍스트로 읽기 좋음): https://raw.githubusercontent.com/cwsim830510-stack/e2energy-blog-assets/main/osolen-html/osolen-solar-landing.html
- jsDelivr CDN: https://cdn.jsdelivr.net/gh/cwsim830510-stack/e2energy-blog-assets@main/osolen-html/osolen-solar-landing.html

### 폴더 전체

- https://github.com/cwsim830510-stack/e2energy-blog-assets/tree/main/osolen-html

## 참고

- 두 파일 모두 브라우저에서 그대로 열면 바로 화면이 보입니다. Raw·jsDelivr 주소는 `text/plain`(UTF-8)으로 내려오므로 코드·텍스트를 읽거나 Claude에게 붙여 주기 좋고, 화면 미리보기는 파일을 내려받아 로컬 브라우저에서 열면 됩니다.
- `osolen-solar-landing.html`의 상담 신청 폼은 실제 저장을 위해 코드 상단의 `SUBMIT_ENDPOINT` 연결이 필요한 시안 상태입니다.
- `osolen-subblog-draft-20261229.html`의 글 수·카테고리·이웃 수 등은 시안 예시값입니다.
- GitHub Pages는 이 저장소에 켜 두지 않았습니다(미설정).
- 로고·기본값 변경 시점의 검수 스크린샷은 작업 폴더 `downloads/osolen-logo-update-preview/`에 있습니다(저장소에는 HTML·README만 포함).
