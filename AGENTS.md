# AGENTS.md — 업무 말투 변환기 (BizTalk)

이 문서는 `biztalk_antigravity` 프로젝트를 개발할 때 Antigravity 에이전트가 참고하고 준수해야 하는 프로젝트 개요, 구조, 개발 규칙을 정의합니다.

---

## 1. 프로젝트 개요

- **프로젝트명**: 업무 말투 변환기 (BizTalk)
- **목적**: 사용자가 전달하고 싶은 내용을 편하게 입력하면, 수신 대상에 맞는 적절한 비즈니스 언어로 자동 변환해 주는 웹 서비스 (One Day 프로젝트)
- **핵심 아키텍처**:
  ```text
  Frontend (HTML / CSS / JS) ──▶ Backend (Python FastAPI) ──▶ AI (Upstage solar-pro4 via LangChain)
  ```
- **참고 문서**:
  - [개요서_업무말투변환기.md](개요서_업무말투변환기.md)
  - [PRD_업무말투변환기.md](PRD_업무말투변환기.md)

---

## 2. 기술 스택

| 영역 | 기술 | 비고 |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6+) | 프레임워크 미사용 (Vanilla) |
| Backend | Python 3.11+, FastAPI, Uvicorn, Pydantic | `GET /health`, `POST /api/convert`, Static `index.html` 라우팅, `/docs` |
| AI / LLM | `langchain`, `langchain-upstage` | Upstage `solar-pro4` 모델 사용 |
| 환경 변수 | `python-dotenv` | `.env` 내 `UPSTAGE_API_KEY` 관리 |
| 배포 | GitHub, Vercel | 프론트엔드 및 백엔드 배포 |

---

## 3. 디렉토리 구조

### 현재 루트 구성
- `개요서_업무말투변환기.md` — 서비스 목적 및 핵심 기능 개요
- `PRD_업무말투변환기.md` — 완료 기준, API 명세, 구현 단계 및 프롬프트 전략
- `.agents/` — 프로젝트 전용 스킬(`karpathy-guidelines`, `frontend-design`) 및 MCP 설정(`mcp_config.json`)
- `.env` — API 키 환경 변수 파일 (접근·출력·커밋 금지)
- `.gitignore` — Git 제외 목록

### 목표 구현 구조 (PRD 기준)
```text
biztalk_antigravity/
├── .venv/                       # Python 가상환경
├── backend/
│   ├── main.py                  # FastAPI 앱, CORS, Static 라우팅
│   ├── requirements.txt         # 최신 패키지 버전 명시
│   ├── models/
│   │   └── schemas.py           # Pydantic 요청/응답 모델
│   ├── prompts/
│   │   └── templates.py         # 수신 대상별 시스템 프롬프트
│   ├── routers/
│   │   └── convert.py           # POST /api/convert 라우터
│   └── services/
│       └── tone_converter.py    # LangChain + solar-pro4 호출 로직
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
├── .env
├── .gitignore
├── AGENTS.md
├── 개요서_업무말투변환기.md
└── PRD_업무말투변환기.md
```

---

## 4. 기능 범위 및 API 명세

### 구현 대상 (In-Scope)
- **F-01** 텍스트 입력창
- **F-02** 수신 대상 4종 선택 (`boss`: 상사/임원, `colleague`: 타팀 동료, `client`: 고객/외부, `team`: 팀 내 동료)
- **F-03** `POST /api/convert` 호출을 통한 말투 변환
- **F-04** 변환 결과 화면 출력
- **F-05** API 요청 중 로딩 상태 표시
- **F-06** 변환 결과 클립보드 복사

### 제외 대상 (Out-of-Scope)
> PRD 완료 기준 외 기능을 임의로 추가하지 않습니다.
- 로그인 / 회원 기능
- 변환 이력 DB 저장
- 과도한 디자인 고도화 및 복잡한 에러 재시도 로직

### 핵심 엔드포인트
- `GET /health` → `{"status": "ok"}`
- `POST /api/convert`
  - Request: `{"text": str, "target_audience": "boss" | "colleague" | "client" | "team"}`
  - Response (200): `{"converted_text": str, "target_audience": str, "original_text": str}`
- `GET /docs` → FastAPI Swagger UI

---

## 5. Antigravity 작업 규칙

### 5-1. 기본 소통 및 문서 원칙
- 모든 답변, 계획, 설명은 **한국어**로 간결하게 작성합니다.
- 다중 파일 수정이나 5단계 이상 작업은 구현 전 전체 계획을 먼저 공유하고 확인을 받습니다.

### 5-2. 바이브 코딩 3원칙 (PRD 준수)
1. **완료 기준 우선**: [PRD_업무말투변환기.md](PRD_업무말투변환기.md)의 체크리스트 항목만 구현하며, 요청되지 않은 확장 기능을 추가하지 않습니다.
2. **조사 먼저, 구현 나중**: `langchain-upstage`, `solar-pro4` 연동 및 `requirements.txt` 작성 시 구현 전에 `context7` MCP 또는 공식 문서로 최신 패키지 버전과 API 사용법을 먼저 확인합니다.
3. **버그는 분석 먼저, 수정 나중**: 오류 발생 시 코드를 바로 덮어쓰지 않고, 원인을 먼저 설명한 뒤 수정을 진행합니다.

### 5-3. 프로젝트 스킬 적용
- **Karpathy Guidelines** (`.agents/skills/karpathy-guidelines/SKILL.md`):
  - **Think Before Coding**: 불명확한 요구사항이나 가정이 있으면 임의로 결정하지 말고 질문합니다.
  - **Simplicity First**: 단발성 코드에 과도한 추상화나 불필요한 설정 옵션을 넣지 않습니다.
  - **Surgical Changes**: 요청과 직접 관련된 코드만 수정하고, 주변 코드·주석·포맷을 임의로 변경하지 않습니다.
  - **Goal-Driven Execution**: 구현 후 서버 기동, `/health`, `/docs`, `/api/convert` 동작 등 검증 가능한 기준으로 결과를 확인합니다.
- **Frontend Design** (`.agents/skills/frontend-design/SKILL.md`):
  - 프론트엔드 UI 작업 시 천편일률적인 AI 템플릿 스타일을 피하고, 실무용 텍스트 변환 도구에 어울리는 간결한 레이아웃·명확한 타이포그래피·직관적인 한국어 UX 카피를 적용합니다.

### 5-4. 보안 및 환경 관리
- **`.env` 보호**: `.env` 파일의 내용을 읽거나, 터미널에 출력하거나, 수정·커밋하지 않습니다.
- **`.gitignore` 유지**: `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `node_modules/`가 누락되지 않도록 유지합니다.
- **사전 확인 필수 작업**: 패키지 설치(`pip install` 등), Git 커밋/푸시, 외부 배포 및 삭제 작업은 반드시 사용자에게 먼저 확인을 구합니다.

---

## 6. 로컬 실행 및 확인 참고

```bash
# 백엔드 실행 (backend/ 디렉토리 기준)
uvicorn main:app --reload --port 8000
```

- **Swagger UI**: `http://localhost:8000/docs`
- **Health Check**: `http://localhost:8000/health`

---

## 7. @PRD_업무말투변환기.md 문서와 AGENTS.md 문서 항상 최신화 하기
* 모든 변경사항이 발생하면 (예를 들어 기능이나 요구사항이 변경 되거나, 화면명세가 변경되거나, Source Code가 변경 되거나 라이브러리 버전이 변경되면) 관련된 markdown 문서들도 반드시 업데이트 합니다. 
* 구현이 완료된 사항들은 `@PRD_업무말투변환기.md\2. 완료 체크리스트`에 모두 체크표시를 해서 완료 되었음을 반드시 표시하세요.
* `@PRD_업무말투변환기.md\8. 단계별 구현 순서` 에서도 단계별로 구현이 완료되면 체크표시를 해서 완료 되었음을 반드시 표시하세요.
