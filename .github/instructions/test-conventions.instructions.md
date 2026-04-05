---
description: "Use when writing or editing test files. Covers pytest-asyncio patterns, mocking conventions, and fixture rules for this project."
applyTo: "tests/**"
---
# 테스트 작성 컨벤션

## 프레임워크
- pytest + pytest-asyncio + httpx
- `pytest.mark.asyncio`로 비동기 테스트 마킹

## Fixture
- `conftest.py`에 공통 fixture 배치
- `AsyncClient` fixture로 FastAPI 앱 테스트:
  ```python
  @pytest.fixture
  async def client(app):
      async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
          yield c
  ```

## 모킹
- 외부 LLM 호출은 반드시 mock 처리한다
- `unittest.mock.patch` 또는 `pytest-mock`의 `mocker` fixture 사용
- mock 대상은 실제 import 경로가 아닌 **사용처 경로**로 지정:
  ```python
  @patch("app.chains.base.ChatOpenAI")
  ```

## 네이밍
- 함수: `test_<기능>_<시나리오>` (예: `test_chat_completion_returns_valid_response`)
- 파일: `test_<모듈>.py`

## 검증 패턴
- 상태코드, 응답 구조, 필드 타입을 반드시 검증
- Pydantic 모델의 `model_validate()`로 응답 스키마 검증
- SSE 스트리밍은 `aiter_lines()` 또는 `aiter_text()`로 검증
