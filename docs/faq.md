# Dify 자주 묻는 질문 (FAQ)

---

## 일반 질문

### Dify는 무료인가요?

- **클라우드 (dify.ai)**: 무료 플랜 제공 (200 메시지/월, 앱 10개)
- **셀프호스팅**: 완전 무료 (오픈소스 Apache 2.0)
- **유료 플랜**: Pro $59/월 (무제한 앱, 5백만 메시지)

### Dify와 LangChain의 차이는?

| 항목 | Dify | LangChain |
|------|------|-----------|
| 대상 | 개발자 + 비개발자 | 개발자 전용 |
| 인터페이스 | 비주얼 UI + API | 코드 라이브러리 |
| 배포 | 자체 서버 내장 | 별도 배포 필요 |
| 모니터링 | 내장 LLMOps | 별도 도구 필요 |
| 학습 곡선 | 낮음 | 높음 |

### Dify와 Flowise의 차이는?

| 항목 | Dify | Flowise |
|------|------|---------|
| 기반 | Python + TypeScript | Node.js |
| 기능 | 더 다양 (에이전트, 플러그인, LLMOps) | 상대적으로 단순 |
| 커뮤니티 | 더 큰 생태계 | 소규모 |
| 한국어 지원 | 좋음 | 제한적 |

---

## 설치 및 설정

### Docker Compose로 설치 시 어떤 포트를 사용하나요?

기본 설정:
- HTTP: `80` (Nginx)
- HTTPS: `443` (Nginx)
- API 서버: `5001` (내부, 외부 직접 접근 불필요)
- Weaviate: `8080` (내부)

포트 변경 시 `.env`:
```env
EXPOSE_NGINX_PORT=8080
EXPOSE_NGINX_SSL_PORT=8443
```

### 기존 PostgreSQL/Redis를 사용하고 싶어요

`.env`에서 내장 서비스 대신 외부 서비스 연결 설정:
```env
DB_HOST=your-postgres-host
DB_PORT=5432
DB_PASSWORD=your-password

REDIS_HOST=your-redis-host
REDIS_PORT=6379
REDIS_PASSWORD=your-redis-password
```
그런 다음 `docker-compose.yaml`에서 `db`, `redis` 서비스 제거.

### Kubernetes에 배포하려면?

공식 Helm Chart:
```bash
helm repo add dify https://langgenius.github.io/dify-helm
helm install dify dify/dify -f values.yaml
```

GitHub: https://github.com/douban/charts/tree/main/charts/dify

---

## 모델 설정

### 어떤 LLM을 무료로 사용할 수 있나요?

무료 또는 무료 티어를 제공하는 제공자:
- **Google Gemini**: API 무료 티어 (Gemini-1.5-flash)
- **Groq**: 빠른 속도, 무료 티어 (Llama, Mixtral)
- **Ollama**: 로컬 실행 (완전 무료, 하드웨어 필요)
- **OpenRouter**: 여러 무료 모델 제공

### Ollama 로컬 모델 연동 방법

```
Workspace Settings → Model Provider → Ollama
Base URL: http://host.docker.internal:11434  (Mac/Windows)
          http://172.17.0.1:11434            (Linux)
```

**주의**: Docker 내부에서는 `localhost` 대신 `host.docker.internal` 사용

### HyperCLOVA X (네이버 CLOVA) 연동 방법

```
Workspace Settings → Model Provider → Clova Studio
API Key: CLOVA Studio에서 발급한 API Key
```

지원 모델: HCX-003, HCX-DASH-001 등

---

## 워크플로우

### Workflow와 Chatflow 중 어떤 걸 써야 하나요?

- **반복적인 대화 필요** → Chatflow
- **일회성 처리 (문서 요약, 데이터 분석)** → Workflow
- **주기적 자동화 (배치 작업)** → Workflow + Schedule Trigger
- **외부 이벤트 처리** → Workflow + Webhook Trigger

### 워크플로우에서 반복 처리가 필요한 경우

배열 데이터 처리: **Iteration 노드** 사용
```
Code(배열 생성) → Iteration {
    LLM(각 항목 처리)
} → Template(결과 취합)
```

### LLM 응답을 JSON으로 받고 싶어요

LLM 노드 → **Output Schema** 탭에서 JSON 구조 정의:
```json
{
  "title": "string",
  "summary": "string",
  "keywords": ["string"],
  "sentiment": "positive | negative | neutral"
}
```

자동으로 JSON 파싱 및 개별 변수로 분리됩니다.

### 워크플로우가 특정 조건에서 실패해요

1. **Variable Inspector** 확인: 노드별 입출력 변수 값 확인
2. **Step Run** 활용: 노드를 하나씩 실행해 문제 노드 특정
3. **오류 처리 노드** 추가: If-Else로 오류 상태 처리
4. **타임아웃** 확인: LLM 노드의 경우 `TEXT_GENERATION_TIMEOUT_MS` 환경변수 조정

---

## 지식베이스 (RAG)

### PDF 인덱싱 후 검색이 잘 안 돼요

1. **청킹 방식 변경**: Automatic → Custom (크기 줄이기)
2. **검색 방식 변경**: Semantic → Hybrid Search
3. **Reranking 추가**: 검색 결과 품질 향상
4. **Score Threshold 낮추기**: 0.5 → 0.3 또는 0

### 표(Table)가 포함된 PDF 처리가 잘 안 돼요

PDF의 표는 일반 텍스트 추출로 처리가 어렵습니다.
- **해결 방법 1**: 표를 CSV로 별도 업로드
- **해결 방법 2**: 표 내용을 텍스트로 변환 후 업로드
- **해결 방법 3**: OCR 전처리 후 업로드

### 지식베이스 내용이 오래됐어요. 자동 갱신 가능한가요?

- **재업로드**: 문서 삭제 후 새 버전 업로드
- **동기화 설정**: URL 소스의 경우 자동 동기화 설정 가능
- **API 활용**: 주기적으로 Knowledge API로 문서 업데이트

---

## API 연동

### API 응답이 너무 느려요

1. **스트리밍 모드 사용**: `response_mode: "streaming"` 으로 첫 응답 체감 속도 향상
2. **더 빠른 모델 사용**: GPT-4o-mini, Gemini-flash 등
3. **컨텍스트 크기 줄이기**: Max Tokens, RAG Top-K 감소

### 파일을 API로 전송하는 방법

```python
# 1. 파일 먼저 업로드해서 file_id 획득
file_response = requests.post(
    f"{base_url}/files/upload",
    headers={"Authorization": f"Bearer {api_key}"},
    files={"file": open("document.pdf", "rb")},
    data={"user": "user-123"}
)
file_id = file_response.json()["id"]

# 2. chat-messages에 file_id 포함해서 전송
payload = {
    "query": "이 문서 요약해줘",
    "files": [{"type": "document", "transfer_method": "local_file", "upload_file_id": file_id}],
    "user": "user-123",
    "response_mode": "blocking"
}
```

### SSE 스트리밍을 Next.js/React에서 어떻게 처리하나요?

```typescript
async function streamChat(query: string): Promise<void> {
  const response = await fetch('/api/dify/chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ query })
  });

  const reader = response.body?.getReader();
  const decoder = new TextDecoder();

  while (reader) {
    const { done, value } = await reader.read();
    if (done) break;

    const chunk = decoder.decode(value);
    const lines = chunk.split('\n').filter(line => line.startsWith('data: '));

    for (const line of lines) {
      const data = JSON.parse(line.slice(6));
      if (data.event === 'message') {
        setAnswer(prev => prev + data.answer);
      }
    }
  }
}
```

---

## 플러그인

### 내가 만든 플러그인을 팀원들과 공유하려면?

1. **로컬 패키지 방식**: `dify plugin package` → `.difypkg` 파일 공유
2. **GitHub 방식**: GitHub 저장소에 올린 후 URL로 팀원들이 설치
3. **Marketplace 등록**: 공개 배포 원할 경우

### 플러그인에서 외부 API를 호출하려면?

```python
import requests  # 플러그인에서는 외부 라이브러리 사용 가능

class MyTool(Tool):
    def _invoke(self, tool_parameters):
        api_key = self.runtime.credentials.get("api_key")
        response = requests.get(
            "https://api.example.com/data",
            headers={"Authorization": f"Bearer {api_key}"}
        )
        yield self.create_json_message(response.json())
```

**주의**: 워크플로우의 Code 노드와 달리, 플러그인에서는 외부 라이브러리와 네트워크 호출이 가능합니다.

---

## 보안

### API Key를 안전하게 관리하는 방법은?

1. API Key를 코드에 하드코딩하지 말 것
2. `.env` 파일에 저장하고 `.gitignore`에 추가
3. 환경변수로 주입: `os.environ.get("DIFY_API_KEY")`
4. 시크릿 관리 서비스 사용 (AWS Secrets Manager, Vault 등)

### 특정 IP만 API 접근을 허용하려면?

Nginx 설정에서 IP 기반 접근 제어:
```nginx
location /v1/ {
    allow 192.168.1.0/24;
    allow 10.0.0.0/8;
    deny all;
    proxy_pass http://api:5001;
}
```

### 데이터가 외부로 전송되나요? (셀프호스팅)

셀프호스팅 시 Dify 서버로는 전송되지 않습니다.
단, 설정한 LLM 제공자(OpenAI, Anthropic 등)에는 프롬프트와 문서 내용이 전송됩니다.
완전한 데이터 격리가 필요하면 Ollama 등 로컬 모델 사용을 권장합니다.
