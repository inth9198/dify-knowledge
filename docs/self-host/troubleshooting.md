# Dify 셀프호스팅 트러블슈팅 가이드

> 공식 문서: https://docs.dify.ai/self-host/troubleshooting

## 빠른 진단 체크리스트

문제 발생 시 순서대로 확인:

```bash
# 1. 컨테이너 상태 확인
docker compose ps

# 2. 오류 로그 확인
docker compose logs api --tail=50
docker compose logs worker --tail=50
docker compose logs nginx --tail=20

# 3. 디스크 공간 확인
df -h

# 4. 메모리 사용량 확인
docker stats --no-stream
```

---

## 인증 / 로그인 문제

### 로그인 후 401 Unauthorized 오류

**증상**: 로그인은 되지만 이후 API 호출마다 401 오류

**원인**: `.env`의 URL 환경변수와 실제 접속 URL 불일치

**해결**:
```env
# .env 파일에서 실제 접속 URL로 모두 변경
APP_WEB_URL=http://실제-도메인.com
APP_API_URL=http://실제-도메인.com
CONSOLE_WEB_URL=http://실제-도메인.com
CONSOLE_API_URL=http://실제-도메인.com
SERVICE_API_URL=http://실제-도메인.com
```
```bash
docker compose down && docker compose up -d
```

### 관리자 비밀번호 분실

```bash
docker exec -it docker-api-1 flask reset-password
# 이메일 입력 후 새 비밀번호 설정
```

### 초대 이메일 수신 불가

```env
# .env에 SMTP 설정 추가
MAIL_TYPE=smtp
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your@gmail.com
SMTP_PASSWORD=app-password
SMTP_USE_TLS=true
MAIL_DEFAULT_SEND_FROM=your@gmail.com
```

---

## 파일 업로드 문제

### 413 Request Entity Too Large

**증상**: 파일 업로드 시 413 오류

**원인**: Nginx 또는 API 파일 크기 제한

**해결**:
```env
# .env에서 두 값 모두 변경 (단위 주의: MB vs m)
UPLOAD_FILE_SIZE_LIMIT=50           # MB
NGINX_CLIENT_MAX_BODY_SIZE=50m      # Nginx용 (m 단위)
```
```bash
docker compose restart nginx api
```

### 파일 업로드 후 처리 안 됨

**증상**: 업로드는 됐지만 지식베이스 인덱싱 진행 안 됨

**원인**: Worker(Celery) 프로세스 문제

**해결**:
```bash
docker compose restart worker
docker compose logs worker -f  # 오류 메시지 확인
```

---

## 지식베이스 / RAG 문제

### 임베딩 오류 (embedding model error)

**증상**: 문서 인덱싱 시 임베딩 오류

**원인**: Workspace에 임베딩 모델 미설정

**해결**:
1. Workspace Settings → Model Provider → 임베딩 모델 제공자 설정
2. OpenAI의 경우: `text-embedding-3-small` 설정 권장

### 검색 결과 없음 또는 낮은 품질

**해결 방법**:
1. Score Threshold를 낮추거나 0으로 설정
2. Top-K 값 증가 (3 → 5 또는 10)
3. Hybrid Search로 변경
4. Reranking 모델 추가

### Weaviate 연결 오류

```bash
# Weaviate 상태 확인
curl http://localhost:8080/v1/.well-known/ready

# Weaviate 재시작
docker compose restart weaviate

# 로그 확인
docker compose logs weaviate -f
```

---

## 모델 API 문제

### "Provider not initialized" 오류

**증상**: LLM 호출 시 제공자 미초기화 오류

**해결**: Workspace → Settings → Model Provider에서 API 키 설정

### 모델 API 키 오류 후 키 변경

암호화된 API 키가 저장되어 있으므로 단순 .env 변경으로는 해결 안 됨.

```bash
# 대시보드에서 직접 변경
# Settings → Model Provider → 해당 제공자 → API Key 수정
```

### 암호화 키 오류 (SECRET_KEY 변경 후)

**증상**: 모델 API 키가 모두 무효화됨

**원인**: SECRET_KEY 변경으로 기존 암호화 데이터 복호화 불가

**해결**: 모든 모델 제공자 API 키를 대시보드에서 재입력

---

## 플러그인 문제

### "plugin_unique_identifier is not valid"

**원인**: `manifest.yaml`의 `author` 필드가 GitHub ID와 불일치

**해결**:
```yaml
# manifest.yaml 수정
author: your-actual-github-username  # GitHub 로그인 ID 정확히 입력
```

### 플러그인 서명 검증 오류

```env
# .env에 추가
FORCE_VERIFYING_SIGNATURE=false
```
```bash
docker compose restart api worker
```

### 플러그인 설치 후 동작 안 함

```bash
# plugin_daemon 재시작
docker compose restart plugin_daemon

# 로그 확인
docker compose logs plugin_daemon -f
```

---

## 코드 노드 실행 오류

### sandbox 연결 오류

```bash
docker compose restart sandbox
docker compose logs sandbox -f
```

### Python 코드 오류

**제한사항 확인**:
- 외부 라이브러리 사용 불가 (json, re, math 등 내장만 가능)
- 네트워크 호출 불가 (HTTP Request 노드 사용)
- 실행 시간 제한: 기본 15초

---

## 데이터베이스 문제

### DB 마이그레이션 오류 (업그레이드 후)

```bash
# 마이그레이션 수동 실행
docker exec -it docker-api-1 flask db upgrade

# 상세 오류 로그 확인
docker compose logs api --tail=200
```

### PostgreSQL 접속 불가

```bash
# DB 상태 확인
docker compose ps db

# DB 재시작
docker compose restart db

# DB 직접 접속 (디버깅)
docker exec -it docker-db-1 psql -U postgres dify
```

### 데이터베이스 디스크 풀

```bash
# 데이터베이스 크기 확인
docker exec docker-db-1 psql -U postgres -c "\l+"

# 불필요한 로그 데이터 정리
docker exec docker-db-1 psql -U postgres dify -c "
  DELETE FROM workflow_node_executions 
  WHERE created_at < NOW() - INTERVAL '30 days';
  VACUUM ANALYZE;
"
```

---

## 성능 문제

### API 응답이 느림

**진단**:
```bash
# Worker 프로세스 수 확인
docker compose logs worker --tail=20

# Redis 큐 상태 확인
docker exec -it docker-redis-1 redis-cli info keyspace
```

**해결**: Worker 컨테이너의 replica 수 증가
```yaml
# docker-compose.yaml 수정
worker:
  deploy:
    replicas: 2  # Worker 수 증가
```

### 메모리 부족 (OOM)

```bash
# 현재 메모리 사용량
docker stats --no-stream

# 메모리 제한 설정 (docker-compose.yaml)
api:
  mem_limit: 2g
worker:
  mem_limit: 2g
```

---

## 컨테이너 재구성이 필요한 경우

### 완전 초기화 (주의: 모든 데이터 삭제)
```bash
docker compose down -v   # -v 플래그가 볼륨까지 삭제
docker compose up -d
```

### 특정 서비스만 재구성
```bash
docker compose up -d --force-recreate api worker
```

### 이미지만 갱신
```bash
docker compose pull
docker compose up -d
```

---

## 로그 위치 및 분석

```bash
# 컨테이너별 로그
docker compose logs api        # API 서버 (Python/Flask)
docker compose logs worker     # Celery 워커 (비동기 작업)
docker compose logs web        # Next.js 프론트엔드
docker compose logs nginx      # Nginx 접근 로그
docker compose logs sandbox    # 코드 실행 환경

# 특정 키워드로 필터링
docker compose logs api 2>&1 | grep "ERROR"
docker compose logs worker 2>&1 | grep "Exception"

# 실시간 모니터링 (-f 옵션)
docker compose logs -f api worker
```

---

## 자주 발생하는 오류 코드

| 오류 코드 | 의미 | 해결 방법 |
|-----------|------|-----------|
| `400 invalid_param` | 요청 파라미터 오류 | API 요청 body 확인 |
| `400 app_unavailable` | 앱 비활성화 상태 | 대시보드에서 앱 활성화 |
| `400 provider_not_initialize` | 모델 미설정 | Workspace에서 모델 설정 |
| `400 provider_quota_exceeded` | API 쿼터 초과 | 제공자 API 키 확인/변경 |
| `401` | 인증 실패 | API Key 또는 URL 설정 확인 |
| `403` | 권한 없음 | 앱 권한 또는 팀 권한 확인 |
| `404 app_not_found` | 앱 없음 | API Key가 올바른 앱과 연결됐는지 확인 |
| `413` | 파일 크기 초과 | 업로드 제한 설정 조정 |
| `429` | Rate limit 초과 | 요청 빈도 줄이기 |
| `500` | 서버 내부 오류 | 서버 로그 확인 |
| `503` | 서비스 불가 | 컨테이너 상태 및 의존 서비스 확인 |
