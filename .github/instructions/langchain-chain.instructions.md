---
description: "Use when editing LangChain LCEL chain definitions, prompt templates, or LLM integrations."
applyTo: "app/chains/**"
---
# LangChain LCEL 체인 컨벤션

## 버전
- `langchain==1.2.15`, `langchain-openai==1.1.12`, `langchain-core==1.2.26`
- deprecated API는 절대 사용하지 않는다

## 금지 목록 (deprecated)
- `langchain_community.chat_models.openai.ChatOpenAI` → `langchain_openai.ChatOpenAI`
- `llm.predict()` / `llm.apredict()` → `llm.invoke()` / `llm.ainvoke()`
- `LLMChain`, `ConversationChain` 등 레거시 Chain 클래스 → LCEL `|` 파이프라인
- `from langchain.chat_models import ...` → `from langchain_openai import ...`
- `from langchain.prompts import ...` → `from langchain_core.prompts import ...`

## LCEL 파이프라인
- `|` (파이프) 연산자로 체인을 합성한다
- 레거시 `Chain` 클래스를 사용하지 않는다
- `RunnableSequence`, `RunnablePassthrough` 등 LCEL 기본 요소를 활용한다

## 체인 구성 패턴
```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_messages([...])
llm = ChatOpenAI(model="gpt-4o-mini", streaming=True)
chain = prompt | llm
```

## 스트리밍
- `chain.astream()`으로 비동기 스트리밍
- `chain.ainvoke()`로 비동기 일반 호출
- 스트리밍 시 `AIMessageChunk`를 반환, `.content`로 텍스트 추출

## 체인과 라우터 분리
- 체인 정의는 `app/chains/` 모듈에 독립 배치
- 라우터(`app/routers/`)에서 체인을 import하여 사용
- 체인 함수는 `messages` 리스트를 입력으로 받는 인터페이스를 제공

## 환경 변수
- API 키는 `app/config.py`의 Settings에서 로드
- 체인 생성 시 `api_key` 파라미터로 명시적 전달
