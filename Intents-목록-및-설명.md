🗂️ Intents Overview

본 페이지는 챗봇이 처리할 수 있는 주요 의도(intent)와 그에 따른 응답 또는 액션에 대해 정리한 문서입니다. 해당 챗봇은 일본 여행 관련 추천 및 정보 제공 기능을 담당하며, 도쿄·오사카·교토에 대해서는 Rasa 기반 응답, 기타 지역은 Gemini fallback을 사용합니다.

🎯 Intent 목록 : 

greet

설명: 사용자의 인사 표현 처리

예시: "안녕", "하이", "안녕하세요"

응답: utter_greet

recommend_question_list

설명: 사용자가 어떤 질문을 하면 좋을지 추천 목록을 요청

예시: "무슨 걸 물어볼 수 있어?", "추천 질문 알려줘"

응답: utter_recommend_question_list

travel_checklist

설명: 일본 여행 전 준비물이나 짐 리스트 요청

예시: "일본 여행 준비물 뭐 챙겨야 해?", "여행 짐 리스트 알려줘"

응답: utter_travel_checklist

travel_sim_card

설명: 일본에서 사용할 유심/이심/포켓 와이파이 관련 질문

예시: "일본 유심 추천해줘", "eSIM이 좋아?"

응답: utter_travel_sim_card

travel_luggage_airport

설명: 수하물 무게 제한, 공항에서 시내 이동 방법 등 공항 관련 팁

예시: "기내 수하물 몇 kg까지 돼?", "간사이 공항에서 오사카는 어떻게 가?"

응답: utter_travel_luggage_airport

travel_transportation

설명: JR패스, 교통카드(Suica, ICOCA), 지하철 이용 방법 등 교통 관련 질문

예시: "JR패스 어디서 사?", "스이카랑 이코카 차이가 뭐야?"

응답: utter_travel_transportation

travel_money

설명: 일본 내 결제 수단, 환전 방법, 현금 사용 비율 등 화폐 관련 질문

예시: "일본은 현금 많이 써?", "카드 결제 돼?"

응답: utter_travel_money

plan_city

설명: 도쿄/오사카/교토 중 한 도시의 여행 계획 요청

예시: "도쿄 3박 4일 일정 추천해줘", "오사카 당일치기 코스 알려줘"

슬롯: city (예: 도쿄, 오사카, 교토)

응답: action_recommend_city

fallback

설명: Rasa가 처리하지 못하는 질문 처리 (도쿄·오사카·교토 외 지역 등)

동작: Gemini API로 fallback 처리

예시: "후쿠오카 2박 3일 일정 알려줘"

응답: action_gemini_fallback

goodbye

설명: 사용자의 종료 인사 처리

예시: "그럼 이만", "잘 가", "고마워"

응답: utter_goodbye

💡 참고

utter_ 로 시작하는 응답은 domain.yml > responses 섹션에 정의되어 있음

action_ 으로 시작하는 항목은 actions.py에서 정의된 커스텀 액션임

Gemini fallback은 도쿄·오사카·교토 외 지역에 대해 AI가 유동적으로 응답 처리

📌 의도 분류 기준

질문 성격이 명확하고 자주 반복될 경우 intent로 분리

예외성, 복잡한 대화 흐름은 Gemini로 위임 (fallback)

🧩 확장 가능 항목 (예정 혹은 고려 대상)

travel_entry: 입국 관련 서류, 무비자, 입국 심사 등

travel_weather_route: 비 올 때 대체 일정 추천

travel_customs: 일본 문화, 예절, 온천 이용 규칙 등

travel_time_based_plan: 시간 기반 일정 추천