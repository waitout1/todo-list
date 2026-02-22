# PRD: Todolist (오늘의 할 일) — Next.js + MySQL(10.2) + 서버 세션 + 브라우저 기준 날짜

## 0) 문서 목적
- Claude Code로 **단일 프로젝트를 처음부터 끝까지** 개발하는 프로세스를 익히기 위한 PRD
- 운영/배포 목적이 아닌 학습용이지만, **구조/보안/품질 기준은 실무 수준의 기본을 충족**하도록 설계

---

## 1) 프로젝트 개요
- 서비스명(가칭): **todolist**
- 핵심 기능:
  1) **ID/PW 회원가입**
  2) **ID/PW 로그인/로그아웃**
  3) 로그인 이후 **“오늘(브라우저 기준)”의 할 일** CRUD + 완료 토글
- “오늘” 기준: **사용자 브라우저 시간(로컬 시간) 기준**
  - 서버가 날짜를 계산하지 않고, **클라이언트가 계산한 `YYYY-MM-DD`를 서버에 전달**하여 해당 날짜의 Todo를 다룸

---

## 2) 목표 / 비목표

### 2.1 목표(Goals)
- (G1) 가입/로그인/로그아웃이 정확히 동작하고, 세션 기반으로 인증을 유지
- (G2) 로그인 사용자는 **브라우저 기준 ‘오늘’**의 Todo만 조회/생성/수정/삭제/완료 처리 가능
- (G3) 컴포넌트 구조/상태관리/데이터 패칭을 학습할 수 있도록 **UI 구조를 분리**하고 **편집은 모달/별도 화면 패턴**으로 구현
- (G4) DB 스키마/마이그레이션/환경변수/실행 방법이 문서화되어 재현 가능

### 2.2 비목표(Non-goals)
- 소셜 로그인, 이메일 인증, 비밀번호 재설정(메일), 2FA
- 팀 공유/협업, 캘린더, 알림, 푸시
- 고급 기능(태그/우선순위/검색/정렬 드래그/첨부파일)
- 관리자 기능 및 감사 로그

---

## 3) 기술 스택 / 환경

### 3.1 프레임워크
- Next.js (권장: App Router)
- 스타일: Tailwind CSS 권장(빠른 구현)

### 3.2 DB
- MySQL 10.2 환경
- 접속 정보(로컬):
  - host: `localhost`
  - user: `todolist`
  - password: `todolist`
  - database: `todolist` (없으면 생성)

### 3.3 DB 접근
- 기본안: Prisma
- 대체안: mysql2 (Prisma 연결/호환 이슈 발생 시)
- 구현 시 원칙:
  - Route Handler(API)는 **서비스 레이어**를 호출
  - 서비스 레이어는 **리포지토리(DB 접근 모듈)** 를 호출  
  → ORM 교체(Prisma ↔ mysql2)를 리포지토리에서 흡수

---

## 4) 사용자/권한 모델
- 사용자 유형: 일반 사용자(User) 1종
- 권한 정책:
  - 인증 전: `/login`, `/signup`만 접근 가능
  - 인증 후: `/today` 및 Todo API 접근 가능
  - Todo는 **본인 데이터만** 접근/수정/삭제 가능

---

## 5) “오늘” 정의 (브라우저 기준 날짜)

### 5.1 원칙
- 클라이언트가 브라우저 로컬 기준으로 `todayDate`를 계산 (`YYYY-MM-DD`)
- 모든 Todo API는 다음 중 하나로 **날짜를 전달**받는다:
  - (권장) `GET /api/todos?date=YYYY-MM-DD`
  - 생성/수정은 body에 `date`를 포함하거나, 서버가 query의 date를 우선한다

### 5.2 서버 처리 규칙 (무결성/보안)
- 서버는 전달받은 `date`를 다음 규칙으로 검증:
  - 정규식 `^\d{4}-\d{2}-\d{2}$` 형태만 허용
  - 파싱 가능한 유효 날짜여야 함(예: 2026-02-30 불가)
- “오늘만” 서비스 컨셉을 유지하기 위해 범위를 제한:
  - 기본 정책: **클라이언트가 보낸 date로 처리**하되,
  - 허용 범위(권장): `clientToday`와 동일한 값만 허용  
    - 단, 클라이언트가 `clientToday`를 서버에 알려주는 구조가 필요하므로 구현 난이도가 올라감
  - 학습용 단순 정책(추천):
    - **date는 단순 검증만 하고 그대로 사용**
    - UI는 항상 브라우저의 “오늘”만 호출하여 사실상 오늘만 사용

> 학습용으로는 “date를 신뢰하되 엄격히 검증”이 구현 난이도 대비 효율이 좋음.

---

## 6) 핵심 사용자 시나리오 (User Journey)

1) 회원가입
- `/signup`에서 username/password 입력 → 가입 성공 → `/login` 이동

2) 로그인
- `/login`에서 username/password 입력 → 로그인 성공 → `/today` 이동(세션 쿠키 생성)

3) 오늘의 할 일 조회
- `/today` 진입 시 브라우저 기준 오늘 날짜 계산 → `GET /api/todos?date=YYYY-MM-DD` 호출 → 목록 렌더

4) Todo 추가
- 입력창에 title 입력 → 추가 → 목록 반영

5) 완료 토글
- 체크박스 클릭 → 완료 상태 변경 → 목록 반영

6) 수정 (모달/별도 화면)
- 목록에서 “수정” 클릭 → 모달 또는 편집 화면 진입
- title 수정 후 저장 → 목록 갱신

7) 삭제
- 삭제 클릭 → 삭제 확인(선택) → 목록 갱신

8) 로그아웃
- 로그아웃 클릭 → 세션 제거 → `/login` 이동

---

## 7) 기능 요구사항 (Functional Requirements)

### 7.1 인증(Auth)

#### 7.1.1 회원가입
- 입력값
  - username: 필수, 4~20자, 영문/숫자/언더스코어
  - password: 필수, 8~64자
- 처리
  - username 중복 검사
  - password는 bcrypt로 해시 저장
- 결과
  - 성공: 201 + userId
  - 실패: 409(중복), 400(검증)

#### 7.1.2 로그인
- 처리
  - username 조회 후 bcrypt compare
  - 성공 시 서버 세션 생성 및 쿠키 설정
- 쿠키 정책
  - HttpOnly, SameSite=Lax
  - 로컬 개발: Secure=false
- 실패
  - 401 (메시지는 “아이디 또는 비밀번호가 올바르지 않습니다” 단일 문구)

#### 7.1.3 로그아웃
- 세션 무효화(삭제 또는 만료 처리)
- 쿠키 제거

#### 7.1.4 인증 가드
- `/today` 화면 및 Todo API는 세션 없으면 401
- 구현 선택지:
  - Next.js middleware로 `/today` 접근 차단
  - 또는 서버 컴포넌트에서 세션 확인 후 리다이렉트

---

### 7.2 Todo (브라우저 기준 “오늘”)

#### 7.2.1 조회
- `date=YYYY-MM-DD`로 해당 날짜의 todo를 조회
- 본인(user_id) 데이터만 조회
- 정렬: created_at ASC

#### 7.2.2 생성
- title (1~200자)
- todo_date는 `date`로 저장(브라우저가 보낸 값)

#### 7.2.3 완료 토글
- is_done true/false 변경

#### 7.2.4 수정
- title 수정(1~200자)
- updated_at 갱신

#### 7.2.5 삭제
- 본인 소유만 삭제
- hard delete

---

## 8) 화면 요구사항 (UI)

### 8.1 라우팅
- `/signup` 회원가입
- `/login` 로그인
- `/today` 오늘의 할 일 목록
- `/today/todos/[id]/edit` (편집 화면)
  - 목록에서 링크 이동 가능
  - 모달 구현과 결합(아래 참고)

### 8.2 “수정 모달/별도 화면” 구현 패턴 (추천)
학습 효율(상태관리/컴포넌트 구조)을 위해 **둘 다 경험**하는 구성이 가장 좋음:

- 기본: `/today`에서 “수정” 클릭 시 **모달로 편집**
- 확장: 모달이 열릴 때 URL도 `/today/todos/[id]/edit`로 바뀌게 해서,
  - 새로고침/직접 접근 시에는 **별도 화면**으로도 열리게 구성

Next.js App Router에서 구현 선택지:
1) **Intercepting Routes + Parallel Routes**(추천: 학습 가치 큼)
   - `/today`는 목록
   - `/today/todos/[id]/edit`는 편집 페이지
   - `/today` 위에 모달로 가로채는 라우트(@modal)를 두어 모달로 렌더
2) 단순 버전
   - `/today`에서 상태로만 모달 제어 (URL 변경 없음)
   - `/today/todos/[id]/edit`는 별도 편집 화면 (모달과는 별개)

> 추천은 1번(라우팅/상태관리 학습에 최적). 단, 구현 난이도가 올라가므로 Phase 4~5에서 도입.

### 8.3 상태/피드백 UI
- 로딩: 버튼 disabled, 스피너/텍스트
- 에러: 폼 하단 메시지
- 빈 목록: “오늘 등록된 할 일이 없습니다”
- 완료 Todo: 취소선/흐림 처리

---

## 9) API 명세 (Route Handlers)

### 9.1 Auth
- `POST /api/auth/signup`
  - req: `{ username, password }`
  - res: `201 { userId }`
  - errors: 400/409
- `POST /api/auth/login`
  - req: `{ username, password }`
  - res: `200 { ok: true }` + Set-Cookie(session)
  - errors: 401
- `POST /api/auth/logout`
  - res: `200 { ok: true }` + 쿠키 제거
- `GET /api/auth/me` (선택)
  - res: `200 { user: { id, username } }` 또는 `401`

### 9.2 Todos
- `GET /api/todos?date=YYYY-MM-DD`
  - res: `200 { date, items: Todo[] }`
- `POST /api/todos`
  - req: `{ date: "YYYY-MM-DD", title }`
  - res: `201 { item: Todo }`
- `PATCH /api/todos/:id`
  - req: `{ title?, isDone?, date? }`
  - res: `200 { item: Todo }`
- `DELETE /api/todos/:id`
  - res: `200 { ok: true }`

### 9.3 공통 에러 규칙
- 401: `UNAUTHORIZED`
- 403: `FORBIDDEN`
- 404: `NOT_FOUND`
- 400: `VALIDATION_ERROR`
- 500: `INTERNAL_ERROR`

---

## 10) 데이터 모델 / 스키마

### 10.1 users
- id BIGINT PK AI
- username VARCHAR(20) UNIQUE NOT NULL
- password_hash VARCHAR(255) NOT NULL
- created_at DATETIME NOT NULL DEFAULT now
- updated_at DATETIME NOT NULL DEFAULT now on update now

### 10.2 sessions (서버 세션)
- id BIGINT PK AI
- user_id BIGINT NOT NULL (FK users.id)
- session_token VARCHAR(64) UNIQUE NOT NULL
- expires_at DATETIME NOT NULL
- created_at DATETIME NOT NULL DEFAULT now
- index:
  - idx_sessions_user_id(user_id)
  - idx_sessions_token(session_token)

### 10.3 todos
- id BIGINT PK AI
- user_id BIGINT NOT NULL (FK users.id)
- todo_date DATE NOT NULL
- title VARCHAR(200) NOT NULL
- is_done TINYINT(1) NOT NULL DEFAULT 0
- created_at DATETIME NOT NULL DEFAULT now
- updated_at DATETIME NOT NULL DEFAULT now on update now
- index:
  - idx_todos_user_date(user_id, todo_date)
  - idx_todos_user_created(user_id, created_at)

---

## 11) 보안/품질 요구사항 (Non-functional)

### 11.1 보안
- 비밀번호 bcrypt 해시 저장
- 세션 토큰은 충분히 랜덤(예: 32바이트 이상)
- 쿠키: HttpOnly + SameSite=Lax
- 로그인 실패 메시지는 단일 문구
- Todo 접근은 항상 `user_id` 소유권 확인

### 11.2 품질
- 입력값 검증을 프론트/서버 모두에서 수행(중복 방어)
- DB 쿼리는 prepared/ORM 사용(Injection 방지)
- API 에러는 정해진 포맷으로 통일

---

## 12) 컴포넌트 구조 / 상태관리 추천안

### 12.1 추천 상태관리 전략 (규모 대비 효율 중심)
- 전역 상태 라이브러리(Zustand/Redux)는 이번 범위에서는 과함
- 추천 조합:
  1) **TanStack Query(React Query)**: 서버 상태(목록/뮤테이션/캐시/리패치) 관리
  2) **React Hook Form**: 폼 상태(회원가입/로그인/편집) 관리
  3) **URL 상태(라우팅)**: “편집 대상 id”, “모달 open” 같은 UI 상태를 URL과 결합(학습 가치 큼)

이 조합의 장점:
- Todo 목록은 “서버 상태” → Query가 담당(캐시/리패치/무효화 명확)
- 모달/편집은 “UI 상태 + 서버 상태” → URL + Query 조합으로 깔끔
- 규모가 커져도 확장 쉬움

### 12.2 추천 컴포넌트/폴더 구조 (App Router 기준)
- `app/`
  - `(auth)/`
    - `login/page`
    - `signup/page`
  - `(app)/`
    - `today/page` (목록 화면)
    - `today/todos/[id]/edit/page` (편집 전용 페이지)
    - `today/@modal/(.)todos/[id]/edit/page` (모달 인터셉트 라우트: 선택)
  - `api/`
    - `auth/*`
    - `todos/*`
- `components/`
  - `auth/` (LoginForm, SignupForm)
  - `todos/`
    - `TodoInput`
    - `TodoList`
    - `TodoItem`
    - `TodoEditModal`
    - `TodoEditForm`
- `lib/`
  - `db/` (Prisma client 또는 mysql2 pool)
  - `repositories/` (users.repo, sessions.repo, todos.repo)
  - `services/` (auth.service, todos.service)
  - `auth/` (세션 읽기/검증 유틸)
  - `validators/` (zod 스키마 권장)
- `hooks/`
  - `useTodayDate()` (브라우저 오늘 날짜 계산)
  - `useTodos(date)` (Query 래퍼)
- `types/`
  - `todo`, `user` 타입 정의

### 12.3 편집 UX 설계 (상태 흐름)
- 목록에서 “수정” 클릭
  - (URL 기반) `/today/todos/:id/edit`로 push
  - 모달 인터셉트 라우트가 있으면 모달로 렌더, 없으면 편집 페이지로 렌더
- 편집 화면/모달은 다음을 수행:
  - `GET /api/todos?date=...` 캐시에서 해당 id를 찾아 초기값 세팅(가능하면)
  - 저장(PATCH) 성공 시:
    - Query invalidation 또는 캐시 업데이트
    - 모달 닫기(back) 또는 목록으로 이동

> 학습 포인트: “URL 상태 ↔ 모달 ↔ 서버 캐시” 연결을 경험할 수 있음.

---

## 13) 수용 기준 (Acceptance Criteria)

### Auth
- [ ] 회원가입 성공 시 users에 생성되고 password는 해시로 저장
- [ ] 중복 username은 409
- [ ] 로그인 성공 시 세션이 생성되고 쿠키가 설정됨
- [ ] 로그인 후 `/today` 접근 가능, 로그아웃 후 접근 불가(리다이렉트/401)

### Todo
- [ ] 브라우저 기준 `YYYY-MM-DD`를 사용하여 해당 날짜 Todo를 조회
- [ ] 생성/수정/삭제/완료 토글이 정상 동작
- [ ] 본인 Todo만 조작 가능(타인 접근 403)
- [ ] 편집은 `/today/todos/[id]/edit`에서 가능하고, 모달 인터셉트 적용 시 목록 위에서 모달로 열림

---

## 14) 개발 단계(권장 순서)

### Phase 1: 골격/라우팅
- (1) Next.js App Router 초기 구성
- (2) `/signup`, `/login`, `/today` 라우팅
- (3) 기본 레이아웃 및 인증 가드 뼈대

### Phase 2: DB/스키마
- (1) DB 연결 환경변수 구성
- (2) users/sessions/todos 마이그레이션
- (3) 리포지토리/서비스 레이어 뼈대

### Phase 3: Auth API + UI 연결
- (1) signup/login/logout 구현
- (2) 세션 쿠키 처리
- (3) `/today` 접근 제어

### Phase 4: Todo API + 목록 UI
- (1) `useTodayDate()`로 브라우저 오늘 계산
- (2) GET/POST/PATCH/DELETE API
- (3) 목록/추가/토글/삭제 연결

### Phase 5: 편집(모달/별도 화면) + 상태관리 고도화
- (1) `/today/todos/[id]/edit` 페이지 구현
- (2) 인터셉트 라우트(@modal)로 모달 구현(선택)
- (3) TanStack Query로 캐시/무효화 정리

### Phase 6: 마감
- (1) 유효성/에러 메시지 통일
- (2) README 실행/환경 세팅 문서화
- (3) 간단 스모크 테스트(선택)

---

## 15) 환경 변수 명세 (.env.local)
- DB_HOST=localhost
- DB_USER=todolist
- DB_PASSWORD=todolist
- DB_NAME=todolist
- SESSION_EXPIRES_DAYS=7
- SESSION_SECRET=로컬용_랜덤_문자열

---

## 16) 확장 포인트(후속)
- 날짜 선택(어제/내일) 및 주간 보기
- 정렬/드래그, 우선순위
- 소프트 삭제/휴지통
- 활동 로그(추가/완료/삭제 카운트) 및 간단 대시보드

