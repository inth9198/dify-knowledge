# Dify 지식베이스(Knowledge Base) API 레퍼런스

> 공식 문서: https://docs.dify.ai/api-reference/datasets

## 인증

지식베이스 API는 **Dataset API Key**를 사용합니다 (앱 API Key와 다름).

```
Authorization: Bearer {DATASET_API_KEY}
Content-Type: application/json
```

Dataset API Key 발급: Workspace Settings → **API Keys** → Dataset API Key

---

## 지식베이스(Dataset) API

### POST /datasets - 지식베이스 생성

```bash
curl -X POST https://api.dify.ai/v1/datasets \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "제품 매뉴얼",
    "description": "제품 사용 설명서 모음",
    "indexing_technique": "high_quality",
    "permission": "only_me"
  }'
```

| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `name` | string | 지식베이스 이름 |
| `description` | string | 설명 (선택) |
| `indexing_technique` | string | `high_quality` (임베딩) 또는 `economy` (키워드만) |
| `permission` | string | `only_me` / `all_team_members` / `partial_members` |

응답:
```json
{
  "id": "ds_abc123",
  "name": "제품 매뉴얼",
  "description": "제품 사용 설명서 모음",
  "provider": "vendor",
  "permission": "only_me",
  "data_source_type": null,
  "indexing_technique": "high_quality",
  "app_count": 0,
  "document_count": 0,
  "word_count": 0,
  "created_by": "user-abc",
  "created_at": 1705123456
}
```

### GET /datasets - 지식베이스 목록

```bash
curl "https://api.dify.ai/v1/datasets?page=1&limit=20" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

### DELETE /datasets/{dataset_id} - 지식베이스 삭제

```bash
curl -X DELETE "https://api.dify.ai/v1/datasets/ds_abc123" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

---

## 문서(Document) API

### POST /datasets/{id}/document/create_by_text - 텍스트로 문서 생성

```bash
curl -X POST "https://api.dify.ai/v1/datasets/ds_abc123/document/create_by_text" \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "FAQ 문서",
    "text": "Q: Dify란 무엇인가?\nA: Dify는 AI 앱 개발 플랫폼입니다.",
    "indexing_technique": "high_quality",
    "process_rule": {
      "mode": "automatic"
    }
  }'
```

### POST /datasets/{id}/document/create_by_file - 파일로 문서 생성

```bash
curl -X POST "https://api.dify.ai/v1/datasets/ds_abc123/document/create_by_file" \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -F "file=@manual.pdf;type=application/pdf" \
  -F 'data={
    "indexing_technique": "high_quality",
    "process_rule": {
      "mode": "custom",
      "rules": {
        "pre_processing_rules": [
          {"id": "remove_extra_spaces", "enabled": true},
          {"id": "remove_urls_emails", "enabled": false}
        ],
        "segmentation": {
          "separator": "\n\n",
          "max_tokens": 500,
          "chunk_overlap": 50
        }
      }
    }
  }'
```

**process_rule.mode 옵션**:
- `automatic`: 자동 청킹
- `custom`: 수동 청킹 설정

**custom 청킹 옵션**:
```json
{
  "mode": "custom",
  "rules": {
    "pre_processing_rules": [
      {"id": "remove_extra_spaces", "enabled": true},
      {"id": "remove_urls_emails", "enabled": false}
    ],
    "segmentation": {
      "separator": "\n\n",
      "max_tokens": 500,
      "chunk_overlap": 50
    }
  }
}
```

응답:
```json
{
  "document": {
    "id": "doc_xyz789",
    "name": "manual.pdf",
    "created_at": 1705123456
  },
  "batch": "batch_abc123"
}
```

### GET /datasets/{id}/documents/{doc_id} - 문서 조회

```bash
curl "https://api.dify.ai/v1/datasets/ds_abc123/documents/doc_xyz789" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

### GET /datasets/{id}/documents - 문서 목록

```bash
curl "https://api.dify.ai/v1/datasets/ds_abc123/documents?page=1&limit=20" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

문서 상태:
```json
{
  "indexing_status": "completed",  // queuing, indexing, completed, error, paused
  "enabled": true,
  "word_count": 1234,
  "token_count": 567
}
```

### DELETE /datasets/{id}/documents/{doc_id} - 문서 삭제

```bash
curl -X DELETE "https://api.dify.ai/v1/datasets/ds_abc123/documents/doc_xyz789" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

### GET /datasets/{id}/documents/{doc_id}/indexing-status - 인덱싱 상태 확인

```bash
curl "https://api.dify.ai/v1/datasets/ds_abc123/documents/batch/batch_abc123/indexing-status" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

응답:
```json
{
  "data": [{
    "id": "doc_xyz789",
    "indexing_status": "indexing",
    "processing_started_at": 1705123456,
    "completed_at": null,
    "error": null,
    "completed_segments": 12,
    "total_segments": 35
  }]
}
```

---

## 청크(Chunk/Segment) API

### GET /datasets/{id}/documents/{doc_id}/segments - 청크 목록

```bash
curl "https://api.dify.ai/v1/datasets/ds_abc123/documents/doc_xyz789/segments?page=1&limit=20" \
  -H "Authorization: Bearer {DATASET_API_KEY}"
```

응답:
```json
{
  "data": [{
    "id": "seg_abc",
    "content": "청크 텍스트 내용",
    "position": 1,
    "word_count": 120,
    "tokens": 145,
    "keywords": ["Dify", "AI", "플랫폼"],
    "enabled": true
  }]
}
```

### POST /datasets/{id}/documents/{doc_id}/segments - 청크 추가

```bash
curl -X POST "https://api.dify.ai/v1/datasets/ds_abc123/documents/doc_xyz789/segments" \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "segments": [
      {
        "content": "새로운 청크 내용",
        "answer": "Q&A 방식일 때 답변 (선택)",
        "keywords": ["키워드1", "키워드2"],
        "enabled": true
      }
    ]
  }'
```

### PATCH /datasets/{id}/documents/{doc_id}/segments/{seg_id} - 청크 수정

```bash
curl -X PATCH "https://api.dify.ai/v1/datasets/ds_abc123/documents/doc_xyz789/segments/seg_abc" \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "segment": {
      "content": "수정된 청크 내용",
      "enabled": true
    }
  }'
```

---

## Python 구현 예제

```python
import requests
import time

class DifyKnowledgeClient:
    def __init__(self, api_key: str, base_url: str = "https://api.dify.ai/v1"):
        self.api_key = api_key
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {api_key}"
        }
    
    def create_dataset(self, name: str, description: str = "") -> str:
        """지식베이스 생성, dataset_id 반환"""
        response = requests.post(
            f"{self.base_url}/datasets",
            headers={**self.headers, "Content-Type": "application/json"},
            json={
                "name": name,
                "description": description,
                "indexing_technique": "high_quality",
                "permission": "only_me"
            }
        )
        response.raise_for_status()
        return response.json()["id"]
    
    def upload_text(self, dataset_id: str, name: str, text: str) -> str:
        """텍스트 문서 업로드, document_id 반환"""
        response = requests.post(
            f"{self.base_url}/datasets/{dataset_id}/document/create_by_text",
            headers={**self.headers, "Content-Type": "application/json"},
            json={
                "name": name,
                "text": text,
                "indexing_technique": "high_quality",
                "process_rule": {"mode": "automatic"}
            }
        )
        response.raise_for_status()
        return response.json()["document"]["id"]
    
    def upload_file(self, dataset_id: str, file_path: str) -> tuple[str, str]:
        """파일 업로드, (document_id, batch_id) 반환"""
        with open(file_path, "rb") as f:
            response = requests.post(
                f"{self.base_url}/datasets/{dataset_id}/document/create_by_file",
                headers=self.headers,
                files={"file": f},
                data={"data": '{"indexing_technique":"high_quality","process_rule":{"mode":"automatic"}}'}
            )
        response.raise_for_status()
        data = response.json()
        return data["document"]["id"], data["batch"]
    
    def wait_for_indexing(self, dataset_id: str, batch_id: str, timeout: int = 300):
        """인덱싱 완료까지 대기"""
        start = time.time()
        while time.time() - start < timeout:
            response = requests.get(
                f"{self.base_url}/datasets/{dataset_id}/documents/batch/{batch_id}/indexing-status",
                headers=self.headers
            )
            status_list = response.json()["data"]
            
            all_done = all(
                s["indexing_status"] in ("completed", "error")
                for s in status_list
            )
            
            if all_done:
                for s in status_list:
                    if s["indexing_status"] == "error":
                        print(f"인덱싱 오류: {s.get('error')}")
                return
            
            completed = sum(1 for s in status_list if s["indexing_status"] == "completed")
            total = len(status_list)
            print(f"인덱싱 중... {completed}/{total}")
            time.sleep(3)
        
        raise TimeoutError("인덱싱 타임아웃")


# 사용 예시
client = DifyKnowledgeClient(api_key="dataset-xxxxxxxxxxxx")

# 지식베이스 생성
dataset_id = client.create_dataset("제품 문서", "제품 관련 문서 모음")

# 텍스트 추가
doc_id = client.upload_text(dataset_id, "FAQ", "Q: 환불 정책은?\nA: 구매 후 30일 이내 환불 가능합니다.")

# 파일 업로드
doc_id, batch_id = client.upload_file(dataset_id, "manual.pdf")
client.wait_for_indexing(dataset_id, batch_id)
print("인덱싱 완료!")
```

---

## 검색 테스트 API

```bash
# 지식베이스에서 검색 테스트
curl -X POST "https://api.dify.ai/v1/datasets/{dataset_id}/retrieve" \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "환불 정책",
    "retrieval_model": {
      "search_method": "hybrid_search",
      "reranking_enable": true,
      "top_k": 5,
      "score_threshold": 0.5
    }
  }'
```
