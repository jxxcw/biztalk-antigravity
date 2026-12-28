# STEP 1. 환경 준비 — 구현 계획 (Plan)

> **기준 문서**: [PRD_업무말투변환기.md](../PRD_업무말투변환기.md) `8. 단계별 구현 순서 - STEP 1`
> **작성일**: 2026-12-28

---

## 1. 현재 환경 점검 결과
- **GitHub 원격 저장소**: `https://github.com/jxxcw/biztalk-antigravity.git` 연결 확인 (1번 완료)
- **Python 버전**: `3.12.10` (요구 사양 `3.11+` 충족)
- **`.env` 파일**: 프로젝트 루트에 존재 확인 (4번 완료, 보안 규칙상 내용 열람 및 출력 금지)
- **`.gitignore`**: 현재 `.env`만 포함되어 있어 `.venv/`, `__pycache__/` 등 추가 필요

---

## 2. 세부 실행 계획

1. **디렉토리 구조 생성**
   - `backend/` (`models/`, `prompts/`, `routers/`, `services/`)
   - `frontend/` (`css/`, `js/`)
2. **`.gitignore` 업데이트**
   - `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `node_modules/` 포함
3. **`backend/requirements.txt` 작성** (Context7 및 PyPI 기준 최신 버전 명시)
   - `fastapi==0.168.5`
   - `uvicorn==0.58.0`
   - `langchain==1.7.1`
   - `langchain-upstage==0.7.7`
   - `python-dotenv==1.2.4`
   - `pydantic==2.14.4`
   - *(참고: 설치 시 패키지 간 의존성 충돌이 확인되면 호환 버전을 확인해 안내 후 조정)*
4. **가상환경(`.venv`) 생성 및 의존성 설치**
   - `python -m venv .venv`
   - `.venv\Scripts\python.exe -m pip install -r backend/requirements.txt`
5. **검증 및 문서 최신화**
   - 가상환경 내 설치 패키지 버전(`pip list`) 확인
   - [PRD_업무말투변환기.md](../PRD_업무말투변환기.md) `2. 완료 체크리스트` 및 `8. 단계별 구현 순서 (STEP 1)` 체크표시 업데이트
   - 필요 시 [AGENTS.md](../AGENTS.md) 최신화

---

## 3. 영향 범위 및 사전 확인
- **생성/수정 대상**: `backend/`, `frontend/`, `.gitignore`, `backend/requirements.txt`, `.venv/`, `PRD_업무말투변환기.md`
- **승인 필요 작업**: `.venv` 생성 및 `pip install` 패키지 설치
