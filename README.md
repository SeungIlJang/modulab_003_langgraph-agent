# langgraph-agent

LangChain/LangGraph 기반 에이전트 실습 노트북 모음 프로젝트입니다.  
주차별로 Tool Calling, ReAct, StateGraph, Adaptive RAG, Self-RAG, CRAG 등을 실습합니다.

## 환경 요구사항

- Python `>=3.12,<3.13`
- `uv` (권장) 또는 `pip`

## 설치

```bash
# 1) 가상환경 생성/활성화
uv venv
source .venv/bin/activate

# 2) 의존성 설치
uv sync
```

`pip` 사용 시:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -U pip
pip install -e .
```

## 환경 변수 설정

`.env` 파일에 사용하는 모델/서비스 키를 설정하세요.

예시:

```env
OPENAI_API_KEY=...
GOOGLE_API_KEY=...
GROQ_API_KEY=...
TAVILY_API_KEY=...
LANGFUSE_PUBLIC_KEY=...
LANGFUSE_SECRET_KEY=...
```

## 실행

노트북 실행:

```bash
jupyter lab
```

간단 스크립트 실행:

```bash
python main.py
```

## 프로젝트 구성

- `PRJ03_W1_*`: LangChain Tool Calling/Custom Tool/ReAct/create_agent
- `PRJ03_W2_*`: LangGraph StateGraph/MessageGraph/ReAct/Memory/SubGraph/HITL
- `PRJ03_W3_*`: Adaptive RAG/Self-RAG/CRAG/Legal Agent
- `data/`: 실습 데이터
- `chroma_db/`: 벡터DB 로컬 저장소
- `etf_database.db`: 샘플 DB 파일

## 참고 사항

- `.env`, `.venv`, `__pycache__` 등 민감/로컬 파일은 Git 추적 제외 권장
- 노트북은 `[*Ans].ipynb`가 정답 버전, 일반 파일은 실습 버전으로 사용
