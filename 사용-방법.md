3. 사용 방법:
    * 기본 사용법법:
      * 카카오톡에서 챗봇을 추가하고 대화 시작
      * "도쿄 여행 계획 알려줘" 또는 "나가노 여행 일정 추천해줘" 등 자연어로 질문
      * 도쿄/오사카/교토 → Rasa 템플릿 응답
      * 나머지 도시 → Gemini API로 실시간 여행 계획 생성

    * 고급기능:
      * 사용자의 여행 기간, 인원수, 선호 장소 등을 추가 분석하여 맞춤형 일정 제공 (슬롯 기반)
      * 사용자가 이전에 입력한 정보를 저장하여 대화 맥락 유지

    * API 사용법:
      * Gemini API 호출: gemini_url = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key={gemini_api_key}"
      * 파라미터: 사용자 입력, 도시 이름
      * 응답 형식: JSON 내 여행 계획 텍스트

    * 예제 코드:
