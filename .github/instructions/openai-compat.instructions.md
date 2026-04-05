---
description: "Use when editing OpenAI-compatible schemas, chat routers, or response models. Covers API spec compliance and SSE format."
applyTo: "app/schemas/**, app/routers/**"
---
# OpenAI Chat Completions API 호환 규칙

## 엔드포인트
- `POST /v1/chat/completions` — 유일한 채팅 엔드포인트

## 요청 스키마 (필수 필드)
```json
{
  "model": "string",
  "messages": [{"role": "system|user|assistant", "content": "string"}],
  "stream": false,
  "temperature": 0.7,
  "max_tokens": null
}
```

## 비스트리밍 응답
```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "...",
  "choices": [{"index": 0, "message": {"role": "assistant", "content": "..."}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0}
}
```

## 스트리밍 응답 (SSE)
- Content-Type: `text/event-stream`
- 각 청크: `data: {"id":"...","object":"chat.completion.chunk","choices":[{"delta":{"content":"token"}}]}\n\n`
- 종료 시그널: `data: [DONE]\n\n`

## ID 생성
- 비스트리밍: `chatcmpl-` + 랜덤 문자열
- 스트리밍: 동일 요청 내 모든 청크가 같은 ID 공유

## Pydantic 모델
- Pydantic v2 사용, `model_config = ConfigDict(populate_by_name=True)`
- 선택 필드는 `Optional`로 명시, 기본값 지정 필수
