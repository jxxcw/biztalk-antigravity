# Swagger UI API 자동 테스트 결과 보고서

- **테스트 일시**: 2026-12-28
- **대상 URL**: `http://localhost:8000/docs` (업무 말투 변환기 API v0.1.0)
- **테스트 도구**: Playwright MCP (Chromium Headless, 1280×900)
- **백엔드 서버**: FastAPI + Uvicorn (`--reload --port 8000`)

---

## 1. 테스트 결과 요약

| 번호 | 엔드포인트 | 메서드 | 테스트 시나리오 | HTTP 상태 코드 | 결과 |
|---|---|---|---|---|---|
| 1 | `/docs` | `GET` | Swagger UI 페이지 접속 및 스키마 로드 | `200 OK` | PASS |
| 2 | `/health` | `GET` | 서버 헬스 체크 호출 | `200 OK` | PASS |
| 3 | `/api/convert` | `POST` | 원문 + 수신 대상(`boss`) 말투 변환 요청 | `200 OK` | PASS |

---

## 2. 초기 화면 (Swagger UI)

- `http://localhost:8000/docs` 접속 시 `health` (`GET /health`), `convert` (`POST /api/convert`), `Schemas` (`ConvertRequest`, `ConvertResponse`, `HTTPValidationError`, `ValidationError`)가 정상 렌더링됨을 확인했습니다.

![Swagger UI 초기 화면](./01_swagger_overview-2026-12-28T06-46-12-397Z.png)

---

## 3. 상세 테스트 결과

### 3-1. `GET /health`

- **요청 URL**: `http://localhost:8000/health`
- **응답 상태 코드**: `200 OK`
- **응답 본문**:
  ```json
  {
    "status": "ok"
  }
  ```
- **검증 결과**: 서버 상태가 정상(`ok`)으로 반환됨을 확인했습니다.

![GET /health 테스트 결과](./02_get_health_result-2026-12-28T06-46-53-801Z.png)

---

### 3-2. `POST /api/convert`

- **요청 URL**: `http://localhost:8000/api/convert`
- **요청 본문**:
  ```json
  {
    "text": "내일까지 보고서 제출 어려울 것 같음",
    "target_audience": "boss"
  }
  ```
- **응답 상태 코드**: `200 OK`
- **주요 응답 헤더**: `access-control-allow-origin: *`, `content-type: application/json`
- **응답 본문**:
  ```json
  {
    "converted_text": "죄송합니다만, 현재 업무 진행 상황으로 인해 내일까지로 예정된 보고서 제출이 어려울 것으로 판단됩니다. 구체적인 제출 가능 일자와 사유를 정리하여 다시 말씀드리겠습니다. 양해 부탁드립니다.",
    "target_audience": "boss",
    "original_text": "내일까지 보고서 제출 어려울 것 같음"
  }
  ```
- **검증 결과**: `boss` 수신 대상에 맞는 격식 있고 공손한 경어체로 정상 변환되었으며, CORS 헤더(`access-control-allow-origin: *`)가 정상 적용됨을 확인했습니다.

![POST /api/convert 테스트 결과](./03_post_convert_result-2026-12-28T06-47-21-078Z.png)

---

## 4. 종합 결론

Playwright를 통해 Swagger UI(`http://localhost:8000/docs`)에서 `GET /health` 및 `POST /api/convert` API를 직접 실행한 결과, 모든 엔드포인트가 `200 OK`로 정상 응답하며 Upstage `solar-pro4` 기반 말투 변환 및 CORS 설정이 의도대로 동작함을 확인했습니다.
