2. 설치 및 설정 방법:
필수 조건:
Python 3.10 이상
VS Code 설치
Google Cloud Platform 1. 프로젝트 개요 및 소개:
프로젝트 목표 및 목적:
최근 한국인들의 일본 여행 수요가 급증함에 따라, 사용자가 일본 여행지를 쉽게 추천받고 여행 계획을 세울 수 있는 AI 기반 챗봇을 개발합니다.
이 챗봇은 카카오톡을 통해 누구나 손쉽게 접근할 수 있으며, 도쿄/오사카/교토는 정형화된 계획을 제공하고, 그 외 지역은 Google Gemini를 활용하여 자동 생성된 여행 계획을 추천합니다.
일본 여행 계획을 세울 때에도 AI를 사용하면 어떨까해서 + 또한 웹에 들어가서 물어보는 것 보다 카카오톡으로 바로바로 응답시 편리해서
주요 기능:
일본 내 원하는 도시 여행 계획 추천하는 AI챗봇
도쿄, 오사카, 교토에 대한 정형화된 여행 루트 제공 (Rasa 기반)
나머지 일본 도시에는 Gemini를 통한 자동 여행 계획 생성
카카오톡과 연동된 실시간 챗봇 서비스
데모 또는 스크린샷: 


대상 사용자:
일본 여행을 계획 중이거나 어디로갈지 정하지못한 사람들 
빠르고 간편하게 여행 일정을 받고 싶은 사람들
라이선스 정보:
Apache License 2.0
계정 (Gemini API 키 필요)
Kakao Developers 계정 및 챗봇 생성
설치 단계:
# 프로젝트 클론
git clone https://github.com/ssingi/open-source-project.git


# 가상환경 설정
python -m venv venv
source venv/bin/activate  # Windows는 venv\Scripts\activate


# 필요한 패키지 설치
pip install -r requirements.txt
환경 설정 :
# .env 파일 예시
GEMINI_API_KEY=your_google_api_key
KAKAO_REST_API_KEY=your_kakao_key
KAKAO_REDIRECT_URI=https://your-bot-url/callback
