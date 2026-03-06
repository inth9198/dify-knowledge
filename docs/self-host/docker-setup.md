# Dify Docker Compose 설치 가이드

> 공식 문서: https://docs.dify.ai/self-host/quick-start

## 시스템 요구사항

| 항목 | 최소 | 권장 |
|------|------|------|
| CPU | 2코어 | 4코어 이상 |
| RAM | 4GB | 8GB 이상 |
| 디스크 | 20GB | 50GB 이상 |
| OS | Linux, macOS, Windows (WSL2) | Ubuntu 22.04 LTS |
| Docker | 20.10.0+ | 최신 버전 |
| Docker Compose | 2.0.0+ | 최신 버전 |

---

## 설치 단계

### 1. 저장소 클론

```bash
git clone https://github.com/langgenius/dify.git
cd dify/docker
```

### 2. 환경변수 설정

```bash
cp .env.example .env
```

**필수 변경 항목**:

```env
# 1. 암호화 키 생성 및 설정 (필수!)
SECRET_KEY=$(openssl rand -base64 42)
# .env 파일에서 SECRET_KEY= 에 위 값 붙여넣기

# 2. 외부 접근 시 실제 URL로 변경
APP_WEB_URL=http://your-domain.com
APP_API_URL=http://your-domain.com
CONSOLE_WEB_URL=http://your-domain.com
CONSOLE_API_URL=http://your-domain.com
SERVICE_API_URL=http://your-domain.com
```

### 3. 실행

```bash
docker compose up -d
```

**서비스 목록 확인**:
```bash
docker compose ps
```

모든 서비스가 `Up` 상태여야 합니다:
```
NAME                     STATUS
docker-api-1             Up
docker-worker-1          Up
docker-web-1             Up
docker-db-1              Up
docker-redis-1           Up
docker-nginx-1           Up
docker-sandbox-1         Up
docker-weaviate-1        Up
docker-plugin_daemon-1   Up
docker-ssrf_proxy-1      Up
```

### 4. 초기 관리자 계정 설정

브라우저에서 `http://localhost` 접속 → 관리자 계정 생성

---

## 주요 환경변수 전체 목록

### 기본 설정
```env
# 암호화 키 (변경 후 절대 분실 금지)
SECRET_KEY=your-very-secure-secret-key

# 앱 URL 설정 (실제 접속 도메인으로 설정)
APP_WEB_URL=http://localhost
APP_API_URL=http://localhost
CONSOLE_WEB_URL=http://localhost
CONSOLE_API_URL=http://localhost
SERVICE_API_URL=http://localhost
```

### 데이터베이스
```env
# 내장 PostgreSQL (기본값, 변경 불필요)
DB_USERNAME=postgres
DB_PASSWORD=difyai123456
DB_HOST=db
DB_PORT=5432
DB_DATABASE=dify

# 외부 PostgreSQL 사용 시
# DB_HOST=your-postgres-host
# DB_PORT=5432
```

### Redis
```env
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_USERNAME=
REDIS_PASSWORD=difyai123456
REDIS_USE_SSL=false
```

### 파일 저장소
```env
# 로컬 저장소 (기본)
STORAGE_TYPE=local
STORAGE_LOCAL_PATH=storage

# AWS S3
STORAGE_TYPE=s3
S3_ENDPOINT=https://s3.amazonaws.com
S3_BUCKET_NAME=my-dify-bucket
S3_ACCESS_KEY=AKIAXXXXXXXX
S3_SECRET_KEY=xxxxxxxxxxxxxxxx
S3_REGION=ap-northeast-2    # 서울 리전

# Azure Blob Storage
STORAGE_TYPE=azure-blob
AZURE_BLOB_ACCOUNT_NAME=myaccount
AZURE_BLOB_ACCOUNT_KEY=xxxxxxxx
AZURE_BLOB_CONTAINER_NAME=dify

# Google Cloud Storage
STORAGE_TYPE=google-storage
GOOGLE_STORAGE_BUCKET_NAME=my-bucket
GOOGLE_STORAGE_SERVICE_ACCOUNT_JSON_BASE64=xxxx
```

### 벡터 데이터베이스
```env
# Weaviate (기본, 내장)
VECTOR_STORE=weaviate
WEAVIATE_ENDPOINT=http://weaviate:8080
WEAVIATE_API_KEY=

# Qdrant
VECTOR_STORE=qdrant
QDRANT_URL=http://qdrant:6333
QDRANT_API_KEY=your-api-key

# Pinecone
VECTOR_STORE=pinecone
PINECONE_API_KEY=pc-xxxxxxxx
PINECONE_ENVIRONMENT=us-east-1-aws

# Milvus
VECTOR_STORE=milvus
MILVUS_URI=http://milvus:19530
MILVUS_TOKEN=

# pgvector (PostgreSQL)
VECTOR_STORE=pgvector
PGVECTOR_HOST=pgvector
PGVECTOR_PORT=5432
PGVECTOR_DATABASE=dify
PGVECTOR_USER=postgres
PGVECTOR_PASSWORD=difyai123456
```

### 업로드 제한
```env
UPLOAD_FILE_SIZE_LIMIT=15           # 단일 파일 최대 크기 (MB)
UPLOAD_FILE_BATCH_LIMIT=5           # 동시 업로드 최대 파일 수
UPLOAD_IMAGE_FILE_SIZE_LIMIT=10     # 이미지 최대 크기 (MB)
NGINX_CLIENT_MAX_BODY_SIZE=15m      # Nginx body 크기 제한 (항상 함께 조정)
```

### 포트 설정
```env
EXPOSE_NGINX_PORT=80
EXPOSE_NGINX_SSL_PORT=443
DIFY_PORT=5001                      # API 내부 포트
```

### 워크플로우 제한
```env
MAX_TREE_DEPTH=50                   # 최대 노드 깊이
TEXT_GENERATION_TIMEOUT_MS=24000    # LLM 노드 타임아웃 (ms)
WORKFLOW_MAX_EXECUTION_STEPS=500    # 최대 실행 단계 수
WORKFLOW_MAX_EXECUTION_TIME=1200    # 최대 실행 시간 (초)
```

### 이메일 설정 (비밀번호 재설정, 초대 이메일)
```env
MAIL_TYPE=smtp
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_USE_TLS=true
MAIL_DEFAULT_SEND_FROM=your@gmail.com
```

### 플러그인
```env
# 플러그인 서명 검증 비활성화 (비공식 플러그인 허용)
FORCE_VERIFYING_SIGNATURE=false

# 플러그인 데몬 주소
PLUGIN_DAEMON_URL=http://plugin_daemon:5002
```

---

## HTTPS 설정 (SSL/TLS)

### Nginx + Let's Encrypt (Certbot)

```bash
# Certbot으로 인증서 발급
certbot certonly --standalone -d your-domain.com

# .env 설정
EXPOSE_NGINX_PORT=80
EXPOSE_NGINX_SSL_PORT=443

# nginx SSL 설정 파일 추가 (docker/nginx/conf.d/https.conf)
```

### Nginx Proxy Manager 사용 권장 (더 간편)

---

## 업데이트

```bash
cd dify/docker

# 최신 코드 가져오기
git pull origin main

# 새 이미지 다운로드 및 재시작
docker compose pull
docker compose up -d --remove-orphans

# 완료 확인
docker compose ps
```

---

## 백업 & 복원

### 백업
```bash
# 데이터베이스 백업
docker exec docker-db-1 pg_dump -U postgres dify > backup_$(date +%Y%m%d).sql

# 파일 저장소 백업 (로컬 스토리지)
tar -czf storage_backup_$(date +%Y%m%d).tar.gz ./volumes/app/storage

# 전체 volumes 백업
tar -czf volumes_backup_$(date +%Y%m%d).tar.gz ./volumes
```

### 복원
```bash
# 서비스 중지
docker compose down

# DB 복원
docker compose up -d db
docker exec -i docker-db-1 psql -U postgres dify < backup_20240101.sql

# 파일 복원
tar -xzf storage_backup_20240101.tar.gz -C ./

# 전체 서비스 재시작
docker compose up -d
```

---

## 모니터링

```bash
# 전체 컨테이너 상태
docker compose ps

# 리소스 사용량 모니터링
docker stats

# 로그 확인
docker compose logs api -f --tail=100    # API 서버
docker compose logs worker -f            # Celery 워커
docker compose logs nginx -f             # Nginx
docker compose logs db -f               # PostgreSQL

# 특정 시간 이후 로그
docker compose logs api --since="2024-01-01T09:00:00"
```
