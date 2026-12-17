# 조명래 · Jo Myoung Lae

**Backend · LLM Engineer** · 생성형 AI 서비스를 설계부터 운영 이관까지

교통·건축·뷰티 현장에서 반복 업무와 비효율을 직접 겪고 AI 분야로 전환했습니다.  
지금은 금융권 망분리 환경에서 LLM 서비스를 만들고, 운영팀이 개발자 없이 쓸 수 있게 넘기는 일을 합니다.

---

## Experience

### 인포유(IN4U) · 백엔드 LLM 엔지니어 `2026.05 ~`

**금융권 생성형 AI 운영 플랫폼 구축**  
인터넷이 분리된 내부망 + AWS + Amazon Bedrock 위에 서비스 2종을 구축하고 운영팀에 이관

**광고문자 식별 AI**: 직원이 보낼 문자의 광고 여부 판별, 법령에 맞는 수정 문구 제안
- 판별 서비스, 관리자 화면, 배포·운영 담당
- 프롬프트 캐시와 법령 요약으로 건당 판별 비용 약 1/30
- 정규식 + NER + 망 안 LLM 3단 개인정보 가림. 외부 LLM에는 가린 값만 전달
- 프롬프트·모델 변경을 화면에서 하고, 일괄 테스트로 품질 기준을 확인한 뒤 적용하는 LLMOps 화면

**업무지식 RAG 챗봇 데이터 파이프라인**
- 관리자가 청크를 확인하고 승인해야 검색에 반영되는 수기 적재 파이프라인 (Step Functions + Glue)
- 새 문서의 검색 인덱스를 LLM이 고르는 자동 분류. 프롬프트 개선으로 정확도 78% → 90.5%
- 규정 문서 대량 초기 적재 (Bedrock 배치 추론, 청크 해시 대조)

**공통 기반**
- Java 전용 사내 SSO와 Python 앱을 잇는 Spring Boot 게이트웨이
- DRM 복호화·문서 변환 API, 망 안 GPU 서버(vLLM) 구성

`Python` `FastAPI` `Amazon Bedrock` `OpenSearch` `AWS Glue` `Step Functions` `Aurora PostgreSQL` `vLLM` `Spring Boot`

---

## Skills

**AI / LLM**  
`Amazon Bedrock` `RAG` `OpenSearch` `vLLM` `LangGraph` `LangChain` `PyTorch` `Transformers` `HuggingFace`

**Data / Backend**  
`Python` `FastAPI` `Jinja` `AWS Glue` `Step Functions` `Spark` `Kafka` `Spring Boot`

**Infra / DB**  
`AWS EC2` `Aurora PostgreSQL` `pgvector` `Docker` `Redis` `ChromaDB`

---

## Projects (교육 과정)

### AURA — 잡지 자동화 AI 서비스
> LangGraph + Gemini Vision AI + RAG 기반 매거진 레이아웃 자동 생성

- LangGraph 멀티에이전트 파이프라인 설계 (팀장, 4인)
- Voyage AI 임베딩 + ChromaDB RAG로 레이아웃 검색 정확도 **85%+**
- Base64 → Placeholder 치환으로 처리 시간 **10분 → 3분 (70% 단축)**
- Self-Correction 에이전트 + FastAPI + AWS EC2 + CI/CD 자동 배포

`LangGraph` `Gemini Vision AI` `RAG` `ChromaDB` `FastAPI` `AWS` `Docker`

### SANAE — 기업 이메일 처리 자동화 플랫폼
> RoBERTa 기반 이메일 분류·요약·답장 초안 생성 시스템

- 12,201건 도메인 데이터 직접 설계·구축 (팀장, 4인)
- 부서 → 긴급도 → 담당자 Stage 구조 연쇄 예측, 평균 **F1 0.81**
- Kafka + Spark 실시간 스트리밍, Redis + PostgreSQL 이원화

`PyTorch` `RoBERTa` `HuggingFace` `Kafka` `Spark` `Redis` `PostgreSQL` `Docker`

### SANAI — 고객 이탈 분석 마케팅 인사이트
> RFM 세그먼트 기반 이탈 예측 모델 + 실시간 마케팅 대시보드

- 106만 건 이커머스 데이터, 세그먼트별 구매 주기 정규화 피처 설계 (팀장, 3인)
- 임계값 최적화(0.5 → 0.36)로 **F1 0.884 · Recall 0.878** 달성
- 위험 고객 TOP30 실시간 연동, 5D 분석 대시보드 구현

`Python` `Scikit-learn` `RandomForest` `Flask` `Plotly` `Oracle`

---

## Contact

📧 myoungrel@gmail.com  
📋 [Notion Portfolio](https://myounglae.notion.site/560174ee77668211bc5801a897d48260 "포트폴리오 보기")

---

🏆 삼성AXI 프로젝트 최우수상 (2026.02) · SQL 개발자 자격증 (2025.12)
