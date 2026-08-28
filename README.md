# LEET 데일리 학습 프로젝트

로스쿨(법학전문대학원) 준비생을 위한 **"하루 한 문제"** LEET 풀이 서비스.

많이 푸는 것이 아니라 *오늘 한 문제를 풀었다는 완결감*, 그리고 답을 보기 전
자기 추론을 적고 공유하는 **학습 커뮤니티** 경험에 초점을 둔다.
다루는 영역은 **언어이해 · 추리논증**(5지선다 자동채점)이며, 논술은 제외한다.

> SW정글 15~16주차 프로젝트. 학습·포트폴리오 목적으로 제작했으며 실제 서비스 배포/외부 공개는 하지 않는다.

## 주요 기능

- **데일리 문제** — 사용자별·날짜별로 한 문제를 고정 배정. 같은 날 새로고침해도 바뀌지 않는다.
- **코멘트 강제 → 채점 → 해설** — 정답을 보기 전 "왜 이 답을 골랐는지" 추론을 반드시 작성해야 제출할 수 있다.
- **잔디 · 스트릭** — 데일리 완료만 스트릭에 반영. 추가 연습은 무제한이지만 스트릭에는 포함되지 않는다.
- **문제별 추론 게시판** — 제출한 코멘트가 자동 등록된다. 미제출 사용자는 서버에서 접근이 차단된다(스포일러 방지).
- **추가 연습 & 유사 문제 추천** — 임베딩 기반으로 오늘의 문제와 비슷한 문제를 이어서 풀 수 있다.
- **AI 해설 생성** — 문제별 해설을 LLM으로 보강한다.
- **마이 페이지** — 프로필, 통계(영역별 정답률), 내 학습 게시글, 환경 설정(문제 범위 / 타이머 / 오답 복습 주기).
- **오답 복습 큐** — 데일리 오답을 설정한 주기(3/5/7일) 뒤 다시 노출한다.

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | React 19, Vite, TailwindCSS |
| 백엔드 | FastAPI (Python 3.12) |
| ORM / 마이그레이션 | SQLAlchemy 2, Alembic |
| DB | PostgreSQL 16 + pgvector (임베딩 유사도) |
| 인증 | Google OAuth + 자체 JWT |
| AI | OpenAI (임베딩, 해설 생성) |

## 아키텍처

```
frontend/   React + Vite SPA
  src/
    pages/        Login, Main, Board, MyPage
    components/
    api/          백엔드 호출 클라이언트
backend/
  app/
    api/          라우터 (auth, daily, attempts, board, me, practice, settings, ai_explanations)
    schemas/      Pydantic 스키마
    models/       SQLAlchemy 모델
    services/     비즈니스 로직 (스트릭, 문제 배정, 오답 복습, 임베딩, 데이터 적재)
    core/         설정 · 보안(JWT) · 의존성
  alembic/        마이그레이션
data/
  reading_comprehension/, reasoning_argumentation/   기출 PDF (원본)
  parsed/         파싱 결과 JSON
  answers/        정답표
```

**데이터 파이프라인**: 기출 PDF를 직접 내려받아 파싱·검수한 결과를 `data/parsed/*.json`으로
만들고, `import_leet_data`로 DB에 적재한다. 적재 스크립트는 `data/parsed/`에서 두 영역
(언어이해·추리논증)이 모두 검증을 통과하는 연도를 자동으로 찾아 넣는다.
현재 데일리 풀은 **2024~2026년 3개년, 210문제**다. (2022·2023년은 OCR 검수 대기.)

제품 설계 상세(데이터 모델, 비즈니스 규칙, API 계약)는 [PROJECT.md](PROJECT.md)를 참고한다.

## 빠른 시작

**요구 사항**: Python 3.12, Node 22, Docker

### 1. 데이터베이스

```bash
docker compose up -d      # PostgreSQL(pgvector) — DB 이름 haripool
```

### 2. 백엔드

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env       # 필수: DATABASE_URL, JWT_SECRET_KEY
                           # 선택: GOOGLE_*(소셜 로그인), OPENAI_*(AI 해설·유사 문제)

alembic upgrade head
python -m backend.app.services.import_leet_data   # data/parsed의 검증 통과 회차 적재 (현재 2024~2026)
python -m backend.app.services.problem_embeddings # (선택) 유사 문제 추천용 임베딩

uvicorn backend.app.main:app --reload             # http://127.0.0.1:8000
```

`.env`에 `AUTH_DEV_MODE=true`이면 로그인 없이 개발 사용자(`id=1`)로 API를 사용할 수 있어,
Google/OpenAI 키 없이도 핵심 학습 플로우를 바로 확인할 수 있다.

### 3. 프론트엔드

```bash
cd frontend
npm install
npm run dev               # http://localhost:5173
```

## 테스트

```bash
python -m pytest backend/tests            # 단위 테스트
python -m backend.app.services.smoke_mvp  # 데일리~채점~게시판~복습 큐 전체 플로우 스모크
```

## API

서버 실행 후 `http://127.0.0.1:8000/docs`(Swagger)에서 확인.
엔드포인트 목록과 계약은 [PROJECT.md](PROJECT.md) 7절 참고.

## 개발 컨벤션

- 스키마 변경은 **반드시 Alembic 마이그레이션**으로 처리한다.
- DB 접근·비즈니스 로직은 `services/` 또는 라우터 의존성에 둔다. 라우터에 직접 넣지 않는다.
- 정답(`answer_index`)·해설(`explanation`)은 채점 전 응답에 절대 포함하지 않는다.
- 게시판 스포일러 차단(미제출 403)은 서버에서 강제한다.
- 비밀키·토큰은 환경 변수로만 관리하고 커밋하지 않는다.

커밋 메시지 규칙 등 상세는 [AGENTS.md](AGENTS.md) 참고.

## 데이터 출처 및 라이선스

LEET 기출문제의 저작권은 **법학전문대학원협의회**에 있다. 본 저장소는 학습·포트폴리오
목적으로만 사용하며, 기출 데이터는 배포 대상에 포함하지 않는다.
