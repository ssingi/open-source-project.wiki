4. 개발 정보:
프로젝트 구조:
japan-trip-chatbot/
│
├── actions/               # 사용자 정의 액션 (Gemini 연동 등)
├── data/                  # NLU/스토리 데이터
│   ├── nlu.yml
│   └── stories.yml
├── domain.yml             # 도메인: 인텐트, 슬롯, 템플릿
├── config.yml             # 파이프라인 및 정책 설정
├── credentials.yml        # 외부 서비스 인증 정보
├── endpoints.yml          # 액션 서버, 웹훅 설정
└── kakao_integration/     # 카카오톡 API 연동 모듈

기술 스택:
챗봇 프레임워크: Rasa
LLM: Google Gemini (via API)
프론트엔드/사용자 접점: 카카오톡 챗봇 API
언어: Python
개발 도구: VS Code
개발 로드맵:
V1: 도쿄/오사카/교토 + 기타 지역 기본 여행 계획 기능 완료
V2: 사용자 맞춤형 여행 일정 생성 (선호도 기반)
V3: 숙소/맛집/교통 정보 실시간 추천
V4: 웹 대시보드 연동
주요 개발자:
PM/설계:
백엔드:
LLM 연동:
카카오톡 연동: 
개발 환경 설정:
Python 3.10 이상
Git
VS Code (또는 원하는 IDE)
