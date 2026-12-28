# STEP 2. 백엔드 구현 — 구현 계획 (Plan)

> **기준 문서**: [PRD_업무말투변환기.md](../PRD_업무말투변환기.md) `8. 단계별 구현 순서 - STEP 2`
> **작성일**: 2026-12-28

---

## 1. 사전 조사 결과 (Context7 / 공식 문서 확인)
- **Upstage 모델명**: 공식 모델명은 소문자 `solar-pro4` ([Upstage Console](https://console.upstage.ai/docs/getting-started))
- **LangChain 연동 방식**: `langchain_upstage.ChatUpstage(model="solar-pro4")` + `langchain_core.messages` (`SystemMessage`, `HumanMessage`)를 사용해 `chat.invoke([system_message, human_message])` 호출 후 `response.content` 반환
- **환경 변수**: `python-dotenv`의 `load_dotenv()`로 루트 `.env`의 `UPSTAGE_API_KEY` 로드
- **FastAPI 구성**: `CORSMiddleware`, `APIRouter`, `GET /health`, `StaticFiles(..., html=True)`로 `frontend/` 정적 페이지(`index.html`) 서빙

---

## 2. 구현 대상 파일 및 세부 설계

1. **`backend/models/schemas.py`**
   - `TargetAudience = Literal["boss", "colleague", "client", "team"]`
   - `ConvertRequest(BaseModel)`: `text` (`min_length=1`, 공백만 입력 검증 포함), `target_audience` (`TargetAudience`)
   - `ConvertResponse(BaseModel)`: `converted_text: str`, `target_audience: TargetAudience`, `original_text: str`
   - 잘못된 입력 시 FastAPI/Pydantic 기본 `422 Unprocessable Entity` 반환

2. **`backend/prompts/templates.py`**
   - 수신 대상 4종(`boss`, `colleague`, `client`, `team`)별 시스템 프롬프트 `PROMPTS` 딕셔너리 정의
   - 원문 의미를 유지하면서 변환된 메시지만 자연스럽게 출력하도록 지시

3. **`backend/services/tone_converter.py`**
   - `load_dotenv()` 호출 및 `ChatUpstage(model="solar-pro4")` 사용
   - `convert_tone(text: str, target_audience: str) -> str` 함수 구현
   - `SystemMessage` + `HumanMessage`로 `invoke()` 호출 및 문자열 반환

4. **`backend/routers/convert.py`**
   - `APIRouter()` 생성 및 `@router.post("/convert", response_model=ConvertResponse)` 구현
   - `tone_converter.convert_tone` 호출, 예외 발생 시 `HTTPException(status_code=500, detail="LLM API 호출 중 오류가 발생했습니다.")` 반환

5. **`backend/main.py`**
   - `FastAPI(title="업무 말투 변환기 API")` 앱 생성
   - `CORSMiddleware` 설정 (`allow_origins=["*"]`, `allow_methods=["*"]`, `allow_headers=["*"]`)
   - `GET /health` 엔드포인트 구현 (`{"status": "ok"}`)
   - `convert.router` 등록 (`prefix="/api"`)
   - `frontend/` 디렉토리 정적 파일 마운트 (`app.mount("/", StaticFiles(directory=..., html=True), name="frontend")`) — API 라우트 및 `/docs` 이후에 마운트해 경로 충돌 방지

---

## 3. 검증 및 문서 최신화 계획
1. `.venv\Scripts\python.exe -m uvicorn main:app --port 8000` (작업 디렉토리 `backend/`)로 서버 기동 확인
2. `GET /health` (`200 OK`), `GET /docs` (Swagger UI `200 OK`), `POST /api/convert` (유효 요청 `200 OK` 및 빈 텍스트 `422` 검증) 테스트
3. [PRD_업무말투변환기.md](../PRD_업무말투변환기.md) `2. 완료 체크리스트 (백엔드)` 및 `8. 단계별 구현 순서 (STEP 2)` 체크표시 업데이트
4. 필요 시 [AGENTS.md](../AGENTS.md) 최신화

---

## 4. 영향 범위 및 사전 확인
- **생성/수정 대상**:
  - `backend/models/schemas.py`
  - `backend/prompts/templates.py`
  - `backend/services/tone_converter.py`
  - `backend/routers/convert.py`
  - `backend/main.py`
  - `PRD_업무말투변환기.md`
- **참고**: 외부 패키지 추가 설치 없음. 로컬 서버 테스트 및 `POST /api/convert` 검증 시 `.env`의 `UPSTAGE_API_KEY`를 사용해 Upstage API가 1회 호출됩니다.
