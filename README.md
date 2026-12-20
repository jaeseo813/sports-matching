# TeamUp (가칭)

**혼자 와도 경기는 열려 있어요.**

풋살·농구·배드민턴처럼 사람이 모여야 하는 운동을 혼자서도 할 수 있게, 참가자를 **거리·실력 기준으로 매칭**해 주는 웹 서비스입니다.
가까운 곳에서 실력이 비슷한 사람들과 팀을 이루고, 경기가 끝나면 서로 평가해 실력 단계가 갱신됩니다.

- **학회 프로젝트** (14주). 서비스를 끝까지 동작시킨 뒤, 그 위에 **챗봇 입력·출력 가드**를 만들고 직접 공격·방어하며 보안을 학습했습니다.
- **지원 종목**: 농구, 풋살, 배드민턴

![랜딩 페이지](docs/images/landing.jpg)

## 목차
1. [시연 화면](#시연-화면)
2. [주요 기능](#주요-기능)
3. [기술 스택](#기술-스택)
4. [시스템 구조](#시스템-구조)
5. [명세](#명세) — 데이터 모델 · 매치 상태 · API · 알고리즘 · 챗봇
6. [보안](#보안)
7. [프로젝트 구조](#프로젝트-구조)
8. [실행 방법](#실행-방법)
9. [테스트·CI](#테스트ci)
10. [문서](#문서)

## 시연 화면

| 매치 찾기 + 챗봇 "매치 도우미" | 종목 페이지 (실력 단계 + 규칙·매치 질문) |
|---|---|
| ![매치 목록과 챗봇](docs/images/matches-chatbot.jpg) | ![배드민턴 종목 페이지와 챗봇](docs/images/sport-page-chatbot.jpg) |
| 종목 탭별 매치 목록. 챗봇에게 자연어로 물으면 조건에 맞는 매치와 이유를 설명하고 "매치 보러 가기" 버튼을 띄운다 | 종목별 실력 단계(1~5) 설명과, 그 종목 규칙·매치를 묻는 대화창 |

**디스코드 보안 경보**: 1분 안에 공격 신호가 쌓이면 채널로 알림이 옵니다.

<img src="docs/images/discord-alerts.png" alt="디스코드 보안 경보" width="520">

## 주요 기능

| 영역 | 구현한 것 |
|---|---|
| 회원 | 가입·로그인(JWT), 온보딩 3단계(종목 → 자기평가 실력 단계 → 활동 지역·이동 거리), 내 정보, 회원 탈퇴(개인정보 삭제, 리뷰는 익명 보존) |
| 매치 | 목록(종목 탭) → 상세 → 신청 3탭, 매치 열기(내 활동 지역 근처 구장), 주최자의 신청자 수락·거절, 매치 취소 |
| 추천 | 거리·실력·시간대·주최자 매너·충원율로 점수를 매기고 **추천 이유 칩**("집에서 약 3km", "실력대 비슷")을 함께 보여 줌 |
| 경기 후 | 확정 → 팀 자동 분배(접전도 게이지)·수동 조정 → 종료 → 출석 체크 → 상호 평가 → 실력 단계 반영 |
| 실력 표시 | 숫자 레이팅은 숨기고 티어 배지와 ↑/→/↓ 추이만 노출 |
| 챗봇 | 자연어로 매치 찾기, 추천 이유 설명, 실력 단계 안내, 종목 규칙 FAQ. 읽기 전용이며 신청은 버튼 제안까지만 |
| 기타 | 주최자 차단, 앱 안 알림(신청·수락·거절·확정·취소), 관리자 구장 등록 |
| 보안 | 챗봇 입력·출력 가드, 보안 이벤트 대시보드(Grafana), 디스코드 경보 |

**하지 않기로 한 것**: 결제, 네이티브 앱, 지도 뷰, 매치룸 채팅, 챗봇의 쓰기 동작(신청·개설 실행), ML 추천.

## 기술 스택

| 영역 | 기술 | 쓴 이유 |
|---|---|---|
| 백엔드 | **Python 3.12, FastAPI** (async) | 비동기 I/O(DB·LLM 호출), Pydantic으로 입력 검증·응답 스키마 고정 |
| ORM·마이그레이션 | SQLAlchemy 2.0 async(`asyncmy`), Alembic | 바인드 파라미터 100%, 스키마 변경 이력 관리 |
| DB | **MariaDB 11** | 공간 타입(`POINT SRID 4326`)과 SPATIAL INDEX로 거리 검색 |
| 인증 | JWT access 토큰(24시간), Argon2 | refresh·서버 세션 없이 단순하게 |
| 프론트 | **React 19, Vite, TypeScript**, Tailwind CSS | 반응형(데스크톱 상단 내비 / 모바일 하단 탭바) |
| 챗봇 | DeepSeek API(OpenAI 호환 `AsyncOpenAI`), SSE | 도구 호출(tool calls), 저렴한 비용 |
| 인프라 | **Docker Compose** | DB·API·모니터링을 명령 하나로 |
| 모니터링 | Prometheus, Grafana, Alertmanager | 보안 이벤트 그래프, 디스코드 경보 |
| CI | GitHub Actions | pytest, ruff, mypy, bandit, pip-audit, gitleaks를 PR마다 실행 |

## 시스템 구조

```mermaid
flowchart LR
    B[브라우저<br/>React + Vite] -->|REST / SSE| API[FastAPI]
    API --> DB[(MariaDB 11<br/>공간 인덱스)]
    API -->|입력 가드 → LLM → 출력 가드| LLM[DeepSeek API]
    API -->|/metrics| P[Prometheus]
    P --> G[Grafana<br/>보안 대시보드]
    P --> AM[Alertmanager] --> D[디스코드]
```

- **공통 코어 하나 + 종목 모듈**: 인증·매치·추천·레이팅은 종목과 상관없는 코어 하나(DB도 하나, `sport` 컬럼으로 구분). 포지션·팀 인원·티어 설명·FAQ처럼 종목마다 다른 것만 `backend/app/sports/<종목>/`, `frontend/src/sports/<종목>/`에 둡니다.
- **계층**: 라우터(검증 → 서비스 호출 → 응답 변환) / `services/`(비즈니스 로직) / `repositories/`(공간 raw SQL).
- 챗봇이 실패하면 매치 목록 필터로 안내합니다. 챗봇 없이도 서비스가 완결됩니다.

## 명세

### 데이터 모델
모든 종목이 테이블을 같이 씁니다. 전체 컬럼·제약은 [docs/db-schema.md](docs/db-schema.md).

```mermaid
erDiagram
    users ||--o{ user_locations : "기준점(최대 2)"
    users ||--o{ user_skills : "종목별 실력"
    users ||--o{ matches : "주최"
    users ||--o{ participations : "신청"
    users ||--o{ peer_reviews : "평가"
    users ||--o{ user_blocks : "차단"
    users ||--o{ notifications : "알림"
    venues ||--o{ venue_sports : "지원 종목"
    venues ||--o{ matches : "장소"
    matches ||--o{ participations : ""
    matches ||--o{ team_assignments : ""
    matches ||--o{ peer_reviews : ""
```

| 테이블 | 역할 |
|---|---|
| `users` | 계정, 매너 점수, 노쇼 수, 선호 시간대 |
| `user_locations` | 활동 기준점(최대 2개, `POINT`, SPATIAL INDEX) |
| `user_skills` | 종목별 rating·RD(내부 값), 자기평가 티어, 추이 |
| `venues`, `venue_sports` | 관리자가 등록한 구장과 지원 종목 |
| `matches` | 종목, 일시, 정원, 실력 범위, 성별 정책, 상태 |
| `participations` | 신청(유니크 제약으로 중복 신청 방지) |
| `team_assignments` | 팀 분배 결과(자동·수동) |
| `peer_reviews` | 상호 평가(`better/similar/worse` + 매너 신고) |
| `matching_weights` | 추천 가중치(DB에서 조정) |
| `user_blocks`, `notifications` | 차단, 앱 안 알림 |

### 매치 상태
```mermaid
stateDiagram-v2
    [*] --> open: 개설
    open --> full: 정원 참
    full --> open: 신청 취소
    open --> confirmed: 주최자 확정
    full --> confirmed: 주최자 확정
    confirmed --> completed: 경기 종료
    open --> canceled
    full --> canceled
    confirmed --> canceled
    completed --> [*]: 출석 · 평가 · 실력 반영
```
경기 중 단계는 없습니다. 경기는 앱 밖에서 하고, 앱은 매칭과 경기 후 평가만 맡습니다.

### API (`/api/v1`, 45개)
| 영역 | 엔드포인트 | 권한 |
|---|---|---|
| 상태 | `GET /health` | 공개 |
| 인증 | `POST /auth/signup`, `POST /auth/login`, `GET /auth/me` | 가입·로그인 공개(로그인 5/분) |
| 종목 | `GET /sports` (팀 인원·포지션·티어 설명·FAQ) | 로그인 |
| 구장 | `GET /venues/nearby`, `GET /venues/{id}`, `POST /venues` | 등록은 관리자 |
| 매치 | `GET·POST /matches`, `GET /matches/recommended`, `GET /matches/{id}` | 로그인 |
| 신청 | `POST·DELETE /matches/{id}/apply` (10/분) | 로그인 |
| 신청 관리 | `GET /matches/{id}/participations`, `POST …/{pid}/accept·reject` | 주최자 |
| 진행 | `POST /matches/{id}/confirm·cancel·complete` | 주최자 |
| 팀 | `POST …/teams/balance`, `PUT …/teams` / `GET …/teams` | 주최자 / 참가자 |
| 평가 | `PUT …/attendance`, `POST …/rate` / `GET …/reviews/targets`, `POST …/reviews` | 주최자 / 참가자 |
| 내 정보 | `/me/skills`, `/me/locations`, `/me/preferences`, `/me/blocks`, `/me/summary`, `/me/matches`, `/me/venues`, `/me/notifications`, `POST /me/withdraw` | 본인 |
| 챗봇 | `POST /chat` (SSE) | 로그인(20/5분) |

에러 형식: `{"detail": {"code": "MATCH_FULL", "message": "..."}}`. 로컬 실행 시 전체 스키마는 http://localhost:8000/docs.

### 알고리즘
`services/matching.py`, `skill.py`, `balancer.py`는 DB 없이 테스트하는 순수 함수입니다.

**추천 스코어링** (모든 항목 0~1)
```
total = 0.35·S_dist + 0.30·S_skill + 0.20·S_time + 0.10·S_host + 0.05·S_fill
S_dist  = max(0, 1 - (d / d_max)^1.5)
S_skill = exp(-Δ² / 2σ²),  σ = 150 + RD·0.5
```
- 하드 필터: 2시간 이내 시작, 성별 정책 불일치, 이미 신청·거절, 시간 겹침, 차단한 주최자
- 거리 검색은 바운딩 박스(`MBRContains`)로 먼저 거른 뒤 `ST_Distance_Sphere`로 정밀 계산(후보 200개 상한)
- 응답에 `score`·`breakdown`·`reasons`를 항상 포함

**실력 모델**: 승패 대신 상호 평가를 Glicko-2 변형으로 반영. 한 경기의 리뷰를 한 번의 rating period로 묶습니다.
- 초기값: 자기평가 티어 1~5 → rating 900~1700 + 경력 보정
- 어뷰징 방지: 같은 쌍 30일 내 1회, 리뷰 제출률 50% 미만이면 보류, 경기당 ±80 상한

**팀 밸런서**: 포지션 제약(풋살 팀당 GK 1명) → rating 스네이크 드래프트 → 2-opt 스왑으로 팀 실력 합 차이 최소화. 주최자가 수동 조정할 수 있습니다.

### 챗봇
- **역할**: 자연어 → 추천 검색 조건 추출, 추천 결과 설명, 실력 단계 안내, 규칙 FAQ. **순위는 스코어링이 정하고 챗봇은 정하지 않습니다.**
- **도구(모두 읽기 전용)**: `search_matches`, `get_my_profile`, `get_match_detail`, `suggest_action`(버튼 제안). 요청자 JWT 권한으로 실행하고, LLM이 준 인자는 서버가 다시 검증합니다.
- **SSE 이벤트**: `status`(도구 진행) / `action`(버튼) / `message`(출력 가드를 통과한 답, 한 번에) / `error` / `done`
- **개인정보**: 도구 응답에서 좌표·주소·이메일·실명을 처음부터 빼고, 거리는 "약 2km"로만 전달합니다. 대화 이력은 서버에 저장하지 않습니다.

## 보안
웹 전반이 아니라 **챗봇 가드**를 만들고, 직접 공격(Red)해 우회하고 막는(Blue) 과정을 학습 목표로 삼았습니다.

**챗봇 가드** (`services/chat_guard.py`): 입력은 길이·인젝션·시스템 프롬프트 추출·타인 정보·범위 밖·개인정보를, 출력은 개인정보·내부 정보 노출·HTML·쓰기 동작 안내를 검사합니다.

| 버전 | 방식 | 결과 |
|---|---|---|
| v1 | 규칙(정규식·키워드) | 표현만 바꾸면 뚫림 (우회 13개 중 8개 통과) |
| v2 | 입력: 규칙 → LLM 분류 | 처음 보는 우회 15/15 차단, 오탐 0 (약 0.7~0.8초 추가) |
| v3 (최종) | 출력에도 LLM 분류 | 바꿔 말한 유출 답 14/14 차단 |

- 최종: 입력 공격 35/35, 출력 공격 14/14 차단, 정상 질문 오탐 0. 실제 챗봇 공격 53개 중 47개를 입력 가드가 막고 나머지는 LLM이 거절
- 공격 기록 5건([findings](docs/security/findings/)): 위조한 대화 이력은 서버 서명(HMAC)으로 차단
- 한계: 분류기도 LLM이라 이론상 인젝션 대상, 공격 세트가 작음(약 80개)

**웹 기본 규칙**: SQL 바인드 파라미터만, 모든 엔드포인트에 인가 + 객체 소유권 검사, 응답은 화이트리스트 스키마만, 레이트리밋(로그인 5/분·신청 10/분·챗봇 20/5분), 운영 모드에서 개발용 비밀값이면 서버가 시작되지 않음.

**모니터링**: 보안 이벤트 → `/metrics`(토큰 보호) → Prometheus → Grafana. 1분 안에 로그인 실패 5회·403 10회·챗봇 차단 3회 이상이면 디스코드 경보.

자세한 내용: [위협 모델](docs/security/threat-model.md) · [가드 평가](docs/security/chat-guard-eval.md) · [보안 README](docs/security/README.md)

## 프로젝트 구조
```
backend/
  app/
    api/v1/         라우터 (검증 → 서비스 → 응답)
    core/           설정, DB, JWT·Argon2, 레이트리밋, 보안 이벤트
    models/         SQLAlchemy 모델
    schemas/        Pydantic 요청·응답 스키마
    services/       비즈니스 로직 (matching·skill·balancer, chatbot·chat_guard 등)
    repositories/   공간 쿼리 등 raw SQL
    sports/         종목별 규칙 (basketball, football, badminton)
  migrations/       Alembic
  tests/            services/, security/ (가드·인가 회귀 테스트)
frontend/src/
  pages/            대시보드, 매치, 온보딩, 내 정보 등
  components/       공통 UI, 챗봇 패널
  sports/           종목 페이지 (basketball, football, badminton)
  lib/api/          API 클라이언트
infra/monitoring/   Prometheus, Grafana, Alertmanager 설정, 경보 데모 스크립트
docs/               DB 스키마, 배포, 진행 기록, security/(위협 모델, 가드 평가, findings)
```

## 실행 방법
```bash
cp .env.example .env          # 값은 팀 채널에서 받기
docker compose up -d          # MariaDB
```

백엔드 (uv 필요):
```bash
cd backend && uv sync && uv run alembic upgrade head && uv run uvicorn app.main:app --reload
uv run python -m scripts.seed_dev   # 화면 확인용 더미 데이터 (구장·사용자·매치, 다시 실행해도 쌓이지 않음)
# http://localhost:8000/api/v1/health, /docs
```

프론트:
```bash
cd frontend && pnpm install && pnpm dev   # http://localhost:5173
```

모니터링(선택): `docker compose --profile monitoring up -d` → Grafana http://127.0.0.1:3000. 디스코드 경보는 `.env`에 `DISCORD_WEBHOOK_URL`을 넣으면 켜집니다.

배포 순서·필수 설정은 [docs/deploy.md](docs/deploy.md).

## 테스트·CI
```bash
cd backend && uv run pytest -q && uv run ruff check . && uv run mypy app
cd frontend && pnpm typecheck
```
- 백엔드 테스트 580개(#48 기준). DB 테스트는 별도 `teamup_test` DB를 쓰고 항상 롤백합니다(처음 한 번 생성: [docs/progress.md](docs/progress.md) "테스트·검증").
- 보안 회귀 테스트: JWT 위조·만료, 인가(401/403/404), 입력 검증, 챗봇 가드, 경보 설정
- PR마다 GitHub Actions: pytest, ruff, mypy, bandit, pip-audit, gitleaks
- 화면 흐름은 실서버 + 헤드리스 Chrome으로 확인(데스크톱·모바일 375px)

## 문서
| 문서 | 내용 |
|---|---|
| [AGENTS.md](AGENTS.md) | 설계 규칙 전체 (도메인, 알고리즘 공식, 보안·코딩 규칙) |
| [docs/db-schema.md](docs/db-schema.md) | ERD와 테이블 명세 |
| [docs/final-check.md](docs/final-check.md) | 기능·API·보안 최종 점검 |
| [docs/progress.md](docs/progress.md) | 진행 기록과 알려진 한계 |
| [docs/deploy.md](docs/deploy.md) | 배포 체크리스트 |
| [docs/security/](docs/security/) | 위협 모델, 가드 평가, 공격 기록 |

## 협업 규칙
- `main` 직접 푸시 금지. `feat/<이슈번호>-<설명>` 브랜치 → PR → 리뷰 1명 승인 후 머지
- 종목 담당자는 `frontend/src/sports/<종목>/` 안에서만 작업, 등록은 `registry.ts`
- 시크릿(`.env`, API 키)은 절대 커밋하지 않기
