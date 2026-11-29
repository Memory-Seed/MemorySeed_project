# Memory Seed | 메모리시드

**일상 기록을 모아 생활 리포트와 맞춤형 퀘스트를 제공하는 안드로이드 앱**

**인천대학교 컴퓨터공학부 졸업작품 · 팀 하루 · 2025.09–2026.05**

Memory Seed는 수면 시간, 걸음 수, 스크린타임처럼 매일 쌓이는 데이터를 모아 생활 패턴을 돌아볼 수 있게 돕습니다. 기록을 바탕으로 주간·월간 리포트와 실천할 수 있는 퀘스트를 제안하고, 사용자는 퀘스트를 완료해 얻은 코인으로 펫을 꾸밀 수 있습니다.

[앱 시연 영상](https://youtu.be/zB8joNC_mkc) · [인천대학교 졸업작품 소개](https://www.ideaboom.net/project/project/view?seq=1968)

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 라이프로그 수집·조회 | 걸음 수, 수면, 스크린타임, 거래 알림, 공부·작업 시간 등을 기록하고 서버에 저장합니다. |
| AI 생활 리포트 | 저장된 기록을 분석해 주간·월간 리포트를 생성하고, 앱에서 최신 리포트와 이전 기록을 조회합니다. |
| 맞춤형 퀘스트 | 생활 기록을 바탕으로 퀘스트를 추천합니다. 사용자가 직접 퀘스트를 만들고 완료할 수도 있습니다. |
| 코인·펫 커스터마이징 | 퀘스트 완료로 획득한 코인을 상점에서 사용하고, 구매한 아이템으로 펫을 꾸밉니다. |
| 소셜 로그인 | 카카오·구글 OAuth 2.0으로 로그인하고, 서비스 API에서는 JWT를 사용합니다. |

## 시스템 구성

```mermaid
flowchart LR
    App["Flutter 앱"] <-->|"REST API"| Backend["Spring Boot 백엔드"]
    Backend <-->|"JPA"| DB["PostgreSQL"]
    Backend <-->|"라이프로그와 분석 결과"| AI["FastAPI 분석 서버"]
    AI <-->|"리포트와 퀘스트 생성"| Model["Ollama · Qwen 2.5"]
```

Spring Boot 백엔드는 앱에서 받은 라이프로그를 PostgreSQL에 저장합니다. 퀘스트나 리포트 생성 요청이 들어오면 필요한 기록을 조회해 FastAPI 서버에 전달하고, 분석 결과를 앱에서 사용할 수 있도록 반환합니다.

| 구성 | 기술 | 저장소 경로 |
| --- | --- | --- |
| 모바일 앱 | Flutter · Android | 앱 화면은 상단 시연 영상에서 확인할 수 있습니다. |
| 백엔드 | Java 21 · Spring Boot 3.2 · Spring Data JPA · Spring Security · OAuth 2.0 · JWT · Swagger UI | [backend/](backend/) |
| 데이터베이스 | PostgreSQL 16 · Docker Compose | [docker-compose.yml](docker-compose.yml) |
| AI 분석 서버 | Python · FastAPI · Ollama · Qwen 2.5 7B | [AI_api_v1/](AI_api_v1/) |

이 저장소에는 Spring Boot 백엔드와 FastAPI 분석 서버 코드가 포함되어 있습니다. AI 처리 흐름과 서버 간 데이터 형식은 [AI 분석 파이프라인](AI_api_v1/PIPELINE.md)과 [AI API 연동 명세](docs/AI_API_SPEC.md)에서 확인할 수 있습니다.

## 대표 API

| 기능 | 메서드 및 경로 |
| --- | --- |
| 라이프로그 일괄 저장 | `POST /api/lifelog/batch` |
| 오늘의 라이프로그 조회 | `GET /api/lifelog/today` |
| AI 퀘스트 추천 | `POST /api/quests/ai-recommend` |
| 퀘스트 완료 | `PATCH /api/quests/{questId}/complete` |
| 주간 리포트 생성 | `POST /api/report/weekly` |
| 최신 월간 리포트 조회 | `GET /api/report/monthly/latest` |

## 로컬 개발 환경

루트의 Docker Compose는 **PostgreSQL만** 실행합니다. Spring Boot 백엔드와 FastAPI 서버는 각각 실행합니다.

### 1. PostgreSQL

저장소 루트에서 실행합니다.

```bash
docker compose up -d db
```

### 2. FastAPI 분석 서버

Ollama에서 모델을 내려받고 서버가 실행 중인 상태에서, Python 가상 환경을 활성화한 뒤 아래 명령을 실행합니다. 분석 서버는 기본적으로 로컬 Ollama의 `qwen2.5:7b` 모델을 사용합니다.

```bash
ollama pull qwen2.5:7b
cd AI_api_v1
python -m pip install -r requirements.txt
python -m uvicorn main:app --port 8000
```

- 상태 확인: `http://localhost:8000/health`
- Ollama 주소나 모델을 변경할 때 사용하는 환경 변수: `OLLAMA_BASE_URL`, `OLLAMA_MODEL`

### 3. Spring Boot 백엔드

JDK 21을 준비합니다. 앱의 접속 주소와 AI 서버 주소는 `app.frontend-url`, `ai.api-url`에 설정합니다. 소셜 로그인을 테스트할 때는 개발용 OAuth 클라이언트를 사용하고, 각 제공자 콘솔에 등록한 리디렉션 URI를 로컬 설정과 맞춥니다. JWT 서명 키와 외부 API 키도 개발 환경에 맞게 별도로 설정합니다.

저장소 루트에서 실행합니다. 아래 프런트엔드 주소는 예시이므로 사용하는 앱의 주소로 바꿉니다.

```bash
cd backend
bash ./gradlew bootRun --args='--ai.api-url=http://localhost:8000 --app.frontend-url=http://localhost:3000'
```

백엔드가 실행되면 [로컬 Swagger UI](http://localhost:8080/swagger-ui/index.html)에서 API 목록을 확인할 수 있습니다.

## 팀

**팀 하루** · 김도윤, 김성현, 남채연, 유예림

**김도윤 · 팀장 및 백엔드 개발**

Java 21·Spring Boot로 REST API를 구현하고 PostgreSQL 스키마 설계와 JPA 매핑을 맡았습니다. 카카오·구글 OAuth 2.0 로그인과 JWT 인증, FastAPI 연동, Swagger 문서화, Docker·AWS EC2 기반 배포를 담당했습니다.
