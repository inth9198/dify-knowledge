# Dify 워크플로우 노드 완전 레퍼런스

> 공식 문서: https://docs.dify.ai/use-dify/nodes

## 노드 카테고리 및 목록

```
Dify 노드 (18종)
├── 입출력 노드
│   ├── Start          - 워크플로우 진입점
│   ├── End            - 워크플로우 종료 (Workflow 전용)
│   └── Answer         - 사용자 응답 (Chatflow 전용)
│
├── AI 처리 노드
│   ├── LLM            - 언어 모델 호출
│   └── Agent          - 자율 에이전트
│
├── 데이터 처리 노드
│   ├── Code           - Python/JS 코드 실행
│   ├── Template       - Jinja2 텍스트 변환
│   ├── Parameter Extractor  - 자연어 → 구조화 데이터
│   ├── Variable Aggregator  - 변수 통합
│   └── Knowledge Retrieval  - RAG 검색
│
├── 흐름 제어 노드
│   ├── If-Else        - 조건 분기
│   ├── Question Classifier  - LLM 기반 분류/라우팅
│   ├── Iteration      - 배열 순회
│   └── Loop           - 조건 반복
│
├── 외부 연동 노드
│   └── HTTP Request   - REST API 호출
│
└── 트리거 노드 (Workflow 전용)
    ├── Schedule Trigger   - 주기적 실행
    ├── Webhook Trigger    - HTTP 이벤트
    ├── Plugin Trigger     - 플러그인 이벤트
    └── Human Input        - 사람 개입
```

---

## 노드별 상세 설명

### Start 노드
- **역할**: 워크플로우의 시작점. 입력 변수를 정의합니다.
- **설정 항목**:
  - Input Variables: 외부에서 받을 변수 이름, 타입, 필수 여부
  - 지원 타입: `string`, `number`, `select`, `paragraph`, `file`, `file-list`
- **출력**: 정의한 입력 변수들
- **Chatflow에서**: `sys.query` (사용자 입력)가 자동으로 사용 가능

---

### End 노드 (Workflow 전용)
- **역할**: 워크플로우 종료 및 최종 출력 반환
- **설정 항목**:
  - Output Variables: 반환할 변수 선택 (이전 노드의 출력 변수)
- **주의**: Chatflow에서는 Answer 노드 사용

---

### Answer 노드 (Chatflow 전용)
- **역할**: 사용자에게 응답 반환 (스트리밍 지원)
- **설정 항목**:
  - Answer: 응답 내용 (변수 참조 가능: `{{node.variable}}`)
- **특징**: 워크플로우 중간에 여러 번 배치해 단계적 응답 가능

---

### LLM 노드
- **역할**: 선택한 언어 모델을 호출해 텍스트 생성
- **설정 항목**:

| 항목 | 설명 |
|------|------|
| Model | 사용할 LLM (드롭다운에서 선택) |
| System Prompt | 시스템 지시사항 (변수 참조 가능) |
| User Prompt | 사용자 메시지 템플릿 |
| CONTEXT | 지식베이스 검색 결과 주입 슬롯 |
| VISION | 이미지 입력 활성화 (멀티모달) |
| Memory | 이전 대화 포함 여부 (Chatflow) |
| Output Schema | 출력을 JSON으로 파싱 |
| Temperature | 0.0~2.0 (낮을수록 일관적) |
| Max Tokens | 최대 출력 토큰 |

- **출력 변수**: `text` (string), 또는 Output Schema 정의 시 각 필드별 변수

---

### Agent 노드
- **역할**: LLM이 자율적으로 도구를 선택하고 목표를 달성할 때까지 반복 실행
- **설정 항목**:

| 항목 | 설명 |
|------|------|
| Agent Strategy | Function Calling / ReAct / Custom |
| LLM | 에이전트가 사용할 모델 |
| Tools | 사용 가능한 도구 목록 |
| Instructions | 에이전트 역할/지시사항 |
| Max Iterations | 최대 실행 횟수 (1~10) |
| Output Variables | 최종 출력 구조 |

- **도구 유형**: 내장 도구 (구글 검색, Wikipedia 등), 워크플로우 도구, 플러그인 도구

---

### Knowledge Retrieval 노드
- **역할**: 사전 구축된 지식베이스에서 관련 문서 청크 검색
- **설정 항목**:

| 항목 | 설명 |
|------|------|
| Knowledge | 검색할 지식베이스 (복수 선택 가능) |
| Query Variable | 검색어로 사용할 변수 |
| Retrieval Mode | Semantic / Full-text / Hybrid |
| Top-K | 반환할 최대 청크 수 |
| Score Threshold | 최소 유사도 (0~1) |
| Reranking | Rerank 모델 사용 여부 |
| MultiQuery | 쿼리 다양화로 검색 품질 향상 |

- **출력 변수**: `result` (array[object])
  ```json
  [
    {
      "content": "청크 텍스트",
      "score": 0.87,
      "title": "문서 제목",
      "document_name": "파일명.pdf"
    }
  ]
  ```

---

### Code 노드
- **역할**: Python 또는 JavaScript 코드를 샌드박스 환경에서 실행
- **지원 언어**: Python 3.x, JavaScript (Node.js)
- **사용 가능한 라이브러리**: json, re, datetime, math, hashlib, base64, urllib (내장만 가능)
- **제한사항**: 네트워크 호출 불가, 외부 라이브러리 불가, 파일 시스템 접근 제한

```python
# Python 예시
def main(text: str, number: int) -> dict:
    # 반환값은 반드시 dict
    words = text.split()
    return {
        "word_count": len(words),
        "result": f"총 {len(words)}개 단어, 입력 숫자: {number}"
    }
```

```javascript
// JavaScript 예시
async function main({text, number}) {
    // 반환값은 object
    const words = text.split(' ');
    return {
        word_count: words.length,
        result: `총 ${words.length}개 단어`
    };
}
```

---

### Template 노드
- **역할**: Jinja2 문법으로 여러 변수를 조합해 텍스트 생성
- **문법**:
  ```jinja2
  {{variable}}                    변수 삽입
  {% if condition %}...{% endif %} 조건
  {% for item in list %}          반복
      - {{ item }}
  {% endfor %}
  {{ text | upper }}              필터 (대문자 변환)
  {{ number | round(2) }}         소수점 반올림
  ```

---

### Parameter Extractor 노드
- **역할**: LLM을 사용해 자연어 텍스트에서 구조화된 파라미터 추출
- **설정**: 추출할 파라미터 이름, 타입, 설명을 정의하면 LLM이 자동 추출
- **활용 예**: "서울에서 부산까지 내일 오전 9시 기차 예약해줘"
  → `{출발지: "서울", 도착지: "부산", 날짜: "내일", 시간: "09:00"}`

---

### Variable Aggregator 노드
- **역할**: If-Else 등 여러 분기에서 나온 변수를 하나로 통합
- **설정**: 통합할 변수들의 경로 지정
- **활용**: 분기 처리 후 하나의 변수로 다음 노드에 전달

---

### If-Else 노드
- **역할**: 조건에 따라 실행 경로 분기
- **조건 연산자**:

| 연산자 | 적용 타입 |
|--------|-----------|
| contains / does not contain | string |
| starts with / ends with | string |
| is / is not | string, number, boolean |
| is empty / is not empty | string, array |
| > / < / >= / <= | number |
| in / not in | array |

- **논리 연산**: AND (모두 충족), OR (하나라도 충족)
- **분기 구조**: IF → ELIF (추가 가능) → ELSE

---

### Question Classifier 노드
- **역할**: LLM을 사용해 사용자 질문을 분류하고 분기 경로 결정
- **설정**: 분류 클래스 목록과 각 클래스 설명 입력
- **활용**: 질문 유형에 따라 다른 RAG/에이전트로 라우팅

---

### HTTP Request 노드
- **역할**: 외부 REST API 호출
- **지원 메서드**: GET, POST, PUT, DELETE, PATCH, HEAD
- **설정 항목**: URL, Headers, Query Params, Body, Auth, Timeout
- **출력 변수**:
  - `body`: 응답 body (JSON은 자동 파싱)
  - `status_code`: HTTP 상태 코드 (number)
  - `headers`: 응답 헤더 (object)

---

### Iteration 노드
- **역할**: 배열의 각 항목에 대해 내부 노드들을 반복 실행
- **설정**:
  - Input: array 타입 변수
  - Item Variable: 각 항목을 가리키는 변수명
  - Parallel Mode: 병렬 실행 여부 (최대 10개 동시)
  - Error Response: Continue on Error / Stop on Error
- **출력**: array (각 항목의 처리 결과)

---

### Loop 노드
- **역할**: 종료 조건이 충족될 때까지 내부 노드들을 반복 실행
- **설정**:
  - Break Condition: 종료 조건 (If-Else와 동일 방식)
  - Max Iterations: 최대 반복 횟수 (무한 루프 방지)
- **활용**: 점진적 개선, 자기 비평(self-critique) 패턴

---

### Schedule Trigger / Webhook Trigger
- **Schedule**: 크론 표현식으로 주기적 자동 실행
  ```
  0 9 * * 1-5    # 평일 오전 9시
  */30 * * * *   # 30분마다
  0 0 1 * *      # 매월 1일 자정
  ```
- **Webhook**: HTTP POST 수신 시 자동 실행
  - 고유 Webhook URL 발급
  - Request Body를 변수로 파싱

---

## 노드 연결 규칙

- 하나의 노드 출력 → 여러 노드 입력 가능 (팬아웃)
- 여러 노드 출력 → 하나의 노드 입력은 **Variable Aggregator** 사용
- 순환 참조(Cycle) 불가 (DAG 구조 강제)
- 연결되지 않은 노드는 실행되지 않음
