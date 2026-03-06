---
alwaysApply: true
description: Dify 플랫폼 핵심 개념 및 용어집 - 항상 적용
---

# Dify 지식베이스

이 프로젝트는 **Dify**에 관한 모든 질문에 답하기 위한 지식베이스입니다.
공식 문서: https://docs.dify.ai | GitHub: https://github.com/langgenius/dify

---

## Dify란?

**Dify**("Do it for you")는 **AI 애플리케이션 개발을 위한 오픈소스 LLMOps 플랫폼**입니다.
비개발자도 사용 가능한 비주얼 AI 앱 빌더이면서, 개발자가 REST API로 완전 제어할 수 있는 프로덕션급 플랫폼입니다.

- GitHub ⭐ 131,000+
- 언어: TypeScript 53% + Python 41%
- 배포: 클라우드(dify.ai) 또는 셀프호스팅(Docker Compose)

---

## 핵심 기능 5가지

| 기능 | 설명 |
|------|------|
| **Workflow / Chatflow** | 비주얼 캔버스에서 AI 파이프라인 구성. Workflow=단방향 실행, Chatflow=대화형 |
| **RAG Pipeline** | PDF/PPT/웹페이지 등 문서 수집 → 청크 분할 → 임베딩 → 검색 자동화 |
| **Agent** | LLM + Tool을 조합해 자율적으로 목표 달성. Function Calling 또는 ReAct 방식 |
| **Prompt IDE** | 프롬프트 설계, 버전 관리, 모델 성능 비교 |
| **LLMOps** | 실행 로그, 어노테이션, 모니터링(Langfuse/LangSmith 연동) |

---

## 앱 유형 (App Types)

| 유형 | 특징 | 사용 사례 |
|------|------|-----------|
| **Chatbot** | 단순 대화형 앱 | 고객 서비스, Q&A |
| **Workflow** | 단방향 자동화 파이프라인 | 문서 처리, 배치 작업 |
| **Chatflow** | 대화 + 워크플로우 결합 | 복잡한 멀티스텝 챗봇 |
| **Agent** | 도구를 자율적으로 선택·실행 | 리서치, 코딩 어시스턴트 |
| **Text Generator** | 단일 입력 → 텍스트 생성 | 콘텐츠 작성, 요약 |

---

## 워크플로우 노드 15가지

### 입력/출력
- **Start**: 워크플로우 시작점, 입력 변수 정의
- **End**: 워크플로우 종료, 최종 출력 변수 지정
- **Answer**: Chatflow에서 사용자에게 응답 반환 (스트리밍 지원)

### AI/LLM
- **LLM**: 언어 모델 호출 (GPT-4, Claude, Gemini 등 100+ 모델)
- **Agent**: 자율적으로 도구를 선택·실행하는 에이전트 노드

### 데이터 처리
- **Code**: Python 또는 JavaScript 코드 실행 (외부 라이브러리 제한)
- **Template**: Jinja2 문법으로 텍스트 변환/조합
- **Parameter Extractor**: LLM으로 자연어 → 구조화된 파라미터 추출
- **Variable Aggregator**: 여러 브랜치의 변수를 하나로 통합
- **Knowledge Retrieval**: 지식베이스(RAG)에서 관련 문서 검색

### 흐름 제어
- **If-Else**: 조건 분기 (AND/OR 논리 연산자 지원)
- **Question Classifier**: LLM으로 질문을 분류해 라우팅
- **Iteration**: 배열(List)의 각 항목에 대해 내부 노드들을 순회 실행
- **Loop**: 조건 충족 시까지 내부 노드들을 반복 실행 (최대 횟수 설정)

### 외부 연동
- **HTTP Request**: 외부 REST API 호출 (GET/POST/PUT/DELETE)

### 트리거 (Workflow 전용)
- **Schedule Trigger**: 크론 표현식으로 주기적 실행
- **Webhook Trigger**: HTTP POST 수신 시 실행
- **Plugin Trigger**: 플러그인 이벤트로 실행
- **Human Input**: Human-in-the-loop, 실행 중 사람의 입력 요청

---

## 변수 시스템

### 변수 유형
| 유형 | 설명 | 예시 |
|------|------|------|
| `string` | 문자열 | `"Hello"` |
| `number` | 숫자 | `42`, `3.14` |
| `boolean` | 참/거짓 | `true`, `false` |
| `object` | JSON 객체 | `{"key": "value"}` |
| `array[string]` | 문자열 배열 | `["a", "b"]` |
| `array[number]` | 숫자 배열 | `[1, 2, 3]` |
| `array[object]` | 객체 배열 | `[{"id":1}]` |
| `file` | 파일 (이미지, 문서 등) | 업로드된 파일 |

### 변수 참조 방법
- `{{node_id.variable_name}}` — 특정 노드의 출력 변수 참조
- `{{sys.query}}` — 시스템 변수 (사용자 입력)
- `{{sys.conversation_id}}` — 대화 ID
- `{{sys.user_id}}` — 사용자 ID

### 환경 변수 (Environment Variables)
- 워크플로우 설정에서 정의하는 상수값
- API 키, 엔드포인트 URL 등 민감 정보 저장에 사용
- `{{env.변수명}}` 으로 참조

### 대화 변수 (Conversation Variables) - Chatflow 전용
- 대화 세션 동안 유지되는 변수
- Variable Assigner 노드로 값 설정
- `{{conversation.변수명}}` 으로 참조

---

## 지식베이스(Knowledge Base) / RAG

### 문서 수집 방식
- **파일 업로드**: PDF, DOCX, TXT, MD, HTML, XLSX 등
- **URL 크롤링**: 웹페이지 직접 수집
- **Notion 연동**: Notion 페이지 가져오기
- **GitHub 연동**: 저장소 파일 가져오기

### 청킹(Chunking) 전략
| 전략 | 설명 |
|------|------|
| Automatic | Dify가 자동으로 최적 청크 크기 결정 |
| Custom | 최대 토큰 수, 구분자 직접 설정 |
| Q&A | 문서를 Q&A 쌍으로 변환 |
| Hierarchical | 부모-자식 청크 구조로 컨텍스트 보존 |

### 검색 설정 (Retrieval Settings)
| 설정 | 옵션 |
|------|------|
| 검색 유형 | Semantic Search, Full-text Search, Hybrid Search |
| Top-K | 반환할 청크 수 (기본값: 3) |
| Score Threshold | 최소 유사도 점수 (0~1) |
| Reranking | Rerank 모델로 검색 결과 재정렬 |
| MultiQuery | 하나의 질문을 여러 쿼리로 변환해 검색 |

---

## 모델 지원

### 지원 LLM 제공자
OpenAI, Anthropic(Claude), Google(Gemini/PaLM), Mistral, Llama, Azure OpenAI,
Cohere, HuggingFace, 로컬 모델(Ollama), 한국: HyperCLOVA X 등 100+ 모델

### 모델 유형
- **LLM**: 텍스트 생성 (채팅/완성)
- **Embedding**: 텍스트 → 벡터 변환 (RAG에 사용)
- **Reranking**: 검색 결과 재정렬
- **Speech-to-Text**: 음성 → 텍스트
- **Text-to-Speech**: 텍스트 → 음성
- **Image Generation**: DALL-E, Stable Diffusion 등

---

## 플러그인 시스템

### 플러그인 유형
| 유형 | 설명 |
|------|------|
| **Tool** | Agent/워크플로우에서 사용 가능한 도구 (검색, API 호출 등) |
| **Model** | 새로운 LLM 제공자 추가 |
| **Agent Strategy** | 커스텀 에이전트 실행 전략 |
| **Extension** | 외부 서비스 통합 |

### 내장 도구 (50+)
Google Search, DuckDuckGo, Wikipedia, Wolfram Alpha, GitHub, Gmail,
Google Calendar, Slack, Notion, Jira, Arxiv, DALL-E, Stable Diffusion 등

### 플러그인 설치 방법
1. Marketplace에서 설치
2. GitHub URL로 설치
3. 로컬 패키지 파일(.difypkg) 업로드

---

## API 배포 및 통합

### 배포 방식
| 방식 | 설명 |
|------|------|
| **REST API** | 자체 서비스에 통합할 API 엔드포인트 |
| **WebApp** | 내장 채팅/텍스트 생성 UI |
| **Embed** | iframe으로 웹사이트에 임베드 |
| **MCP Server** | Claude Desktop, Cursor 등 MCP 클라이언트와 통합 |

### API 인증
- 앱별 **API Key** (`Authorization: Bearer {api_key}`)
- Workspace Settings에서 발급

---

## 자주 쓰는 관리자 명령어 (셀프호스팅)

```bash
# 관리자 비밀번호 재설정
docker exec -it docker-api-1 flask reset-password

# 이메일로 관리자 계정 조회
docker exec -it docker-api-1 flask list-accounts

# 암호화 키 재설정 (주의: 기존 암호화 데이터 삭제)
docker exec -it docker-api-1 flask reset-encrypt-key-pair

# 로그 확인
docker logs docker-api-1 -f
docker logs docker-worker-1 -f
```

---

## 공식 리소스

| 리소스 | URL |
|--------|-----|
| 공식 문서 | https://docs.dify.ai |
| GitHub | https://github.com/langgenius/dify |
| Discord | https://discord.gg/FngNHpbcY7 |
| API 레퍼런스 | https://docs.dify.ai/api-reference |
| 플러그인 Marketplace | https://marketplace.dify.ai |
| 로컬 docs 폴더 | `@docs/` 폴더 참조 |
