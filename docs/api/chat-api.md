# Dify Chat / Chatflow API 레퍼런스

> 공식 문서: https://docs.dify.ai/api-reference/chat

## 인증

```
Authorization: Bearer {APP_API_KEY}
Content-Type: application/json
```

API Key는 앱 대시보드 → **API Access** 에서 발급합니다.

---

## POST /chat-messages

대화 메시지를 전송하고 AI 응답을 받습니다.

### 요청 (Request)

```
POST {base_url}/v1/chat-messages
```

**필수 파라미터**:

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `query` | string | 사용자 입력 메시지 |
| `user` | string | 사용자 식별자 (임의 문자열) |
| `response_mode` | string | `"streaming"` 또는 `"blocking"` |

**선택 파라미터**:

| 파라미터 | 타입 | 기본값 | 설명 |
|----------|------|--------|------|
| `inputs` | object | `{}` | 앱 정의 변수 값 |
| `conversation_id` | string | `""` | 이전 대화 ID (대화 이어가기) |
| `files` | array | `[]` | 첨부 파일 목록 |
| `auto_generate_name` | boolean | `true` | 대화 제목 자동 생성 |

**files 항목 구조**:
```json
{
  "type": "image",              // image, document, audio, video, custom
  "transfer_method": "local_file",  // local_file 또는 remote_url
  "upload_file_id": "file-id",      // local_file 방식
  "url": "https://..."              // remote_url 방식
}
```

### 요청 예시

```json
{
  "query": "Dify의 RAG 기능을 설명해줘",
  "response_mode": "streaming",
  "conversation_id": "",
  "user": "user-abc123",
  "inputs": {}
}
```

---

## 응답 (Response)

### Blocking 모드

```json
{
  "event": "message",
  "message_id": "msg_abc123",
  "conversation_id": "conv_xyz789",
  "mode": "chat",
  "answer": "Dify의 RAG 기능은...",
  "metadata": {
    "usage": {
      "prompt_tokens": 156,
      "completion_tokens": 342,
      "total_tokens": 498,
      "total_price": "0.00498"
    },
    "retriever_resources": [
      {
        "position": 1,
        "dataset_name": "제품 문서",
        "document_name": "manual.pdf",
        "score": 0.92,
        "content": "관련 청크 내용..."
      }
    ]
  },
  "created_at": 1705123456
}
```

### Streaming 모드 (SSE)

각 이벤트는 `data: {json}` 형식으로 전송됩니다.

**message 이벤트** (텍스트 청크):
```json
{
  "event": "message",
  "message_id": "msg_abc123",
  "conversation_id": "conv_xyz789",
  "answer": "Dify의",
  "created_at": 1705123456
}
```

**message_end 이벤트** (완료):
```json
{
  "event": "message_end",
  "message_id": "msg_abc123",
  "conversation_id": "conv_xyz789",
  "metadata": {
    "usage": { "total_tokens": 498 },
    "retriever_resources": [...]
  }
}
```

**agent_thought 이벤트** (Agent 사고 과정):
```json
{
  "event": "agent_thought",
  "thought": "검색어를 추출해야겠다...",
  "tool": "google_search",
  "tool_input": "{\"query\": \"Dify RAG\"}",
  "observation": "검색 결과..."
}
```

**error 이벤트**:
```json
{
  "event": "error",
  "status": 400,
  "code": "provider_quota_exceeded",
  "message": "API 쿼터 초과"
}
```

---

## Python 구현 예제

### 완전한 채팅 클라이언트

```python
import requests
import json
from typing import Optional

class DifyChatClient:
    def __init__(self, api_key: str, base_url: str = "https://api.dify.ai/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    
    def chat(
        self,
        query: str,
        user: str = "user",
        conversation_id: str = "",
        inputs: dict = None,
        stream: bool = True
    ) -> tuple[str, str]:
        """
        채팅 메시지 전송
        Returns: (answer, conversation_id)
        """
        payload = {
            "query": query,
            "user": user,
            "conversation_id": conversation_id,
            "inputs": inputs or {},
            "response_mode": "streaming" if stream else "blocking"
        }
        
        if stream:
            return self._stream_chat(payload)
        else:
            return self._blocking_chat(payload)
    
    def _blocking_chat(self, payload: dict) -> tuple[str, str]:
        response = requests.post(
            f"{self.base_url}/chat-messages",
            headers=self.headers,
            json=payload
        )
        response.raise_for_status()
        data = response.json()
        return data["answer"], data["conversation_id"]
    
    def _stream_chat(self, payload: dict) -> tuple[str, str]:
        answer_parts = []
        conversation_id = ""
        
        with requests.post(
            f"{self.base_url}/chat-messages",
            headers=self.headers,
            json=payload,
            stream=True
        ) as response:
            response.raise_for_status()
            
            for line in response.iter_lines():
                if not line:
                    continue
                
                line_str = line.decode("utf-8")
                if not line_str.startswith("data: "):
                    continue
                
                try:
                    data = json.loads(line_str[6:])
                except json.JSONDecodeError:
                    continue
                
                event = data.get("event")
                
                if event == "message":
                    chunk = data.get("answer", "")
                    answer_parts.append(chunk)
                    print(chunk, end="", flush=True)
                    
                elif event == "message_end":
                    conversation_id = data.get("conversation_id", "")
                    print()  # 줄바꿈
                    
                elif event == "error":
                    raise Exception(f"API 오류: {data.get('message')}")
        
        return "".join(answer_parts), conversation_id
    
    def get_conversations(self, user: str, limit: int = 20) -> list:
        """대화 목록 조회"""
        response = requests.get(
            f"{self.base_url}/conversations",
            headers=self.headers,
            params={"user": user, "limit": limit}
        )
        response.raise_for_status()
        return response.json()["data"]
    
    def get_messages(self, conversation_id: str, user: str) -> list:
        """특정 대화의 메시지 조회"""
        response = requests.get(
            f"{self.base_url}/messages",
            headers=self.headers,
            params={"conversation_id": conversation_id, "user": user}
        )
        response.raise_for_status()
        return response.json()["data"]
    
    def delete_conversation(self, conversation_id: str, user: str) -> None:
        """대화 삭제"""
        requests.delete(
            f"{self.base_url}/conversations/{conversation_id}",
            headers=self.headers,
            json={"user": user}
        )
    
    def stop_generation(self, task_id: str, user: str) -> None:
        """진행 중인 생성 중지"""
        requests.post(
            f"{self.base_url}/chat-messages/{task_id}/stop",
            headers=self.headers,
            json={"user": user}
        )


# 사용 예시
client = DifyChatClient(api_key="app-xxxxxxxxxxxx")

# 첫 메시지
answer, conv_id = client.chat("안녕하세요! Dify 사용법을 알려주세요.")

# 대화 이어가기
answer, conv_id = client.chat("더 자세히 알려주세요.", conversation_id=conv_id)

# 대화 목록 조회
conversations = client.get_conversations(user="user")
```

---

## 나머지 엔드포인트

### GET /conversations
```bash
# 대화 목록 조회
curl "https://api.dify.ai/v1/conversations?user=user&limit=20" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

응답:
```json
{
  "data": [
    {
      "id": "conv_abc",
      "name": "Dify에 대해",
      "created_at": 1705123456,
      "updated_at": 1705123456
    }
  ],
  "has_more": false,
  "limit": 20
}
```

### GET /messages
```bash
# 대화 메시지 조회
curl "https://api.dify.ai/v1/messages?conversation_id=conv_abc&user=user" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

### DELETE /conversations/{id}
```bash
curl -X DELETE "https://api.dify.ai/v1/conversations/conv_abc" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"user": "user"}'
```

### POST /conversations/{id}/name
```bash
# 대화 이름 변경
curl -X POST "https://api.dify.ai/v1/conversations/conv_abc/name" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"name": "새로운 대화 이름", "user": "user"}'
```

### POST /audio-to-text
```bash
# 음성 파일 → 텍스트
curl -X POST "https://api.dify.ai/v1/audio-to-text" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx" \
  -F "file=@audio.mp3" \
  -F "user=user"
```

### POST /text-to-audio
```bash
# 텍스트 → 음성
curl -X POST "https://api.dify.ai/v1/text-to-audio" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"text": "안녕하세요", "user": "user"}'
```

### GET /info
```bash
# 앱 기본 정보 조회
curl "https://api.dify.ai/v1/info" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

### GET /parameters
```bash
# 앱 파라미터 (입력 변수, 파일 허용 여부 등) 조회
curl "https://api.dify.ai/v1/parameters?user=user" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```
