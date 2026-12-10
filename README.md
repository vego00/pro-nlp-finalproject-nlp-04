# DiV (Design In Vibe) · 기획서 부분 수정 멀티 에이전트

네이버 부스트캠프 AI Tech 8기 NLP 트랙 최종 프로젝트([원본 팀 저장소](https://github.com/boostcampaitech8/pro-nlp-finalproject-nlp-04))를 바탕으로, FastAPI + HTML 대시보드와 로컬 모델 실행 환경을 확장한 개인 고도화 저장소입니다.

## 무엇을 해결하는가

기존 문서 생성 에이전트는 한 부분만 고쳐 달라는 요청에도 문서 전체를 다시 생성해, 이미 확정한 내용까지 바뀌는 문제가 있었습니다. DiV는 **기획·수정·시각화 에이전트를 LangGraph로 라우팅**하고 공통 문서 상태를 공유해, **사용자 피드백을 받은 섹션만 재생성하고 확정 내용을 보존**합니다.

## 핵심 구조

- **Supervisor 라우팅**: 사용자 의도와 문서 상태에 따라 Idea, Plan, Research, Visual 하위 그래프를 분기 실행합니다.
- **섹션 단위 부분 수정**: Structured Output으로 단계 간 입출력 스키마를 고정해, 부분 수정 시에도 전체 문서 구조가 깨지지 않게 관리합니다.
- **리서치 연계**: 작성 중 근거가 필요한 항목만 외부 검색 에이전트로 넘겨 보완한 뒤 해당 섹션을 다시 작성합니다.
- **시각화 생성**: 기획서 본문에 필요한 차트·Mermaid 다이어그램을 생성합니다.

```mermaid
graph TD
    start((Start)) --> supervisor[Supervisor Node]
    supervisor --> router{Router Logic}
    router -->|ASK_USER| ask_user[Ask User]
    router -->|RUN_IDEA_STRUCTURING| idea_graph[[Idea Subgraph]]
    router -->|RUN_PLANNING| plan_phase[[Plan Subgraph]]
    router -->|RUN_RESEARCH| research_phase[[Research Subgraph]]
    ask_user --> user_input((User Input))
    idea_graph --> supervisor
    plan_phase --> supervisor
    research_phase --> supervisor
```

## 저장소 구조

| 경로 | 설명 |
| --- | --- |
| `src/graph/` | LangGraph Supervisor 및 하위 에이전트 그래프 |
| `src/agents/` | Idea, Plan, Research, Visual 에이전트 구현 |
| `src/state/` | 공통 문서·대화 상태 스키마 |
| `src/models/`, `src/config/` | LLM 제공자 설정 (기본 로컬 Ollama / `.env` 오버라이드) |
| `src/prompts/` | 단계별 프롬프트 |
| `src/web/` | FastAPI + HTML 대시보드 (기본 실행) |
| `src/main.py`, `src/front/` | 기존 Streamlit UI (엔트리포인트, 화면 컴포넌트) |
| `src/evaluate.py` | 응답 평가 스크립트 |
| `docs/` | [대시보드 실행 안내](docs/dashboard.md), [평가 에이전트](docs/evaluation_agent.md), [로컬 PostgreSQL 안내](docs/postgresql-local.md) |
| `tests/` | 테스트 코드 |

## 실행 방법

### 1. FastAPI + HTML 대시보드 (기본 실행)

```bash
git clone https://github.com/vego00/pro-nlp-finalproject-nlp-04.git
cd pro-nlp-finalproject-nlp-04
uv sync
uv run uvicorn web.app:app --app-dir src --host 127.0.0.1 --port 8000
```

브라우저에서 `http://127.0.0.1:8000`으로 접속합니다. 기본값은 무료 로컬 Ollama 모델이며, `src/config/config.py`의 `DEFAULT_LLM_PROVIDER`, `DEFAULT_LLM_MODEL` 또는 `.env` 설정으로 모델을 변경할 수 있습니다. 상세 설정은 [대시보드 실행 안내](docs/dashboard.md)를 참고하세요.

### 2. 기존 Streamlit UI (팀 프로젝트 원본 UI)

기존 팀 프로젝트 화면은 Streamlit으로 실행합니다.

```bash
uv run streamlit run src/main.py
```

## 담당 역할 (팀 프로젝트 기준)

- **배기헌**: LangGraph 기반 기획·수정·시각화 에이전트 라우팅과 공통 문서 상태 관리 구현, Structured Output 단계 간 스키마 고정, Upstage Solar API 연동
