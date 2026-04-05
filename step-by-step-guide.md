# 단계별 실습 가이드

이 문서를 **위에서 아래로 순서대로** 따라하면 OpenAI-호환 챗봇 API 서버가 완성됩니다.
각 단계마다 **복사-붙여넣기 프롬프트**가 포함되어 있어, Copilot Chat에 그대로 붙여넣으면 됩니다.

---

## 사전 확인

시작하기 전에 아래가 준비되어 있어야 합니다:

- [x] VS Code + GitHub Copilot 확장 설치
- [x] Python 3.12 + `.venv` 가상환경 생성 완료
- [x] `.env` 파일에 `OPENAI_API_KEY` 설정 완료
- [x] 프로젝트 파일 구조 (README, requirements.txt, .github/ 등) 생성 완료

확인 명령:

```powershell
.venv\Scripts\Activate.ps1
python --version          # Python 3.12.x
cat .env                  # OPENAI_API_KEY=sk-... 확인
```

---

## 사용할 도구 요약

### 프롬프트 (슬래시 명령)

Chat 입력창에 `/`를 입력하면 커스텀 프롬프트 목록이 표시됩니다.

| 프롬프트 | 사용법 | 용도 |
|----------|--------|------|
| `/vibe-init` | `/vibe-init` | 프로젝트 초기화 (환경 확인 + 의존성 설치 + 디렉터리 생성) |
| `/vibe-scaffold` | `/vibe-scaffold 모듈명` | 새 모듈 일괄 생성 (TDD 자동) |
| `/vibe-feature` | `/vibe-feature 기능 설명` | 기존 모듈에 기능 추가 (TDD 자동) |

### 에이전트 (Agent Mode)

에이전트는 특정 전문 분야에 맞게 Copilot의 역할을 전환합니다.
Chat 패널 상단의 **에이전트 선택 드롭다운**(기본값: `Agent`)을 클릭하면
커스텀 에이전트 목록이 표시됩니다.

#### `sse-debug` — SSE 스트리밍 디버깅 전문가

Phase 5에서 스트리밍이 제대로 동작하지 않을 때 사용합니다.

**사용 방법**:
1. Chat 패널 상단의 에이전트 드롭다운에서 **sse-debug** 선택
2. 증상을 설명하면 자동으로 코드 분석 → curl 테스트 → 원인 진단 → 수정안 제시

**사용 예시**:
```
SSE 스트리밍 응답이 한 번에 몰아서 출력돼. 토큰 단위로 실시간 출력되어야 하는데 원인을 찾아줘.
```
```
스트리밍 응답 마지막에 data: [DONE]이 빠져 있어. 클라이언트가 연결을 끊지 못하고 있어.
```

**진단 범위**:
- SSE 청크 포맷 (`data: {...}\n\n`) 검증
- `text/event-stream` Content-Type 확인
- `data: [DONE]\n\n` 종료 시그널 누락 진단
- Streamlit ↔ FastAPI 연동 시 스트리밍 문제 해결
- 청크별 `id` 일관성 검증

> 진단이 끝나면 에이전트 드롭다운을 다시 **Agent** (기본값)로 되돌리세요.

#### `code-review` — 읽기 전용 코드 리뷰어

각 Phase를 완료한 후, 또는 Phase 7 최종 마무리에서 코드 품질을 점검할 때 사용합니다.
**코드를 직접 수정하지 않고** 리뷰 결과만 제공합니다.

**사용 방법**:
1. Chat 패널 상단의 에이전트 드롭다운에서 **code-review** 선택
2. 리뷰 대상을 지정하면 자동 분석 후 검토 결과 출력

**사용 예시**:
```
app/routers/chat.py를 리뷰해줘
```
```
전체 프로젝트를 리뷰해줘
```

**검토 항목**:
- OpenAI Chat Completions API 스펙 준수 여부
- 타입 힌트 누락
- 새 기능에 대응하는 테스트가 있는지
- API 키가 코드에 하드코딩되지 않았는지
- LCEL 파이프라인 패턴 준수 (`|` 연산자)
- deprecated API 사용 여부
- Ruff 린트 규칙 준수

**출력 형식**: ✅ 양호 / ⚠️ 개선 권장 / ❌ 수정 필요 — 파일명·라인·수정 제안 포함

> 리뷰가 끝나면 에이전트 드롭다운을 다시 **Agent** (기본값)로 되돌리고,
> 지적된 사항은 일반 Agent 모드에서 수정하세요.

---

### 프롬프트 선택 가이드

| Phase | 슬래시 명령 | 선택 이유 |
|-------|------------|----------|
| 초기 설정 | `/vibe-init` | **프로젝트 초기화** — 환경 확인, 의존성 설치, 디렉터리 생성 |
| Phase 1~4 | `/vibe-scaffold` | **새 모듈 생성** — 테스트 + 구현 + 라우터 등록을 한 번에 스캐폴딩 |
| Phase 5 | `/vibe-feature` | **기존 파일에 기능 추가** — 이미 있는 모듈을 보강 |
| Phase 6~7 | 복붙 프롬프트 | TDD 대상 아님 (프론트엔드 UI / 마무리 정리) |

> **TDD는 별도로 지시할 필요 없습니다.**
> `/vibe-scaffold`와 `/vibe-feature` 모두 내부에 TDD Red→Green→Refactor가 자동 내장되어 있습니다.
> 각 단계마다 `pytest`를 실행하여 실패 → 통과 → 리팩터링 후 재통과를 보여줍니다.

---

---

## Phase 1: 프로젝트 기반 구축

**목표**: FastAPI 앱 팩토리 + 설정 모듈 + 의존성 설치

**산출물**: `app/main.py`, `app/config.py`

### 1-1. 프로젝트 초기화

Copilot Chat에서 `/vibe-init`을 입력:

```
/vibe-init
```

> Python 버전 확인, 의존성 설치, 디렉터리 생성, 설정 파일 확인이 자동으로 진행됩니다.

### 1-2. 앱 팩토리 + 설정 모듈 생성

Copilot Chat에서 `/vibe-scaffold`를 입력하고 뒤에 아래 내용을 작성:

```
/vibe-scaffold FastAPI 앱 팩터리 + 설정 모듈.
1) app/config.py에 pydantic-settings 기반 Settings 클래스
   - OPENAI_API_KEY를 .env에서 로드
   - OPENAI_MODEL 기본값 "gpt-4o-mini"
2) app/main.py에 FastAPI 앱 팩터리
   - create_app() 함수로 앱 생성
   - CORS 미들웨어 설정 (모든 origin 허용, 개발용)
   - 헬스체크 엔드포인트: GET / → {"status": "ok"}
```

> TDD Red→Green→Refactor가 자동으로 진행됩니다.

### 1-3. 확인

```powershell
uvicorn app.main:app --reload --port 8000
# 다른 터미널에서:
curl http://localhost:8000/
# → {"status": "ok"} 이면 성공
```

**체크리스트**:
- [ ] `pip install -r requirements.txt` 성공
- [ ] `app/config.py` — Settings 클래스, OPENAI_API_KEY 로드
- [ ] `app/main.py` — create_app(), CORS, 헬스체크
- [ ] `GET /` → `{"status": "ok"}`

---

---

## Phase 2: OpenAI-호환 스키마 정의 (TDD)

**목표**: OpenAI Chat Completions API 요청/응답 Pydantic v2 모델

**산출물**: `app/schemas/openai.py`, `tests/test_schemas.py`

### 프롬프트

Copilot Chat에서 `/vibe-scaffold`를 입력하고 뒤에 아래 내용을 작성:

```
/vibe-scaffold OpenAI Chat Completions API의 요청/응답 Pydantic v2 모델 모듈.
테스트할 모델:
- ChatMessage: role(system/user/assistant), content(str)
- ChatCompletionRequest: model(str), messages(list[ChatMessage]),
  stream(bool, 기본 false), temperature(float, 기본 0.7), max_tokens(Optional[int])
- ChatCompletionChoice: index(int), message(ChatMessage), finish_reason(str)
- UsageInfo: prompt_tokens(int), completion_tokens(int), total_tokens(int)
- ChatCompletionResponse: id(str), object("chat.completion"), created(int),
  model(str), choices(list), usage(UsageInfo)
- 스트리밍용: DeltaMessage, ChatCompletionChunkChoice, ChatCompletionChunk
- 엣지 케이스: 필수 필드 누락, 잘못된 role 값
```

> TDD Red→Green→Refactor가 자동으로 진행됩니다.

### 확인

```powershell
pytest tests/test_schemas.py -v
# 모든 테스트 PASSED
```

**체크리스트**:
- [ ] `app/schemas/openai.py` — 모든 Pydantic v2 모델 정의
- [ ] `tests/test_schemas.py` — 모델 검증 테스트 전체 통과
- [ ] `pydantic_model.model_dump()` 사용 (`.dict()` 금지)

---

---

## Phase 3: LangChain LCEL 체인 구현 (TDD)

**목표**: LangChain LCEL 파이프라인으로 LLM 호출 체인 구현

**산출물**: `app/chains/base.py`, `tests/test_chains.py`

### 프롬프트

Copilot Chat에서 `/vibe-scaffold`를 입력하고 뒤에 아래 내용을 작성:

```
/vibe-scaffold LangChain LCEL 체인 모듈 (app/chains/base.py).
- create_chain(api_key, model): ChatOpenAI + ChatPromptTemplate LCEL 체인 반환
- invoke_chain(chain, messages): 비동기 호출 → 문자열 응답
- astream_chain(chain, messages): 비동기 스트리밍 → AsyncIterator[str]
- ChatOpenAI는 반드시 mock 처리
- messages는 [{"role": "user", "content": "hello"}] 형식
- ChatPromptTemplate.from_messages()로 프롬프트 생성
- | 파이프 연산자로 체인 합성
- astream()과 ainvoke() 모두 지원
```

> TDD Red→Green→Refactor가 자동으로 진행됩니다.

### 확인

```powershell
pytest tests/test_chains.py -v
# 모든 테스트 PASSED
```

**체크리스트**:
- [ ] `app/chains/base.py` — `create_chain()`, 호출/스트리밍 함수
- [ ] `from langchain_openai import ChatOpenAI` 사용 (deprecated 금지)
- [ ] `from langchain_core.prompts import ChatPromptTemplate` 사용
- [ ] `|` 파이프 연산자로 LCEL 체인 합성
- [ ] `tests/test_chains.py` — mock 기반 테스트 전체 통과

---

---

## Phase 4: Chat Completions 엔드포인트 (TDD)

**목표**: `POST /v1/chat/completions` — 비스트리밍 + SSE 스트리밍 지원

**산출물**: `app/routers/chat.py`, `tests/conftest.py`, `tests/test_chat.py`

### 프롬프트

Copilot Chat에서 `/vibe-scaffold`를 입력하고 뒤에 아래 내용을 작성:

```
/vibe-scaffold POST /v1/chat/completions 엔드포인트 모듈.
1) tests/conftest.py에 공용 fixture:
   - app fixture: create_app() 호출
   - client fixture: httpx.AsyncClient + ASGITransport
2) tests/test_chat.py에 테스트:
   - test_chat_completion_non_streaming: stream=false → 200, OpenAI 응답 형식
   - test_chat_completion_streaming: stream=true → 200, text/event-stream, SSE 청크
   - test_chat_completion_missing_model: model 누락 → 422
   - test_chat_completion_empty_messages: messages 빈 배열 → 422
   - 체인 호출은 mock 처리
3) app/routers/chat.py에 라우터:
   - stream=false: JSON 응답
   - stream=true: sse-starlette의 EventSourceResponse로 SSE 스트리밍
   - 각 SSE 청크는 data: {json}\n\n 형식
   - 마지막에 data: [DONE]\n\n 전송
4) app/main.py에 라우터 등록
```

> TDD Red→Green→Refactor가 자동으로 진행됩니다.

### 확인

```powershell
pytest -v
# 모든 테스트 PASSED

# 수동 테스트 (서버 실행 상태에서)
curl -X POST http://localhost:8000/v1/chat/completions `
  -H "Content-Type: application/json" `
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"hello"}],"stream":false}'
```

**체크리스트**:
- [ ] `tests/conftest.py` — `app`, `client` fixture
- [ ] `tests/test_chat.py` — 비스트리밍, 스트리밍, 에러 테스트
- [ ] `app/routers/chat.py` — POST /v1/chat/completions
- [ ] `app/main.py`에 라우터 등록
- [ ] 비스트리밍: JSON 응답, `object: "chat.completion"`
- [ ] 스트리밍: `text/event-stream`, `data: {...}\n\n`

---

---

## Phase 5: SSE 스트리밍 고도화

**목표**: OpenAI 완전 호환 SSE 스트리밍

**산출물**: 기존 파일 보강 (test_chat.py, chat.py)

### 프롬프트

Copilot Chat에서 `/vibe-feature`를 입력하고 뒤에 아래 내용을 작성:

```
/vibe-feature SSE 스트리밍 고도화.
1) tests/test_chat.py에 스트리밍 테스트 추가:
   - 각 SSE 청크가 data: {"id":"...","object":"chat.completion.chunk",...}\n\n 형식인지
   - 모든 청크의 id가 동일한지
   - 마지막 청크에 finish_reason: "stop"이 있는지
   - 맨 끝에 data: [DONE]\n\n이 있는지
   - 스트리밍 중 에러 발생 시 에러 청크를 SSE로 전송하는지
2) app/routers/chat.py의 스트리밍 로직 고도화:
   - chatcmpl- 접두사 + 랜덤 ID (동일 요청 내 모든 청크 공유)
   - delta.content에 토큰 텍스트
   - 마지막 청크의 delta는 비어있고, finish_reason: "stop"
   - data: [DONE]\n\n 종료 시그널
   - try/except로 스트리밍 중 에러 처리
```

> TDD Red→Green→Refactor가 자동으로 진행됩니다.

### 확인

```powershell
pytest -v

# SSE 수동 테스트 (스트리밍 출력 확인)
curl -N -X POST http://localhost:8000/v1/chat/completions `
  -H "Content-Type: application/json" `
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"hello"}],"stream":true}'
# → data: {"id":"chatcmpl-...","object":"chat.completion.chunk",...}
# → ...
# → data: [DONE]
```

> **문제가 있다면?** Chat에서 에이전트를 `sse-debug`로 바꾸고 증상을 설명하세요.

**체크리스트**:
- [ ] SSE 청크마다 동일한 `chatcmpl-` ID
- [ ] 마지막 청크: `finish_reason: "stop"`, `delta: {}`
- [ ] 종료 시그널: `data: [DONE]\n\n`
- [ ] 에러 시 SSE로 에러 청크 전송
- [ ] 전체 테스트 통과

---

---

## Phase 6: Streamlit 프론트엔드 연동

**목표**: Streamlit 채팅 UI로 백엔드와 대화

**산출물**: `frontend/app.py`

### 프롬프트

```
Phase 6을 진행해줘.
docs/frontend-setup.md를 참고하여 frontend/app.py에
Streamlit 채팅 UI를 만들어줘.
1) 모델 선택 사이드바 (gpt-4o-mini, gpt-4o, gpt-3.5-turbo)
2) 스트리밍 on/off 체크박스
3) SSE 스트리밍 파싱:
   - httpx.Client.stream()으로 data: {...}\n\n 라인 읽기
   - data: [DONE]\n\n에서 중단
   - st.empty() + placeholder.markdown()으로 실시간 표시
4) 비스트리밍: httpx.Client.post()로 JSON 응답 처리
5) st.session_state.messages로 대화 기록 유지
```

### 실행

```powershell
# 터미널 1: 백엔드
uvicorn app.main:app --reload --port 8000

# 터미널 2: 프론트엔드
streamlit run frontend/app.py
```

브라우저에서 **http://localhost:8501** 접속 → 채팅 테스트

**체크리스트**:
- [ ] `frontend/app.py` 생성
- [ ] 사이드바: 모델 선택, 스트리밍 토글
- [ ] 스트리밍 모드: 응답이 실시간으로 타이핑됨
- [ ] 비스트리밍 모드: 응답이 한 번에 표시됨
- [ ] 대화 기록이 유지됨

---

---

## Phase 7: 최종 마무리

**목표**: 전체 테스트 통과, 린트 정리, 최종 검증

### 프롬프트

```
Phase 7 마무리를 진행해줘.
1) pytest -v로 전체 테스트가 통과하는지 확인해.
2) ruff check . --fix로 린트를 정리해.
3) (선택) 모든 응답에 X-Request-ID 헤더를 추가해서 디버깅을 편하게 해줘.
4) 최종 프로젝트 구조와 구현 상태를 요약해줘.
```

### 코드 리뷰

Chat에서 에이전트를 `code-review`로 바꾸고:

```
전체 프로젝트를 리뷰해줘
```

### 최종 확인

```powershell
# 전체 테스트
pytest -v

# 린트
ruff check .

# 서버 실행
uvicorn app.main:app --reload --port 8000

# 프론트엔드 실행
streamlit run frontend/app.py
```

**최종 체크리스트**:
- [ ] `pytest -v` — 전체 PASSED
- [ ] `ruff check .` — 에러 0
- [ ] `GET /` → `{"status": "ok"}`
- [ ] `POST /v1/chat/completions` (비스트리밍) → OpenAI 호환 JSON
- [ ] `POST /v1/chat/completions` (스트리밍) → SSE + `[DONE]`
- [ ] Streamlit UI에서 대화 정상 동작

---

---

## 완성된 프로젝트 구조

```
AS.1.2_chatbot/
├── app/
│   ├── main.py              # FastAPI 앱 팩토리
│   ├── config.py            # 환경 변수 설정
│   ├── routers/
│   │   └── chat.py          # POST /v1/chat/completions
│   ├── chains/
│   │   └── base.py          # LangChain LCEL 체인
│   └── schemas/
│       └── openai.py        # OpenAI-호환 Pydantic 모델
├── frontend/
│   └── app.py               # Streamlit 채팅 UI
├── tests/
│   ├── conftest.py          # 공용 fixture
│   ├── test_schemas.py      # 스키마 테스트
│   ├── test_chains.py       # 체인 테스트
│   └── test_chat.py         # 엔드포인트 테스트
├── .env                     # API 키 (커밋 금지)
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 문제 해결 가이드

| 증상 | 원인 | 해결 |
|------|------|------|
| `ModuleNotFoundError` | 의존성 미설치 | `pip install -r requirements.txt` |
| `ValidationError` | Pydantic 모델 필드 불일치 | `app/schemas/openai.py` 확인 |
| SSE가 한 번에 출력 | 청크 포맷 오류 | `@sse-debug` 에이전트로 진단 |
| `Connection refused` | 서버 미실행 | `uvicorn app.main:app --reload --port 8000` |
| `DeprecationWarning` | deprecated API 사용 | `.github/copilot-instructions.md`의 금지 목록 확인 |
| 테스트 실패 | mock 경로 불일치 | mock 대상은 **사용처 경로**로 지정 (예: `app.chains.base.ChatOpenAI`) |
| Streamlit 빈 화면 | 백엔드 미실행 | 터미널 1에서 백엔드 먼저 실행 |
