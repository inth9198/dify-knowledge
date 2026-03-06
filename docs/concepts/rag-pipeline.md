# Dify RAG 파이프라인 완전 가이드

> 공식 문서: https://docs.dify.ai/use-dify/knowledge

## RAG 파이프라인이란?

**RAG(Retrieval-Augmented Generation)**는 LLM의 환각(Hallucination)을 줄이고 최신 정보를 제공하기 위해,
질문과 관련된 문서를 검색해 LLM에 컨텍스트로 주입하는 기법입니다.

Dify의 Knowledge Base는 RAG 파이프라인 전체를 UI로 관리합니다.

```
문서 업로드 → 청크 분할 → 임베딩(벡터화) → 벡터 DB 저장
                                                      ↓
사용자 질문 → 질문 임베딩 → 유사도 검색 → 상위 K개 청크 → LLM 생성
```

---

## 지식베이스 생성

### 지원 데이터 소스
| 소스 유형 | 지원 형식/방법 |
|-----------|----------------|
| 파일 업로드 | PDF, DOCX, DOC, TXT, MD, MDX, HTML, HTM, XLSX, XLS, CSV |
| URL 크롤링 | 웹페이지 URL (Firecrawl, Jina Reader 등 연동) |
| Notion | Notion 페이지/데이터베이스 OAuth 연동 |
| GitHub | 저장소 파일 (마크다운, 코드 등) |
| 동기화 | 소스 변경 시 자동 재인덱싱 |

### 파일 크기 제한 (기본값)
- 단일 파일: 15MB
- 배치 업로드: 동시 5개
- 셀프호스팅에서 `.env`로 조정 가능: `UPLOAD_FILE_SIZE_LIMIT`

---

## 청킹(Chunking) 전략

### 1. Automatic (자동)
Dify가 문서 구조를 분석해 최적 청크 크기 자동 결정.
가장 간편하며 대부분의 경우에 적합.

### 2. Custom (수동 설정)
```
최대 청크 크기: 500~4000 토큰 (기본 500)
청크 겹침(Overlap): 50~100 토큰 (컨텍스트 연속성 유지)
구분자: \n\n, \n, ., 공백 등 (우선순위 순서)
```

### 3. Q&A 방식
문서 내용을 LLM이 Q&A 쌍으로 변환해 저장.
- 비용: 청킹 시 LLM 호출 발생
- 장점: 자연어 질문에 대한 검색 정밀도 향상
- 적합: FAQ 문서, 매뉴얼

### 4. Hierarchical (계층적)
부모 청크와 자식 청크로 나눠 저장.
- 자식 청크로 정밀 검색 → 부모 청크로 컨텍스트 반환
- 적합: 긴 문서, 계층 구조가 있는 문서

---

## 인덱싱 설정

### 임베딩 모델 선택
| 제공자 | 추천 모델 | 벡터 차원 |
|--------|-----------|-----------|
| OpenAI | text-embedding-3-small | 1536 |
| OpenAI | text-embedding-3-large | 3072 |
| Google | embedding-001 | 768 |
| Cohere | embed-multilingual-v3 | 1024 |
| 로컬 (Ollama) | nomic-embed-text | 768 |
| 한국어 특화 | klue/roberta-base | 768 |

### 인덱싱 모드
| 모드 | 설명 | 비용 |
|------|------|------|
| High Quality | 임베딩 모델 사용 (semantic search 가능) | 중간 |
| Economical | 키워드 인덱싱만 (full-text search만 가능) | 없음 |

---

## 검색 설정 (Retrieval Settings)

### 검색 유형
| 유형 | 설명 | 권장 상황 |
|------|------|-----------|
| **Semantic Search** | 임베딩 벡터 유사도 기반 | 의미 기반 질문, 자연어 |
| **Full-text Search** | BM25 키워드 매칭 | 정확한 단어/코드 검색 |
| **Hybrid Search** | Semantic + Full-text 결합 | 일반적인 용도 (권장) |

### 핵심 파라미터
| 파라미터 | 설명 | 권장값 |
|----------|------|--------|
| **Top-K** | 반환할 청크 수 | 3~5 (적을수록 정밀, 많을수록 포괄적) |
| **Score Threshold** | 최소 유사도 점수 | 0.5~0.7 (0이면 필터링 없음) |
| **Reranking** | 검색 결과를 Rerank 모델로 재정렬 | 정확도 중요 시 사용 |

### MultiQuery (멀티쿼리)
사용자 질문을 여러 버전으로 변환해 각각 검색 후 통합.
- LLM 추가 호출 발생 (비용 증가)
- 검색 품질 향상
- 복잡한 질문에 효과적

---

## Knowledge Retrieval 노드에서 사용

### 워크플로우에서 RAG 구성

```
[Start] → [Knowledge Retrieval] → [LLM] → [End]
               ↓ result                ↑ CONTEXT에 연결
         (array[object])
```

### LLM 노드의 CONTEXT 섹션
Knowledge Retrieval 노드의 `result` 변수를 LLM의 **CONTEXT** 슬롯에 연결하면
Dify가 자동으로 적절한 형태로 프롬프트에 삽입합니다.

### 수동으로 컨텍스트 삽입 (Template 노드 활용)
```jinja2
다음 참고 문서를 바탕으로 질문에 답하세요:

{% for doc in knowledge_result %}
### 문서 {{ loop.index }}: {{ doc.title }}
{{ doc.content }}

{% endfor %}

질문: {{ sys.query }}
```

---

## 지식베이스 관리 API

### 지식베이스 생성
```bash
curl -X POST https://api.dify.ai/v1/datasets \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"name": "내 지식베이스", "description": "설명"}'
```

### 문서 추가 (텍스트)
```bash
curl -X POST https://api.dify.ai/v1/datasets/{dataset_id}/document/create_by_text \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "문서 제목",
    "text": "문서 내용...",
    "indexing_technique": "high_quality",
    "process_rule": {"mode": "automatic"}
  }'
```

### 문서 추가 (파일)
```bash
curl -X POST https://api.dify.ai/v1/datasets/{dataset_id}/document/create_by_file \
  -H "Authorization: Bearer {DATASET_API_KEY}" \
  -F "file=@document.pdf" \
  -F 'data={"indexing_technique":"high_quality","process_rule":{"mode":"automatic"}}'
```

---

## 성능 최적화 전략

### 검색 품질 향상
1. **Hybrid Search 사용**: Semantic + Full-text 결합
2. **Reranking 모델 추가**: cohere-rerank, bge-reranker 등
3. **MultiQuery 활성화**: 복잡한 질문 처리
4. **Score Threshold 조정**: 노이즈 청크 필터링

### 청크 품질 향상
1. **청크 크기 조정**: 문서 특성에 맞게 (짧은 FAQ는 작게, 긴 보고서는 크게)
2. **Hierarchical 청킹**: 긴 문서의 컨텍스트 보존
3. **Q&A 청킹**: FAQ/매뉴얼에 효과적
4. **문서 전처리**: 표, 이미지 설명 추가

### 비용 최적화
1. **Economical 모드**: 임베딩 불필요 시
2. **작은 임베딩 모델**: text-embedding-3-small (비용 대비 성능 우수)
3. **Score Threshold 활용**: 불필요한 LLM 호출 방지

---

## 외부 지식베이스 연동

Dify 자체 벡터 DB 대신 외부 벡터 DB를 검색 소스로 사용 가능.

지원 외부 지식베이스:
- Pinecone
- Weaviate (외부)
- Qdrant
- Milvus
- pgvector (PostgreSQL)

설정: Workspace → Knowledge → External Knowledge Base → API 설정
