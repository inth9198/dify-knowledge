# Dify 플랫폼 전체 개요

> 공식 문서: https://docs.dify.ai/use-dify/getting-started

## Dify란?

**Dify**("Do it for you")는 **LLM 기반 AI 애플리케이션을 빠르게 구축하고 운영하기 위한 오픈소스 플랫폼**입니다.

- **GitHub**: https://github.com/langgenius/dify (⭐ 131,000+)
- **라이선스**: Apache 2.0
- **언어 구성**: TypeScript 53% (프론트엔드) + Python 41% (백엔드)
- **배포 방식**: 클라우드(dify.ai) 또는 셀프호스팅(Docker Compose)

---

## 핵심 가치 제안

| 대상 | 제공 가치 |
|------|-----------|
| 비개발자/기획자 | 코딩 없이 비주얼 UI로 AI 앱 구성 |
| 개발자 | REST API로 완전 제어, 셀프호스팅 가능 |
| 기업 | 프로덕션 레디, 로그/모니터링/버전 관리 내장 |

---

## 5대 핵심 기능

### 1. Workflow / Chatflow
비주얼 캔버스에서 LLM 노드, 조건 분기, API 호출 등을 연결해 AI 파이프라인 구성.
- **Workflow**: 단방향 실행 (문서 처리, 배치 자동화)
- **Chatflow**: 대화형 실행 (멀티스텝 챗봇)

### 2. RAG Pipeline
문서 → 청크 분할 → 임베딩 → 벡터 DB 저장 → 검색의 전체 파이프라인을 UI로 관리.
- 지원 형식: PDF, DOCX, TXT, MD, HTML, XLSX, CSV
- 검색: Semantic / Full-text / Hybrid

### 3. Agent Capabilities
LLM이 자율적으로 도구를 선택하고 실행.
- 내장 도구: 50+개 (검색, 계산, API 연동 등)
- 전략: Function Calling, ReAct, 커스텀

### 4. Prompt IDE
- 프롬프트 버전 관리
- 여러 LLM 모델 동시 비교 테스트
- 변수 기반 프롬프트 템플릿

### 5. LLMOps
- 실행 로그 및 어노테이션
- 모델 성능 모니터링
- Langfuse / LangSmith 통합

---

## 앱 유형

```
Dify App Types
├── Chatbot          - 단순 대화 (RAG 포함 가능)
├── Workflow         - 단방향 자동화 파이프라인
├── Chatflow         - 대화형 워크플로우
├── Agent            - 자율적 도구 사용 에이전트
└── Text Generator   - 단일 입력 → 텍스트 생성
```

---

## 기술 스택

### 백엔드
- **API 서버**: Python / Flask
- **작업 큐**: Celery + Redis
- **데이터베이스**: PostgreSQL
- **벡터 DB**: Weaviate (기본), Pinecone, Qdrant, Chroma, Milvus 등 선택 가능
- **캐시**: Redis

### 프론트엔드
- **프레임워크**: Next.js (React)
- **언어**: TypeScript

### 인프라
- **컨테이너**: Docker Compose
- **웹 서버**: Nginx (리버스 프록시)
- **샌드박스**: 격리된 코드 실행 환경

---

## 모델 지원

### 지원 LLM 제공자 (100+)
| 제공자 | 주요 모델 |
|--------|-----------|
| OpenAI | GPT-4o, GPT-4, GPT-3.5-turbo |
| Anthropic | Claude-3.5-sonnet, Claude-3-opus |
| Google | Gemini-1.5-pro, Gemini-1.5-flash |
| Mistral | mistral-large, mistral-medium |
| Meta | Llama-3.1-70B, Llama-3.1-8B |
| Azure OpenAI | (OpenAI 호환) |
| 로컬 (Ollama) | 모든 Ollama 지원 모델 |
| HyperCLOVA X | CLOVA Studio |

### 모델 역할 유형
- **LLM**: 텍스트 생성 (채팅/완성)
- **Embedding**: 텍스트 → 벡터 (RAG용)
- **Reranking**: 검색 결과 재정렬
- **Speech-to-Text**: 음성 → 텍스트
- **Text-to-Speech**: 텍스트 → 음성
- **Image Generation**: 이미지 생성

---

## 배포 옵션

### 클라우드 (dify.ai)
- 무료 플랜: 200 메시지/월
- 프로 플랜: $59/월 (무제한 앱, 500만 메시지)
- 엔터프라이즈: 온프레미스, SSO, 감사 로그

### 셀프호스팅 (Docker Compose)
```bash
git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env
docker compose up -d
```
- 완전한 데이터 소유권
- 커스텀 모델 통합 용이
- 내부 네트워크 격리 가능

---

## 시작하기 (30분 퀵스타트)

1. **dify.ai 가입** 또는 **Docker로 셀프호스팅**
2. **Workspace 설정**: LLM API 키 등록 (Settings → Model Provider)
3. **첫 앱 만들기**: Create App → Chatbot 또는 Workflow 선택
4. **지식베이스 연결** (선택): Knowledge → Create Knowledge → 문서 업로드
5. **API 배포**: 앱 → API Access → API Key 발급 후 연동

---

## 관련 리소스

- 공식 문서: https://docs.dify.ai
- GitHub: https://github.com/langgenius/dify
- Discord: https://discord.gg/FngNHpbcY7
- 플러그인 Marketplace: https://marketplace.dify.ai
- 튜토리얼 영상: https://www.youtube.com/@dify-ai
- API 레퍼런스: https://docs.dify.ai/api-reference
