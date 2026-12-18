# BioCredit Agent

코스닥 바이오·제약 기업의 여신 심사를 돕는 **Agentic AI**: 재무·뉴스·임상/특허·공시를 9개 Agent가 나눠 분석하고 A~E 등급과 **승인 / 전문가 검토 / 부결** 판단, 심사 보고서를 만듭니다.

## 핵심 기능

- **바이오 특화 점수화**: 재무(40%) · 뉴스(25%) · 임상·특허(25%) · 공시(10%)를 DART, 네이버 뉴스, ClinicalTrials.gov, KIPRIS 실데이터로 점수화
- **감독 Agent의 이중 검증**: 점수 모순은 LLM이 재검토하고, 공시 HIGH·Cash Runway 6개월 미만 같은 중대 리스크는 LLM 없이 규칙으로 전문가 검토에 넘김
- **근거가 남는 보고서**: 기업별 판단 근거와 원자료를 담은 보고서를 대시보드(FastAPI)에서 확인, 결과는 실행 일시와 함께 저장

## 실행 결과 (2026.12.13, 코스닥 바이오·제약 시가총액 상위 6개사)

| 기업 | 등급 | 최종 | 재무 / 뉴스 / 바이오 | 공시 | 특이사항 | 판단 |
|---|---|---|---|---|---|---|
| 알테오젠 | A | 88.53 | 91.0 / 89.5 / 79.0 | LOW | 없음 | 승인 |
| 파마리서치 | A | 88.27 | 89.0 / 85.66 / 85.0 | LOW | 없음 | 승인 |
| 휴젤 | B | 76.19 | 91.0 / 65.14 / 70.0 | MEDIUM (최대주주 변경) | 없음 | 승인 |
| 보로노이 | B | 70.75 | 55.0 / 82.0 / 73.0 | LOW | Cash Runway 5.9개월 | 전문가 검토 |
| 삼천당제약 | C | 62.03 | 71.0 / 56.5 / 70.0 | HIGH (불성실공시법인 지정) | 공시 HIGH | 전문가 검토 |
| HLB | C | 57.70 | 31.0 / 71.2 / 70.0 | LOW | Cash Runway 5.3개월 | 전문가 검토 |

뉴스 점수는 실행 시점의 기사에 따라 달라집니다. 12/14 Cash Runway 규칙 추가 후 보로노이·HLB의 판단을 다시 처리한 결과입니다.

## 기술 스택

- Python · LangGraph · FastAPI · Pydantic
- LLM: Google Gemini (`gemini-2.5-flash-lite`, langchain-google-genai)
- 데이터: Open DART · 네이버 뉴스 API · ClinicalTrials.gov · KIPRIS Plus · FinanceDataReader / pykrx

## 자세한 설명

Agent별 점수 기준, 실행 방법, 환경변수, 한계는 **[Main/README.md](Main/README.md)** 를 참고하세요.

## 팀 구성

APPS(Agentic AI 학회) 2팀 · 3인 (조은서, 장현준, 박종빈) · 2026.05 ~ 2026.06, 2026.11 ~ 12 실행 환경 개선

- **조은서 (본인)**: Planner · Financial · Bio Domain Agent, Open DART 연동, 2026.11~12 실행 환경 개선(Gemini 전환)과 로직 수정
