# LangChain v1을 활용한 챗봇 개발 프로젝트 실습

## 프로젝트 개요

Streamlit 채팅 UI + **OpenAI-호환 챗봇 API 서버**를 LangChain v1 + FastAPI로 구축한다.
개발 방식은 **TDD(테스트 주도 개발)** 와 **바이브 코딩(Vibe Coding)** 을 병행한다.

## 기술 스택

| 계층 | 기술 | 비고 |
|------|------|------|
| 프론트엔드 | Streamlit | `frontend/app.py`, 동일 `.venv`에서 실행 |
| API 서버 | FastAPI + Uvicorn | OpenAI Chat Completions API 호환 엔드포인트 |
| 체인/에이전트 | LangChain v1 (`langchain==1.2.15`) | LCEL 파이프라인 기반, deprecated API 사용 금지 |
| 스트리밍 | SSE (Server-Sent Events) | `sse-starlette` 활용 |
| 테스트 | pytest + pytest-asyncio + httpx | 비동기 테스트 기본 |
| Python | 3.12 | `.venv` 가상환경 사용 |

## 아키텍처

```
Streamlit Chat UI (프론트엔드)
        │
        ▼  HTTP POST /v1/chat/completions
   FastAPI (OpenAI-compatible)
        │
   LangChain v1 (LCEL chain)
        │
   LLM Provider
```

핵심 원칙:
- FastAPI 라우터는 **OpenAI Chat Completions API 스펙**(`POST /v1/chat/completions`)을 준수한다.
- 스트리밍 응답은 `text/event-stream` + `data: {...}\n\n` 형식의 SSE를 사용한다.
- LangChain 체인은 라우터와 분리하여 `app/chains/` 모듈에 독립 배치한다.

## 코드 스타일

- Python: Ruff 기본 규칙, 줄 길이 100
- 타입 힌트: 함수 시그니처에 반드시 명시
- import 순서: stdlib → third-party → local (`ruff`가 자동 정렬)
- Pydantic v2 모델을 요청/응답 스키마로 사용

## 프로젝트 구조 (목표)

```
app/
  main.py              # FastAPI 앱 팩토리
  routers/
    chat.py            # /v1/chat/completions 엔드포인트
  chains/
    base.py            # LangChain LCEL 체인 정의
  schemas/
    openai.py          # OpenAI-호환 요청/응답 Pydantic 모델
  config.py            # 환경 변수·설정 로드
frontend/
  app.py               # Streamlit 채팅 UI
tests/
  conftest.py          # 공용 fixture (AsyncClient 등)
  test_chat.py         # 채팅 엔드포인트 TDD 테스트
  test_chains.py       # 체인 단위 테스트
```

## 빌드 & 실행

```bash
# 의존성 설치
pip install -r requirements.txt

# 백엔드 서버 실행
uvicorn app.main:app --reload --port 8000

# 프론트엔드 실행 (별도 터미널)
streamlit run frontend/app.py

# 테스트 실행
pytest -v

# 린트
ruff check . --fix
```

## TDD 워크플로

1. **Red**: 실패하는 테스트를 먼저 작성한다.
2. **Green**: 테스트를 통과하는 최소 코드를 구현한다.
3. **Refactor**: 중복 제거·구조 개선 후 테스트가 여전히 통과하는지 확인한다.

테스트 작성 규칙:
- 테스트 파일은 `tests/` 디렉터리에 `test_` 접두사로 배치
- 비동기 엔드포인트 테스트는 `httpx.AsyncClient` + `pytest.mark.asyncio` 사용
- 외부 LLM 호출은 `unittest.mock.patch` 또는 `pytest-mock`으로 모킹

## 컨벤션

- 환경 변수는 `.env` 파일로 관리하며 `pydantic-settings`로 로드한다. **`.env`는 절대 커밋하지 않는다.**
- 커밋 메시지: `feat:`, `fix:`, `test:`, `docs:` 접두사 사용 (Conventional Commits)
- 새 기능 추가 시 반드시 대응하는 테스트를 함께 작성한다.
- LangChain 체인은 `|` (파이프) 연산자로 LCEL 합성하며, 레거시 `Chain` 클래스를 사용하지 않는다.

## LangChain deprecated API 금지

**절대 사용하지 않는 deprecated 코드:**
- `langchain_community.chat_models.openai.ChatOpenAI` → `langchain_openai.ChatOpenAI` 사용
- `llm.predict()`, `llm.apredict()` → `llm.invoke()`, `llm.ainvoke()` 사용
- `llm.predict_messages()` → `llm.invoke()` 사용
- `Chain` 레거시 클래스(`LLMChain`, `ConversationChain` 등) → LCEL `|` 파이프라인 사용
- `pydantic_model.dict()` → `pydantic_model.model_dump()` 사용
- `pydantic_model.json()` → `pydantic_model.model_dump_json()` 사용
- `from langchain.chat_models import ...` → `from langchain_openai import ...` 사용
- `from langchain.prompts import ...` → `from langchain_core.prompts import ...` 사용

## 언어

- 코드: 영어 (변수명, 함수명, 주석)
- 문서·커밋 메시지 본문·실습 가이드: 한글
