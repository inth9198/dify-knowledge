# Dify Workflow 실행 API 레퍼런스

> 공식 문서: https://docs.dify.ai/api-reference/workflow-execution

## 인증

```
Authorization: Bearer {APP_API_KEY}
Content-Type: application/json
```

---

## POST /workflows/run

워크플로우를 실행합니다.

### 요청

```
POST {base_url}/v1/workflows/run
```

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `inputs` | object | 필수 | 워크플로우 입력 변수 (Start 노드에 정의된 변수) |
| `response_mode` | string | 필수 | `"streaming"` 또는 `"blocking"` |
| `user` | string | 필수 | 사용자 식별자 |
| `files` | array | 선택 | 첨부 파일 목록 |

```json
{
  "inputs": {
    "document_text": "분석할 텍스트 내용...",
    "language": "ko",
    "max_length": 500
  },
  "response_mode": "streaming",
  "user": "user-123"
}
```

---

## 응답

### Blocking 모드

```json
{
  "workflow_run_id": "wfr_abc123",
  "task_id": "task_xyz789",
  "data": {
    "id": "wfr_abc123",
    "workflow_id": "wf_def456",
    "status": "succeeded",
    "outputs": {
      "result": "분석 결과...",
      "summary": "요약본..."
    },
    "error": null,
    "elapsed_time": 3.45,
    "total_tokens": 892,
    "total_steps": 5,
    "created_at": 1705123456,
    "finished_at": 1705123459
  }
}
```

### Streaming 모드 이벤트

**workflow_started**:
```json
{
  "event": "workflow_started",
  "task_id": "task_xyz789",
  "workflow_run_id": "wfr_abc123",
  "data": {
    "id": "wfr_abc123",
    "created_at": 1705123456
  }
}
```

**node_started**:
```json
{
  "event": "node_started",
  "data": {
    "node_id": "node_llm_1",
    "node_type": "llm",
    "title": "문서 분석 LLM",
    "index": 2,
    "predecessor_node_id": "node_retrieval_1"
  }
}
```

**node_finished**:
```json
{
  "event": "node_finished",
  "data": {
    "node_id": "node_llm_1",
    "title": "문서 분석 LLM",
    "status": "succeeded",
    "outputs": {
      "text": "LLM 출력 텍스트"
    },
    "elapsed_time": 1.23,
    "execution_metadata": {
      "total_tokens": 342,
      "total_price": "0.00342"
    }
  }
}
```

**text_chunk** (Answer/LLM 스트리밍):
```json
{
  "event": "text_chunk",
  "data": {
    "text": "분석 결과:",
    "title": "최종 답변",
    "from_variable_selector": ["node_answer_1", "answer"]
  }
}
```

**workflow_finished**:
```json
{
  "event": "workflow_finished",
  "data": {
    "id": "wfr_abc123",
    "status": "succeeded",
    "outputs": {
      "result": "최종 출력값"
    },
    "error": null,
    "elapsed_time": 3.45,
    "total_tokens": 892,
    "total_steps": 5,
    "finished_at": 1705123459
  }
}
```

---

## Python 구현 예제

```python
import requests
import json
from typing import Optional

class DifyWorkflowClient:
    def __init__(self, api_key: str, base_url: str = "https://api.dify.ai/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}",
            "Content-Type": "application/json"
        }
    
    def run(
        self,
        inputs: dict,
        user: str = "user",
        stream: bool = True,
        files: list = None
    ) -> dict:
        """
        워크플로우 실행
        Returns: outputs dict
        """
        payload = {
            "inputs": inputs,
            "user": user,
            "response_mode": "streaming" if stream else "blocking",
            "files": files or []
        }
        
        if stream:
            return self._stream_run(payload)
        else:
            return self._blocking_run(payload)
    
    def _blocking_run(self, payload: dict) -> dict:
        response = requests.post(
            f"{self.base_url}/workflows/run",
            headers=self.headers,
            json=payload
        )
        response.raise_for_status()
        data = response.json()
        return data["data"]["outputs"]
    
    def _stream_run(self, payload: dict) -> dict:
        outputs = {}
        
        with requests.post(
            f"{self.base_url}/workflows/run",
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
                
                if event == "node_started":
                    print(f"▶ 노드 시작: {data['data']['title']}")
                    
                elif event == "node_finished":
                    node = data["data"]
                    status = "✅" if node["status"] == "succeeded" else "❌"
                    print(f"{status} 노드 완료: {node['title']} ({node.get('elapsed_time', 0):.2f}s)")
                    
                elif event == "text_chunk":
                    print(data["data"]["text"], end="", flush=True)
                    
                elif event == "workflow_finished":
                    outputs = data["data"].get("outputs", {})
                    if data["data"]["status"] == "failed":
                        raise Exception(f"워크플로우 실패: {data['data'].get('error')}")
                    
                elif event == "error":
                    raise Exception(f"오류: {data.get('message')}")
        
        return outputs
    
    def get_run_detail(self, workflow_run_id: str) -> dict:
        """실행 결과 상세 조회"""
        response = requests.get(
            f"{self.base_url}/workflows/run/{workflow_run_id}",
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()
    
    def get_run_steps(self, workflow_run_id: str) -> list:
        """실행 단계별 상세 조회"""
        response = requests.get(
            f"{self.base_url}/workflows/run/{workflow_run_id}/steps",
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()["data"]
    
    def get_logs(self, page: int = 1, limit: int = 20) -> dict:
        """실행 로그 목록 조회"""
        response = requests.get(
            f"{self.base_url}/workflows/logs",
            headers=self.headers,
            params={"page": page, "limit": limit}
        )
        response.raise_for_status()
        return response.json()
    
    def stop_run(self, task_id: str, user: str) -> None:
        """실행 중인 워크플로우 중지"""
        requests.post(
            f"{self.base_url}/workflows/tasks/{task_id}/stop",
            headers=self.headers,
            json={"user": user}
        )


# 사용 예시
client = DifyWorkflowClient(api_key="app-xxxxxxxxxxxx")

# 문서 요약 워크플로우 실행
outputs = client.run(
    inputs={
        "document": "매우 긴 문서 내용...",
        "summary_length": "3문장"
    },
    user="user-123"
)

print(f"\n결과: {outputs.get('summary', '')}")
```

---

## 나머지 엔드포인트

### GET /workflows/run/{workflow_run_id}
```bash
curl "https://api.dify.ai/v1/workflows/run/wfr_abc123" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

### GET /workflows/run/{workflow_run_id}/steps
```bash
curl "https://api.dify.ai/v1/workflows/run/wfr_abc123/steps" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

### GET /workflows/logs
```bash
# 실행 로그 목록 (페이지네이션)
curl "https://api.dify.ai/v1/workflows/logs?page=1&limit=20&status=succeeded" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx"
```

쿼리 파라미터:
- `page`: 페이지 번호 (기본 1)
- `limit`: 페이지당 항목 수 (기본 20, 최대 100)
- `status`: `succeeded` / `failed` / `running` 필터

### POST /workflows/tasks/{task_id}/stop
```bash
curl -X POST "https://api.dify.ai/v1/workflows/tasks/task_xyz789/stop" \
  -H "Authorization: Bearer app-xxxxxxxxxxxx" \
  -H "Content-Type: application/json" \
  -d '{"user": "user-123"}'
```

---

## Workflow 상태값

| 상태 | 설명 |
|------|------|
| `running` | 실행 중 |
| `succeeded` | 성공 완료 |
| `failed` | 실패 |
| `stopped` | 사용자가 중지 |
