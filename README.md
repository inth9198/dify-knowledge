# Dify 지식베이스 (Cursor 프로젝트)

**Dify에 관한 모든 질문에 답하는 Cursor 지식베이스 프로젝트입니다.**

Cursor AI가 Dify 플랫폼에 대해 정확하고 상세한 답변을 제공할 수 있도록
3가지 레이어(Cursor Rules, 로컬 문서, MCP 서버)를 조합했습니다.

---

## 즉시 사용 방법

이 폴더를 Cursor에서 열기만 하면 됩니다.

```bash
# Cursor에서 열기
cursor /path/to/dify-knowledge
```

자동으로 적용되는 것:
- `.cursor/rules/dify-core.md` — 핵심 개념이 항상 AI 컨텍스트에 포함
- 도메인별 규칙 4개 — 관련 질문에 자동으로 활성화
- MCP 서버 — `docs/` 폴더를 AI가 직접 검색 가능

---

## 1단계 (권장): `@Docs`에 공식 문서 등록

Dify 공식 문서를 Cursor에 인덱싱하면 **항상 최신 내용**으로 답변할 수 있습니다.

### 등록 방법

1. Cursor Chat(`Cmd+L`)을 열고 `@Docs` 입력
2. **"Add new doc"** 선택
3. 다음 URL 입력:
   ```
   https://docs.dify.ai
   ```
4. 인덱싱 완료 대기 (수 분 소요)

### 사용 방법

Chat에서 `@Dify Docs`를 입력하면 공식 문서를 컨텍스트로 불러옵니다.

```
@Dify Docs Chatflow에서 대화 변수를 사용하는 방법은?
```

---

## 2단계 (선택): MCP 서버 활성화

로컬 `docs/` 폴더를 AI가 직접 파일 검색할 수 있도록 MCP 서버를 활성화합니다.

Cursor 재시작 시 `.cursor/mcp.json`이 자동으로 로드됩니다.

### 사전 요구사항

```bash
node --version  # Node.js 18+ 필요
```

### MCP 서버 추가 설정 (선택)

웹 검색 기능을 추가하려면 `.cursor/mcp.json`에 추가:

```json
{
  "mcpServers": {
    "dify-docs": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./docs"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "YOUR_BRAVE_API_KEY"
      }
    }
  }
}
```

Brave Search API Key: https://api.search.brave.com/

---

## 질문 유형별 사용 방법

| 질문 유형 | 사용 방법 | 예시 |
|-----------|-----------|------|
| 일반 개념 | 그냥 채팅 (rules 자동 적용) | "Dify의 RAG 파이프라인 설명해줘" |
| 최신 문서 참조 | `@Dify Docs` 입력 | "@Dify Docs 최신 MCP 서버 기능은?" |
| 특정 파일 참조 | `@파일경로` 입력 | "@docs/api/chat-api.md Python 예제 보여줘" |
| API 코드 | 자동 (dify-api 규칙 활성화) | "Chat API 스트리밍 코드 작성해줘" |
| 워크플로우 구성 | 자동 (dify-workflow 규칙 활성화) | "RAG 워크플로우 구성 방법은?" |
| 셀프호스팅 문제 | 자동 (dify-selfhost 규칙 활성화) | "401 오류 해결 방법은?" |
| 플러그인 개발 | 자동 (dify-plugin 규칙 활성화) | "Tool 플러그인 manifest.yaml 작성 방법은?" |

---

## 프로젝트 구조

```
dify-knowledge/
├── .cursor/
│   ├── rules/
│   │   ├── dify-core.md          # 항상 적용 - 핵심 개념, 용어집, 노드 목록
│   │   ├── dify-api.mdc          # REST API, SSE 스트리밍, Python/curl 예제
│   │   ├── dify-workflow.mdc     # 워크플로우/Chatflow, 노드 설정, 패턴
│   │   ├── dify-selfhost.mdc     # Docker 설치, 환경변수, 운영 관리
│   │   └── dify-plugin.mdc       # 플러그인 개발, manifest.yaml, SDK
│   ├── mcp.json                  # filesystem MCP 서버 설정
│   └── memory_bank.md            # 프로젝트 상태 메모
│
├── docs/
│   ├── concepts/
│   │   ├── overview.md           # Dify 플랫폼 전체 개요
│   │   ├── workflow-nodes.md     # 18개 노드 완전 레퍼런스
│   │   └── rag-pipeline.md       # RAG 파이프라인 구성 가이드
│   ├── api/
│   │   ├── chat-api.md           # Chat/Chatflow API + Python 클라이언트
│   │   ├── workflow-api.md       # Workflow 실행 API + Python 클라이언트
│   │   └── knowledge-api.md      # 지식베이스 CRUD API + Python 클라이언트
│   ├── self-host/
│   │   ├── docker-setup.md       # Docker Compose 설치, 환경변수 전체 목록
│   │   └── troubleshooting.md    # 자주 발생하는 오류 및 해결법
│   └── faq.md                    # 자주 묻는 질문 모음
│
└── README.md                     # 이 파일
```

---

## 커버하는 주요 토픽

### 개념
- Dify 플랫폼 개요 및 기능
- Workflow vs Chatflow 차이
- 워크플로우 노드 18종 상세 설명
- 변수 시스템 (변수 타입, 참조 방법, 환경 변수, 대화 변수)
- RAG 파이프라인 (청킹 전략, 검색 방식, 최적화)
- 지원 LLM 모델 목록 (100+)

### API 개발
- Chat / Chatflow / Workflow / Knowledge API
- SSE 스트리밍 처리
- 파일 업로드 및 첨부
- 완전한 Python 클라이언트 구현
- curl 예제

### 셀프호스팅
- Docker Compose 설치 전체 과정
- 환경변수 전체 목록 (DB, Redis, 스토리지, 포트 등)
- 업데이트 방법
- 백업 및 복원
- 관리자 명령어

### 트러블슈팅
- 401 오류, 파일 업로드 오류, 플러그인 오류
- DB 문제, Weaviate 연결 오류
- 오류 코드 대응표

### 플러그인 개발
- CLI 설치 및 프로젝트 초기화
- manifest.yaml 구조
- Tool / Model 플러그인 구현
- 로컬 디버깅

---

## 공식 리소스

| 리소스 | 링크 |
|--------|------|
| 공식 문서 | https://docs.dify.ai |
| GitHub | https://github.com/langgenius/dify |
| API 레퍼런스 | https://docs.dify.ai/api-reference |
| 플러그인 Marketplace | https://marketplace.dify.ai |
| Discord 커뮤니티 | https://discord.gg/FngNHpbcY7 |
