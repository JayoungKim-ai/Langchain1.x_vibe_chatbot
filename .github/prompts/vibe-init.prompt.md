---
description: "프로젝트 초기화. 가상환경 확인, 의존성 설치, 디렉터리 구조 생성, 설정 파일 확인까지 한 번에 수행"
name: "vibe-init"
agent: "agent"
---
# 프로젝트 초기화

프로젝트를 처음 시작할 때 필요한 **환경 설정 + 디렉터리 구조 + 기본 파일**을 한 번에 준비해줘.

## 절차

### 1단계: 환경 확인
1. Python 버전을 확인한다 (`python --version` → 3.12 이상)
2. `.venv` 가상환경이 있는지 확인한다
   - 없으면: `python -m venv .venv` 후 활성화
   - 있으면: 활성화 확인

### 2단계: 의존성 설치
3. `requirements.txt`가 있는지 확인한다
4. `pip install -r requirements.txt`로 의존성을 설치한다
5. 핵심 패키지 import 확인:
   ```
   python -c "import fastapi; import langchain; import streamlit; print('OK')"
   ```

### 3단계: 디렉터리 구조 생성
6. 아래 디렉터리와 `__init__.py`가 없으면 생성한다:
   - `app/`
   - `app/routers/`
   - `app/chains/`
   - `app/schemas/`
   - `tests/`
   - `frontend/`

### 4단계: 설정 파일 확인
7. `.env` 파일이 있는지 확인한다
   - 없으면: `.env.example`을 참고하여 `.env` 생성 안내
   - 있으면: `OPENAI_API_KEY`가 설정되어 있는지 확인
8. `.gitignore`에 `.env`, `.venv/`, `__pycache__/`가 포함되어 있는지 확인한다
9. `pyproject.toml`에 `asyncio_mode = "auto"`가 설정되어 있는지 확인한다

### 5단계: 검증
10. `pytest --co -q`로 테스트 수집이 정상인지 확인한다 (테스트 파일이 있는 경우)
11. 초기화 결과를 요약한다:
    - Python 버전
    - 설치된 핵심 패키지 버전 (fastapi, langchain, streamlit)
    - 생성/확인된 디렉터리
    - `.env` 상태

## 주의
- 이미 존재하는 파일은 **덮어쓰지 않는다**
- `.env`의 실제 API 키 값은 출력하지 않는다 (존재 여부만 확인)
