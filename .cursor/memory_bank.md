# Dify 지식베이스 Memory Bank

## 프로젝트 개요
- **목적**: Dify 플랫폼에 관한 모든 질문에 정확히 답하는 Cursor 지식베이스
- **생성일**: 2026-03-06
- **공식 문서**: https://docs.dify.ai

## 프로젝트 구조 현황
```
dify-knowledge/
├── .cursor/
│   ├── rules/
│   │   ├── dify-core.md          ✅ alwaysApply - 핵심 개념 + 용어집
│   │   ├── dify-api.mdc          ✅ REST API 가이드
│   │   ├── dify-workflow.mdc     ✅ 워크플로우/Chatflow 가이드
│   │   ├── dify-selfhost.mdc     ✅ 셀프호스팅 운영 가이드
│   │   └── dify-plugin.mdc       ✅ 플러그인 개발 가이드
│   ├── mcp.json                  ✅ filesystem MCP 서버 (docs/ 폴더)
│   └── memory_bank.md            ✅ 현재 파일
├── docs/
│   ├── concepts/
│   │   ├── overview.md           ✅ Dify 전체 개요
│   │   ├── workflow-nodes.md     ✅ 노드 레퍼런스
│   │   └── rag-pipeline.md       ✅ RAG 파이프라인
│   ├── api/
│   │   ├── chat-api.md           ✅ Chat/Chatflow API
│   │   ├── workflow-api.md       ✅ Workflow 실행 API
│   │   └── knowledge-api.md      ✅ 지식베이스 API
│   ├── self-host/
│   │   ├── docker-setup.md       ✅ Docker 설치 가이드
│   │   └── troubleshooting.md    ✅ 트러블슈팅
│   └── faq.md                    ✅ 자주 묻는 질문
└── README.md                     ✅ 사용 방법 안내
```

## 주요 변경 이력
- 2026-03-06: 초기 프로젝트 구성 완료 (전체 17개 파일 생성)

## 사용 방법 요약
1. Cursor에서 이 폴더 열기 → rules 자동 적용
2. Cursor Chat → @Docs → "Add new doc" → https://docs.dify.ai 등록 (권장)
3. Cursor 재시작 시 MCP filesystem 서버 자동 활성화
