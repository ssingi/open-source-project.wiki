## 🗂️ Intents 목록 및 설명 : 

본 페이지는 챗봇이 처리할 수 있는 주요 의도(intent)와 그에 따른 응답 또는 액션에 대해 정리한 문서

해당 챗봇은 일본 여행 관련 추천 및 정보 제공 기능을 담당하며 도시에 대한 일정 및 정보는 Gemini fallback을 사용


<details>
<summary> Intents 목록 : </summary>

```python
- rule: 1. 인사 처리
  steps:
    - intent: greet       
    - action: utter_greet
```
```python
- rule: 2. 질문 목록 안내
  steps:
    - intent: recommend_question_list
    - action: utter_recommend_question_list
```
```python
- rule: 3. 여행 준비물 안내
  steps:
    - intent: travel_checklist
    - action: utter_travel_checklist
```
```python
- rule: 4. SIM 카드/포켓 와이파이 안내
  steps:
  - intent: travel_sim_card
  - action: utter_travel_sim_card
```
```python
- rule: 5. 수하물/공항 팁 안내
  steps:
  - intent: travel_luggage_airport
  - action: utter_travel_luggage_airport
```
```python
- rule: 6. 교통 패스 안내
  steps:
  - intent: travel_transportation
  - action: utter_travel_transportation
```
```python
- rule: 7. 환전/결제 안내
  steps:
  - intent: travel_money
  - action: utter_travel_money
```
```python
- rule: 8. 도시 여행 계획 안내
  steps:
    - intent: plan_city
    - slot_was_set:
        - city: filled
    - action: action_recommend_city
```
```python
- rule: 9. Gemini로 Fallback
  steps:
    - intent: fallback
    - action: action_gemini_fallback
```
```python
- rule: 10. 종료 인사
  steps:
    - intent: goodbye
    - action: utter_goodbye    
```
</details>

## 💡 참고 : 

utter_ 로 시작하는 응답은 domain.yml 의 responses 섹션에 정의되어 있고 

action_ 으로 시작하는 항목은 actions.py에서 정의된 커스텀 액션

Gemini fallback은 도쿄·오사카·교토 외 지역에 대해 AI가 유동적으로 응답 처리

## 📌 Intents 분류 기준 : 

일본 여행에 있어서 "가기 전에 알아두면 좋은 정보들"과 같은 내용들은 

Gemini보다 Rasa가 정형적으로 응답이 가능하기도 하고 Rasa가 대답하면 Gemini보다 빨리 대답이 가능해서

일본 도시의 관광지 및 추천 여행지들은 변수가 많아 Gemini가 대답하기에 적합함