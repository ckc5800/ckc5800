### 이윤선 | AI Inference / Serving Engineer

음성 AI(TTS, STT) 모델을 운영 서비스로 올리고 지연, 처리량, 안정성을 실측으로 개선하는 일을 함.
개인 프로젝트도 같은 방식으로 진행함. 측정 기준을 먼저 정하고, 채택하지 않은 방법도 기록함.

포트폴리오: https://ckc5800.github.io

**회사 업무 (Qwen3-TTS 플랫폼, 저장소 비공개)**
- 첫 음성 응답 지연 426 → 114ms, 엔진 처리량 0.73 → 3.09 rps (단일 L40S)
- vLLM-Omni 엔진의 호스트 메모리 누수를 추적해 이슈 [#6352](https://github.com/vllm-project/vllm-omni/issues/6352)로 리포트, 상류 수정 PR #8082 머지로 해결

**개인 프로젝트**

| 저장소 | 내용 | 주요 결과 |
|---|---|---|
| [llm-release-gate](https://github.com/ckc5800/llm-release-gate) | 공개된 LLM 배포 사고를 재현해 모델과 서빙 설정 교체를 막는 게이트 | 막아야 할 변경 10/10 차단, 무해한 변경 오차단 1/21 |
| [leak-gate](https://github.com/ckc5800/leak-gate) | 실제 유출 사고 5건을 재현 케이스로 고정해 커밋 단계에서 막는 게이트 | 사전 등록 홀드아웃 5 → 24/37, 커밋 720개 재생에서 과거 유출 277개 발견 |
| [rag-preprocess-bench](https://github.com/ckc5800/rag-preprocess-bench) | 한국어 PDF 전처리가 RAG 검색 품질에 주는 영향 벤치마크 | page-level hit@10 73.0 → 85.3%, 채택 4건, 기각 10건 |
| [rag-agent](https://github.com/ckc5800/rag-agent) | LangGraph 기반 Corrective-RAG 에이전트 | 140문항 정답률 89.3% (2회 동일) |
| [llm-bench](https://github.com/ckc5800/llm-bench) | OpenAI 호환 엔드포인트 부하 측정 CLI, 동시성 스윕으로 큐잉 병목 진단 | TTFT p50 12.4 → 0.93초 |
| [visual-search](https://github.com/ckc5800/visual-search) | 한국어 멀티모달 상품 검색 | 한국어 50문항 hit@10 90 → 98% |
| [pdm-agent](https://github.com/ckc5800/pdm-agent) | 예지보전 에이전트 (NASA C-MAPSS) | 경보 유효율 93.6~98.0% |
| [demand-forecast](https://github.com/ckc5800/demand-forecast) | M5 수요 예측과 시계열 파운데이션 모델 제로샷 검증 | 전사 RMSSE 0.675, 제로샷 1위 |
| [portfolio-mcp](https://github.com/ckc5800/portfolio-mcp) | 포트폴리오를 조회하는 MCP 서버 | 읽기 전용 도구 10종 |
| [replenish-agent](https://github.com/ckc5800/replenish-agent) | 수요 예측을 발주 결정으로 바꾸고 재고 비용으로 측정, LLM 발주 에이전트와 숫자 검증 게이트 | 계산을 LLM에 맡기면 발주량 정답 일치 5.0/20 |
| [session-rec](https://github.com/ckc5800/session-rec) | 세션 기반 추천의 평가 설계 감사 (RetailRocket) | 분할과 지표 설계만 바꿔도 1, 2위가 뒤집힘 |

**논문과 특허**: 논문 7편, 특허 등록 2건 (제1저자, 제1발명자)
