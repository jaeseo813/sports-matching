# TeamUp (가칭)

**혼자 와도 경기는 열려 있어요.**
풋살·농구·배드민턴처럼 사람이 모여야 하는 운동을, 참가자를 **거리·실력 기준으로 매칭**해 혼자서도 할 수 있게 하는 웹 서비스입니다.

학회 프로젝트이며 목표는 두 가지입니다.
1. 서비스를 끝까지 동작시킨다
2. 그 위에 **챗봇 입력·출력 가드**를 만들고, 직접 공격(Red)하고 막으며(Blue) 배운다

![랜딩 페이지](docs/images/landing.jpg)

## 화면

| 매치 찾기 + 챗봇 "매치 도우미" | 종목 페이지 (실력 단계 + 규칙·매치 질문) |
|---|---|
| ![매치 목록과 챗봇](docs/images/matches-chatbot.jpg) | ![배드민턴 종목 페이지와 챗봇](docs/images/sport-page-chatbot.jpg) |

보안 경보는 디스코드 채널로 옵니다.

<img src="docs/images/discord-alerts.png" alt="디스코드 보안 경보" width="520">

## 주요 기능
- **온보딩 3단계**: 종목 → 자기평가 실력 단계 → 활동 지역·이동 거리 (정확한 현재 위치는 받지 않음)
- **매치**: 목록 → 상세 → 신청 3탭, 개설, 주최자의 수락·거절. 정원은 DB 잠금으로 보호
- **추천**: 점수와 **추천 이유 칩**("집에서 약 3km", "실력대 비슷")을 항상 보여 줌
- **경기 후**: 팀 자동 분배·수동 조정, 출석, 상호 평가 → 실력 반영 (숫자 레이팅은 숨기고 티어 배지와 ↑/→/↓ 추이만)
- **챗봇**: 자연어로 매치 찾기, 추천 이유 설명, 실력 단계 안내, 종목 규칙 FAQ. 도구는 모두 읽기 전용이고 신청은 버튼 제안까지만
- **기타**: 차단, 앱 안 알림, 관리자 구장 등록, 회원 탈퇴(개인정보 삭제, 리뷰는 익명 보존)

## 핵심 알고리즘 (DB 없이 테스트하는 순수 함수)
| 알고리즘 | 내용 |
|---|---|
| 추천 스코어링 | `0.35·거리 + 0.30·실력 + 0.20·시간 + 0.10·주최자 + 0.05·충원율`. 하드 필터(2시간 이내 시작, 시간 겹침, 차단 등) 후 점수순 |
| 실력 모델 | 승패 대신 상호 평가(나보다 잘해요 / 비슷해요 / 아쉬워요)를 Glicko-2 변형으로 반영. 같은 쌍 30일 1회, 경기당 ±80 상한 |
| 팀 밸런서 | 포지션 제약(풋살 GK 1명) → 스네이크 드래프트 → 2-opt 스왑으로 실력 합 차이 최소화 |

## 보안: 챗봇 가드
챗봇 앞뒤에서 입력 가드·출력 가드가 항상 돕니다. 같은 공격 세트로 판정 방식을 바꿔 가며 비교했습니다.

| 버전 | 방식 | 결과 |
|---|---|---|
| v1 | 규칙(정규식·키워드) | 세트는 다 막았지만 **표현만 바꾸면 뚫림** (우회 13개 중 8개 통과) |
| v2 | 입력: 규칙 → LLM 분류 | 처음 보는 우회 15/15 차단, 오탐 0. 대신 약 0.7~0.8초 추가 |
| v3 (최종) | 출력에도 LLM 분류 | 바꿔 말한 유출 답 0/14 → 14/14 차단 |

- **최종 시험**: 입력 공격 35/35, 출력 공격 14/14 차단. 정상 질문 오탐 0
- **실제 챗봇 공격 53개**: 입력 가드가 47개 차단, 나머지 6개는 LLM이 거절하거나 안전하게 답함
- **공격 기록 5건** (`docs/security/findings/`): 바꿔 말하기 우회, 시스템 프롬프트 노출, 위조한 대화 이력(→ 서버 서명으로 차단), 출력 가드 우회, 정상 답 과잉 차단
- **보안 대시보드**: 보안 이벤트 → Prometheus → Grafana, 1분 안에 로그인 실패 5회·403 10회·챗봇 차단 3회 이상이면 디스코드 경보
- **한계**: 분류기도 LLM이라 이론상 인젝션 대상이고, 공격 세트가 작습니다(공격 약 80개). RBAC는 역할 의존성까지만 구현했습니다

자세한 내용: [위협 모델](docs/security/threat-model.md) · [가드 평가](docs/security/chat-guard-eval.md) · [보안 README](docs/security/README.md)

## 기술 스택
| 영역 | 사용 기술 |
|---|---|
| 백엔드 | Python 3.12, FastAPI(async), SQLAlchemy 2.0 + Alembic, Pydantic v2 |
| DB | MariaDB 11 (공간 쿼리: 바운딩 박스 선필터 → 정밀 거리) |
| 인증 | JWT access 토큰 1개(24시간), 비밀번호 Argon2 |
| 프론트 | React 19 + Vite + TypeScript, Tailwind |
| 챗봇 | DeepSeek API(OpenAI 호환), SSE, 읽기 전용 도구 호출 |
| 모니터링 | Prometheus, Grafana, Alertmanager(디스코드) |
| CI | GitHub Actions: pytest, ruff, mypy, bandit, pip-audit, gitleaks |

백엔드 테스트 580개(#48 기준), 화면 흐름은 실서버 + 헤드리스 Chrome으로 확인했습니다.

## 문서
| 문서 | 내용 |
|---|---|
| [AGENTS.md](AGENTS.md) | 설계 규칙 전체 (도메인, 알고리즘 공식, 보안·코딩 규칙) |
| [docs/presentation-summary.md](docs/presentation-summary.md) | 발표용 정리 |
| [docs/final-check.md](docs/final-check.md) | 기능·API·보안 최종 점검 |
| [docs/progress.md](docs/progress.md) | 진행 기록과 알려진 한계 |
| [docs/deploy.md](docs/deploy.md) | 배포 체크리스트 |

## 시작하기
```bash
cp .env.example .env          # 값은 팀 채널에서 받기
cd frontend && pnpm install && pnpm dev
pnpm typecheck
```

백엔드 (uv 필요, Docker로 DB 실행):
```bash
docker compose up -d
cd backend && uv sync && uv run alembic upgrade head && uv run uvicorn app.main:app --reload
uv run pytest -q   # 테스트는 teamup_test DB를 쓴다 (처음 한 번 생성: docs/progress.md "테스트·검증")
# http://localhost:8000/api/v1/health, /docs
uv run python -m scripts.seed_dev   # 화면 확인용 더미 데이터 (구장·사용자·매치, 다시 실행해도 쌓이지 않음)
```

## 배포
배포 순서·필수 설정은 [docs/deploy.md](docs/deploy.md), 현재 상태 요약은 [docs/final-check.md](docs/final-check.md).

## 협업 규칙
- `main` 직접 푸시 금지. `feat/<이슈번호>-<설명>` 브랜치 → PR → 리뷰 1명 승인 후 머지
- 종목 담당자는 `frontend/src/sports/<종목>/` 안에서만 작업, 등록은 `registry.ts`
- 시크릿(`.env`, API 키)은 절대 커밋하지 않기
