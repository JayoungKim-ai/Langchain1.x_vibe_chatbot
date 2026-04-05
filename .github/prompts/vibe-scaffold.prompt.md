---
description: "바이브 코딩으로 새 모듈의 전체 스캐폴딩(파일 구조 + 테스트 + 구현)을 한 번에 생성할 때 사용"
name: "vibe-scaffold"
agent: "agent"
argument-hint: "생성할 모듈 이름과 역할을 설명하세요"
---
# 바이브 스캐폴딩: 모듈 일괄 생성

새 모듈의 **테스트 + 구현 + 라우터 등록**을 한 번에 생성해줘.

## 규칙
- 프로젝트 구조를 준수한다: `app/` 아래 적절한 하위 디렉터리에 배치
- 테스트 파일도 함께 생성한다 (`tests/test_<모듈>.py`)
- 타입 힌트와 Pydantic v2 모델을 사용한다
- `app/main.py`에 라우터 등록이 필요하면 추가한다
- **반드시 TDD Red→Green→Refactor 순서를 따르며, 각 단계에서 pytest를 실행한다**
- 외부 API 호출이 있는 라우터에는 에러 핸들링을 포함한다:
  - `openai.AuthenticationError` → 401 응답
  - `openai.RateLimitError` → 429 응답
  - 기타 예외 → 500 응답 (OpenAI 에러 형식: `{"error": {"message", "type", "code"}}`)


## 절차 (TDD 자동 적용)

### 1단계: Red — 실패하는 테스트 작성
1. 기존 프로젝트 구조와 패턴을 파악한다
2. `tests/test_<모듈>.py`에 테스트를 먼저 작성한다 (구현 코드 없이)
3. `pytest tests/test_<모듈>.py -v`를 실행하여 **테스트가 실패(FAILED)하는 것을 확인**한다
4. 실패 결과를 보여준다

### 2단계: Green — 최소 구현
5. 테스트를 통과하는 **최소한의 구현 코드**를 작성한다
6. 라우터 등록이 필요하면 `app/main.py`에 추가한다
7. `pytest tests/test_<모듈>.py -v`를 실행하여 **테스트가 통과(PASSED)하는 것을 확인**한다
8. 통과 결과를 보여준다

### 3단계: Refactor — 코드 개선
9. 중복 제거, 네이밍 개선, 구조 정리 등 리팩터링한다
10. `pytest -v`를 실행하여 **전체 테스트가 여전히 통과하는 것을 확인**한다
11. 생성된 파일 목록과 역할을 요약한다

## 생성할 모듈
${input}
