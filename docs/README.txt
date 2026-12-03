# PRJ-0055 해외 구매대행 자동화 스토어 — 모바일 산출물

## 구성
- `PRJ-0055_UI-설계서_v1.0.docx`
- `PRJ-0055_기능정의서_v1.0.docx`
- `PRJ-0055_API-설계서_v1.0.docx`
- `PRJ-0055_디자인-시스템_v1.0.docx`
- `모바일 인터랙티브 프로토타입 디자인 시안용.html`
- `mobile-preview.png`

## 실행
HTML 파일을 브라우저에서 열면 별도 패키지 설치 없이 화면 이동과 폼을 확인할 수 있습니다. 주문/규칙 데모 데이터는 브라우저 localStorage에 저장됩니다.

## 저장소 기준
https://github.com/jeong-jihyun/overseas-purchase-agency-automation

기존 Python 구현의 가격 계산, 확인 필요 품목 탐지, 주문 상태/지연 관리를 화면 구조에 반영했습니다. 본 HTML은 독립형 프런트엔드 시안이며 Python 모듈이나 REST API와 실제 연결되어 있지 않습니다.

## 중요한 제한
- 상품 수집, 마켓 자동 등록, 해외 자동 발주 기능은 기존 저장소에 없습니다.
- 세율, 면세기준, 환율, 수수료는 sample/rules.json의 예시 입력값입니다.
- 품목 탐지는 확인 필요 안내이며 금지/허용 판정이 아닙니다.
- API 설계서는 향후 서버 구현을 위한 제안 계약이며 현재 운영 API가 아닙니다.
