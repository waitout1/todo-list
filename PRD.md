# PRD: Todolist (오늘의 할 일)
**Next.js + MySQL + 서버 세션 + 브라우저 기준 날짜**

---

## 1. 서비스 개요

### 서비스명
**Todolist** (오늘의 할 일)

### 핵심 가치
사용자의 **브라우저 기준 "오늘"**에 한정하여 할 일을 간단하게 관리하는 서비스입니다.
- 회원 인증으로 개인화된 경험 제공
- 자정을 기준으로 자동으로 리셋되는 일일 Todo 관리
- 빠르고 직관적인 UI로 생산성 지원

### 서비스 특징
| 특징 | 설명 |
|------|------|
| **브라우저 기반 날짜** | 사용자의 로컬 시간대를 존중하여 각자의 "오늘"을 기준으로 운영 |
| **세션 기반 인증** | ID/PW 회원가입 및 로그인으로 안전한 데이터 보호 |
| **간단한 CRUD** | 추가, 완료 토글, 수정, 삭제의 기본 Todo 조작 |
| **개인 데이터 격리** | 본인의 Todo만 조회 및 수정 가능 |

---

## 2. 목표 및 비목표

### 목표 (Goals)
- **(G1)** 가입/로그인/로그아웃이 정확히 동작하며, 세션 기반 인증 유지
- **(G2)** 로그인 사용자는 브라우저 기준 "오늘"의 Todo만 조회/생성/수정/삭제/완료 처리 가능
- **(G3)** 컴포넌트 구조/상태관리/데이터 패칭을 학습할 수 있도록 UI를 분리하고 편집은 모달/별도 화면 패턴으로 구현
- **(G4)** DB 스키마/마이그레이션/환경변수/실행 방법이 문서화되어 재현 가능

### 비목표 (Non-Goals)
- 소셜 로그인, 이메일 인증, 비밀번호 재설정, 2FA
- 팀 공유/협업, 캘린더, 알림, 푸시 알림
- 태그, 우선순위, 검색, 정렬, 드래그 앤 드롭, 첨부파일
- 관리자 기능 및 감사 로그

---

## 3. 핵심 사용자 시나리오

### 1) 회원가입
사용자가 새로운 계정을 생성합니다.
- `/signup` 페이지에서 username/password 입력
- 가입 성공 시 `/login` 페이지로 이동

### 2) 로그인
사용자가 계정으로 접속합니다.
- `/login` 페이지에서 credentials 입력
- 성공 시 `/today` 페이지로 이동, 세션 쿠키 생성

### 3) 오늘의 할 일 조회
매일 새로운 Todo 목록을 봅니다.
- `/today` 진입 시 브라우저 기준 오늘 날짜(YYYY-MM-DD) 자동 계산
- `GET /api/todos?date=YYYY-MM-DD` 호출하여 해당 날짜의 Todo 목록 조회

### 4) Todo 추가
할 일을 추가합니다.
- 입력창에 title 입력 후 추가 버튼 클릭
- 목록에 즉시 반영

### 5) 완료 토글
할 일의 완료 상태를 변경합니다.
- 체크박스 클릭으로 `is_done` 상태 변경
- 취소선/흐림 처리로 시각적 피드백 제공

### 6) Todo 수정
할 일의 내용을 수정합니다.
- 목록에서 "수정" 버튼 클릭 시 모달 또는 별도 편집 화면 진입
- title 수정 후 저장하면 목록 갱신

### 7) Todo 삭제
할 일을 삭제합니다.
- 삭제 버튼 클릭 후 확인 처리
- 목록에서 제거됨

### 8) 로그아웃
세션을 종료합니다.
- 로그아웃 클릭 시 세션 제거 및 쿠키 삭제
- `/login` 페이지로 리다이렉트

---

## 4. 핵심 기능 명세

### 4.1 인증 (Auth)

#### 회원가입
- **입력값**
  - username: 4~20자, 영문/숫자/언더스코어만 허용
  - password: 8~64자
- **처리**
  - username 중복 검사
  - password는 bcrypt로 해시 저장
- **응답**
  - 성공: 201 + userId
  - 중복: 409
  - 검증 실패: 400

#### 로그인
- **처리**
  - username 조회 후 bcrypt compare
  - 성공 시 서버 세션 생성 및 쿠키 설정
- **쿠키 정책**
  - HttpOnly, SameSite=Lax
  - 로컬 개발: Secure=false
- **응답**
  - 성공: 200 + Set-Cookie(session)
  - 실패: 401 (통일된 메시지: "아이디 또는 비밀번호가 올바르지 않습니다")

#### 로그아웃
- 서버 세션 무효화 (삭제 또는 만료)
- 쿠키 제거

#### 인증 가드
- `/today` 및 모든 Todo API는 세션 없으면 401
- middleware 또는 서버 컴포넌트에서 보호

### 4.2 Todo (브라우저 기준 "오늘")

#### 날짜 정의 및 검증
- **원칙**: 클라이언트가 브라우저 로컬 기준으로 `todayDate` 계산 (YYYY-MM-DD 형식)
- **전달 방식**: 모든 Todo API는 query string 또는 request body로 `date` 파라미터 수신
- **서버 검증**
  - 정규식 `^\d{4}-\d{2}-\d{2}$` 형태만 허용
  - 파싱 가능한 유효 날짜 검증 (예: 2026-02-30은 불가)
  - 일단 검증 후 그대로 사용 (UI는 항상 오늘만 호출하여 사실상 오늘만 처리)

#### 조회 (List)
- `GET /api/todos?date=YYYY-MM-DD`으로 해당 날짜의 Todo 조회
- 본인(user_id) 데이터만 반환
- 정렬: created_at ASC (생성 순서)

#### 생성 (Create)
- title: 1~200자
- todo_date: 클라이언트가 전달한 `date` 값으로 저장
- 201 응답과 함께 생성된 Todo 반환

#### 완료 토글 (Toggle Done)
- `is_done` 속성을 true/false로 변경
- 200 응답

#### 수정 (Update)
- title 수정 (1~200자)
- updated_at 자동 갱신
- 200 응답과 함께 수정된 Todo 반환

#### 삭제 (Delete)
- 본인 소유 데이터만 삭제 가능
- hard delete (영구 삭제)
- 200 응답

---

## 5. 기술 스택

### 프레임워크 & 언어
| 항목 | 선택 |
|------|------|
| 웹 프레임워크 | Next.js (App Router) |
| UI 스타일링 | Tailwind CSS |
| 언어 | TypeScript |

### 데이터 및 저장소
| 항목 | 선택 |
|------|------|
| 데이터베이스 | MySQL 10.2 |
| ORM/쿼리 라이브러리 | Prisma (기본) / mysql2 (대체) |

### 상태 관리 & 폼
| 항목 | 선택 |
|------|------|
| 서버 상태 관리 | TanStack Query (React Query) |
| 폼 상태 관리 | React Hook Form |
| 라우팅 상태 | Next.js App Router (URL 기반) |

### 데이터베이스 접속 정보 (로컬)
```
Host: localhost
User: todolist
Password: todolist
Database: todolist
```

---

## 6. 데이터 모델

### users 테이블
| 칼럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| id | BIGINT | PK, AI | 사용자 ID |
| username | VARCHAR(20) | UNIQUE, NOT NULL | 로그인용 username |
| password_hash | VARCHAR(255) | NOT NULL | bcrypt 해시된 비밀번호 |
| created_at | DATETIME | NOT NULL, DEFAULT now | 생성 시각 |
| updated_at | DATETIME | NOT NULL, DEFAULT now, ON UPDATE now | 수정 시각 |

### sessions 테이블
| 칼럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| id | BIGINT | PK, AI | 세션 ID |
| user_id | BIGINT | NOT NULL, FK | users.id 참조 |
| session_token | VARCHAR(64) | UNIQUE, NOT NULL | 임의의 세션 토큰 (32바이트 이상) |
| expires_at | DATETIME | NOT NULL | 만료 시각 |
| created_at | DATETIME | NOT NULL, DEFAULT now | 생성 시각 |

**인덱스**
- `idx_sessions_user_id(user_id)`
- `idx_sessions_token(session_token)`

### todos 테이블
| 칼럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| id | BIGINT | PK, AI | Todo ID |
| user_id | BIGINT | NOT NULL, FK | users.id 참조 |
| todo_date | DATE | NOT NULL | 해당 날짜 (YYYY-MM-DD) |
| title | VARCHAR(200) | NOT NULL | Todo 제목 |
| is_done | TINYINT(1) | NOT NULL, DEFAULT 0 | 완료 여부 (0/1) |
| created_at | DATETIME | NOT NULL, DEFAULT now | 생성 시각 |
| updated_at | DATETIME | NOT NULL, DEFAULT now, ON UPDATE now | 수정 시각 |

**인덱스**
- `idx_todos_user_date(user_id, todo_date)`
- `idx_todos_user_created(user_id, created_at)`

---

## 7. API 명세

### 인증 API

#### POST /api/auth/signup
회원가입
- **Request**
  ```json
  {
    "username": "string (4-20자)",
    "password": "string (8-64자)"
  }
  ```
- **Response (201)**
  ```json
  {
    "userId": 123
  }
  ```
- **Errors**
  - 400: 검증 실패 (username/password 형식)
  - 409: username 중복

#### POST /api/auth/login
로그인
- **Request**
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **Response (200)**
  ```json
  {
    "ok": true
  }
  ```
  Set-Cookie 헤더로 세션 쿠키 설정
- **Errors**
  - 401: 아이디 또는 비밀번호가 올바르지 않습니다

#### POST /api/auth/logout
로그아웃
- **Response (200)**
  ```json
  {
    "ok": true
  }
  ```
  쿠키 제거

#### GET /api/auth/me (선택)
현재 사용자 정보 조회
- **Response (200)**
  ```json
  {
    "user": {
      "id": 123,
      "username": "user123"
    }
  }
  ```
- **Errors**
  - 401: 인증 필요

### Todo API

#### GET /api/todos?date=YYYY-MM-DD
특정 날짜의 Todo 목록 조회
- **Query Parameters**
  - `date`: YYYY-MM-DD 형식 (필수)
- **Response (200)**
  ```json
  {
    "date": "2026-02-18",
    "items": [
      {
        "id": 1,
        "userId": 123,
        "todoDate": "2026-02-18",
        "title": "할 일 제목",
        "isDone": false,
        "createdAt": "2026-02-18T10:30:00Z",
        "updatedAt": "2026-02-18T10:30:00Z"
      }
    ]
  }
  ```
- **Errors**
  - 401: 인증 필요
  - 400: 날짜 형식 검증 실패

#### POST /api/todos
새로운 Todo 생성
- **Request**
  ```json
  {
    "date": "YYYY-MM-DD",
    "title": "string (1-200자)"
  }
  ```
- **Response (201)**
  ```json
  {
    "item": {
      "id": 1,
      "userId": 123,
      "todoDate": "2026-02-18",
      "title": "할 일 제목",
      "isDone": false,
      "createdAt": "2026-02-18T10:30:00Z",
      "updatedAt": "2026-02-18T10:30:00Z"
    }
  }
  ```
- **Errors**
  - 401: 인증 필요
  - 400: 검증 실패

#### PATCH /api/todos/:id
Todo 수정
- **Request**
  ```json
  {
    "title": "string (1-200자, 선택)",
    "isDone": "boolean (선택)",
    "date": "YYYY-MM-DD (선택)"
  }
  ```
- **Response (200)**
  ```json
  {
    "item": {
      "id": 1,
      "userId": 123,
      "todoDate": "2026-02-18",
      "title": "수정된 제목",
      "isDone": true,
      "createdAt": "2026-02-18T10:30:00Z",
      "updatedAt": "2026-02-18T11:00:00Z"
    }
  }
  ```
- **Errors**
  - 401: 인증 필요
  - 403: 타인의 Todo 수정 시도
  - 404: Todo 없음
  - 400: 검증 실패

#### DELETE /api/todos/:id
Todo 삭제
- **Response (200)**
  ```json
  {
    "ok": true
  }
  ```
- **Errors**
  - 401: 인증 필요
  - 403: 타인의 Todo 삭제 시도
  - 404: Todo 없음

### 공통 에러 포맷
모든 에러 응답은 다음 포맷을 따릅니다:
```json
{
  "error": "ERROR_CODE",
  "message": "에러 설명"
}
```

| HTTP 상태 | ERROR_CODE | 설명 |
|----------|-----------|------|
| 400 | VALIDATION_ERROR | 입력값 검증 실패 |
| 401 | UNAUTHORIZED | 인증 필요 |
| 403 | FORBIDDEN | 권한 없음 |
| 404 | NOT_FOUND | 리소스 없음 |
| 409 | CONFLICT | 중복 (username) |
| 500 | INTERNAL_ERROR | 서버 오류 |

---

## 8. 보안 및 품질 요구사항

### 보안
- ✅ 비밀번호: bcrypt로 해시 저장 (salt rounds: 10 이상)
- ✅ 세션 토큰: 충분히 랜덤 (32바이트 이상, crypto.randomBytes 사용)
- ✅ 쿠키: HttpOnly + SameSite=Lax (로컬 개발: Secure=false)
- ✅ 로그인 실패 메시지: 통일된 단일 문구 (정보 유출 방지)
- ✅ Todo 접근: 항상 `user_id` 소유권 검증 (403 응답)
- ✅ SQL Injection 방지: ORM 또는 Prepared Statement 사용

### 품질
- ✅ 입력값 검증: 프론트엔드 + 백엔드 중복 방어
- ✅ 에러 처리: API 에러는 정의된 포맷으로 통일
- ✅ 트랜잭션: 필요시 DB 트랜잭션 사용 (가입 시 등)
- ✅ 인덱싱: 자주 조회되는 칼럼에 인덱스 설정 (todos의 user_date)

---

## 9. 라우팅 및 화면 구조

### 페이지 라우팅
| 라우트 | 설명 | 접근 제한 |
|-------|------|----------|
| `/signup` | 회원가입 페이지 | 비인증 사용자만 |
| `/login` | 로그인 페이지 | 비인증 사용자만 |
| `/today` | 오늘의 Todo 목록 | 인증 필수 |
| `/today/todos/[id]/edit` | 편집 페이지 (또는 모달) | 인증 필수 |

### 편집 UX 패턴
**추천 구현**
- 기본: `/today`에서 "수정" 클릭 시 모달로 편집
- 확장: 모달이 열릴 때 URL을 `/today/todos/[id]/edit`로 변경하여,
  - 새로고침/직접 접근 시에는 별도 페이지로 열림
  - Next.js 인터셉팅 라우트(@modal) + 패러럴 라우트로 구현 (선택)

---

## 10. 수용 기준 (Acceptance Criteria)

### 인증 기능
- [ ] 회원가입 성공 시 users 테이블에 사용자 생성, password는 bcrypt 해시로 저장
- [ ] username 중복 검사 작동 (409 응답)
- [ ] 로그인 성공 시 sessions 테이블에 세션 생성, 쿠키 설정
- [ ] 로그인 후 `/today` 접근 가능
- [ ] 로그아웃 후 `/today` 접근 불가 (리다이렉트 또는 401)
- [ ] 로그인 페이지로 자동 리다이렉트

### Todo 기능
- [ ] 브라우저 기준 YYYY-MM-DD 형식으로 해당 날짜의 Todo 조회
- [ ] 생성 / 수정 / 삭제 / 완료 토글 정상 작동
- [ ] 본인 Todo만 조작 가능 (타인 데이터 접근 시 403)
- [ ] 편집은 `/today/todos/[id]/edit`에서 가능
- [ ] 편집 화면/모달이 정상 렌더 및 저장 기능 작동

### UI/UX
- [ ] 로딩 중 버튼 비활성화, 스피너/로딩 텍스트 표시
- [ ] 폼 검증 실패 시 하단에 에러 메시지 표시
- [ ] 빈 목록 시 "오늘 등록된 할 일이 없습니다" 메시지 표시
- [ ] 완료된 Todo는 취소선/흐림 처리로 시각적 구분

---

## 11. 환경 설정

### .env.local 필수 변수
```
DB_HOST=localhost
DB_USER=todolist
DB_PASSWORD=todolist
DB_NAME=todolist
SESSION_EXPIRES_DAYS=7
SESSION_SECRET=<로컬용 랜덤 문자열>
```

---

## 12. 성공 정의

이 서비스는 다음을 만족할 때 완성입니다:

1. ✅ 회원가입/로그인/로그아웃이 안전하게 작동
2. ✅ 인증된 사용자만 본인의 "오늘" Todo에 접근 가능
3. ✅ Todo CRUD가 정상 작동 (모달 또는 별도 페이지 기반)
4. ✅ 브라우저 기준 "오늘" 개념이 명확하게 구현됨
5. ✅ DB 스키마/마이그레이션이 문서화되어 재현 가능
6. ✅ 기본적인 보안 및 입력 검증이 구현됨

---

## 13. 실행 계획

### 13.1 Phase 1: 프로젝트 초기화 및 라우팅 (1~2일)

**목표**: Next.js 기본 구조 구성 및 페이지 라우팅 완성

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P1-T1** | Next.js 프로젝트 초기화 | 풀스택 | App Router 기반 프로젝트 생성, TypeScript/Tailwind CSS 설정, 폴더 구조 정리 | - |
| **P1-T2** | 기본 레이아웃 및 네비게이션 구성 | 프런트엔드 | 루트 레이아웃, 헤더/푸터, 인증 상태 표시 컴포넌트 | P1-T1 |
| **P1-T3** | 라우팅 페이지 생성 | 프런트엔드 | `/signup`, `/login`, `/today` 페이지 스켈레톤 | P1-T2 |
| **P1-T4** | 환경변수 및 설정 파일 작성 | 풀스택 | `.env.local`, `next.config.ts`, TypeScript 경로 별칭 설정 | P1-T1 |

---

### 13.2 Phase 2: 데이터베이스 및 저장소 계층 (1~2일)

**목표**: MySQL 연결, 스키마 마이그레이션, 데이터 접근 계층 완성

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P2-T1** | Prisma 설치 및 MySQL 연결 설정 | 백엔드 | Prisma 초기화, MySQL 드라이버 설정, 스키마 파일 생성 | P1-T4 |
| **P2-T2** | DB 스키마 마이그레이션 (users/sessions/todos) | 백엔드 | Prisma schema 정의, 마이그레이션 실행, 테이블/인덱스 생성 | P2-T1 |
| **P2-T3** | 리포지토리 계층 구현 | 백엔드 | users.repo, sessions.repo, todos.repo 모듈화 | P2-T2 |
| **P2-T4** | 서비스 계층 스켈레톤 | 백엔드 | auth.service, todos.service 기본 구조 | P2-T3 |

---

### 13.3 Phase 3: 인증 API 및 세션 관리 (2~3일)

**목표**: 회원가입, 로그인, 로그아웃 API 완성 및 세션 기반 인증

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P3-T1** | 회원가입 API 구현 | 백엔드 | `POST /api/auth/signup` - username 검증, bcrypt 해싱, 중복 검사 | P2-T4 |
| **P3-T2** | 로그인 API 구현 | 백엔드 | `POST /api/auth/login` - bcrypt compare, 세션 생성, 쿠키 설정 (HttpOnly/SameSite) | P2-T4 |
| **P3-T3** | 로그아웃 API 구현 | 백엔드 | `POST /api/auth/logout` - 세션 제거, 쿠키 삭제 | P3-T2 |
| **P3-T4** | 인증 가드 미들웨어/서버 컴포넌트 | 백엔드 | `/today` 접근 제어, 세션 검증, 리다이렉트 로직 | P3-T2 |
| **P3-T5** | 회원가입 UI 구현 | 프런트엔드 | `/signup` 페이지, SignupForm 컴포넌트, 폼 검증, 에러 메시지 | P1-T3 |
| **P3-T6** | 로그인 UI 구현 | 프런트엔드 | `/login` 페이지, LoginForm 컴포넌트, 폼 검증, 에러 메시지 | P1-T3 |
| **P3-T7** | 네비게이션 및 로그아웃 버튼 | 프런트엔드 | 헤더에 로그아웃 버튼, 인증 상태 표시 | P3-T6 |
| **P3-T8** | 입력 검증 스키마 (Zod) | 풀스택 | signup/login 검증 스키마, 재사용 가능한 validators | P3-T1 |

---

### 13.4 Phase 4: Todo CRUD API 및 목록 UI (2~3일)

**목표**: Todo 조회/생성/수정/삭제/완료 토글 API 완성 및 목록 화면

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P4-T1** | `useTodayDate()` 훅 구현 | 프런트엔드 | 브라우저 로컬 기준 오늘 날짜 계산 (YYYY-MM-DD) | P1-T3 |
| **P4-T2** | Todo 목록 조회 API | 백엔드 | `GET /api/todos?date=YYYY-MM-DD` - 날짜 검증, user_id 필터링 | P2-T4 |
| **P4-T3** | Todo 생성 API | 백엔드 | `POST /api/todos` - title 검증, todo_date 저장 | P2-T4 |
| **P4-T4** | Todo 완료 토글 API | 백엔드 | `PATCH /api/todos/:id` - is_done 업데이트, user_id 검증 | P2-T4 |
| **P4-T5** | Todo 삭제 API | 백엔드 | `DELETE /api/todos/:id` - hard delete, user_id 검증 | P2-T4 |
| **P4-T6** | Todo 입력 컴포넌트 | 프런트엔드 | TodoInput - title 입력, 추가 버튼, 로딩 상태 | P4-T1 |
| **P4-T7** | Todo 목록 컴포넌트 | 프런트엔드 | TodoList - 목록 렌더, 로딩/빈 상태 UI, TanStack Query 연결 | P4-T1, P4-T2 |
| **P4-T8** | Todo 아이템 컴포넌트 | 프런트엔드 | TodoItem - 제목, 체크박스, 수정/삭제 버튼, 완료 시 취소선 | P4-T4, P4-T5 |
| **P4-T9** | 목록 화면 통합 | 프런트엔드 | `/today` 페이지 - 위 컴포넌트들 조합, TanStack Query 설정 | P4-T6, P4-T7, P4-T8 |
| **P4-T10** | Todo 입력 검증 스키마 | 풀스택 | title/date 검증, 서버/클라이언트 양쪽 적용 | P4-T2 |

---

### 13.5 Phase 5: 편집 화면 및 상태관리 고도화 (2~3일)

**목표**: Todo 수정 기능 완성, 모달/별도 페이지 패턴, TanStack Query 캐시 최적화

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P5-T1** | Todo 수정 API | 백엔드 | `PATCH /api/todos/:id` (title 수정), updated_at 갱신, user_id 검증 | P4-T10 |
| **P5-T2** | 편집 페이지 라우팅 | 프런트엔드 | `/today/todos/[id]/edit` 페이지 생성 | P1-T3 |
| **P5-T3** | TodoEditForm 컴포넌트 | 프런트엔드 | 폼 필드, React Hook Form 연결, 검증 | P5-T2 |
| **P5-T4** | 편집 페이지 구현 | 프런트엔드 | `/today/todos/[id]/edit` - 초기값 로드, 저장 로직, 리다이렉트 | P5-T3, P5-T1 |
| **P5-T5** | 모달 기반 편집 UI (선택) | 프런트엔드 | `/today`에서 모달로 편집, URL 동기화 (Intercepting Routes) | P5-T3 |
| **P5-T6** | TanStack Query 설정 및 캐시 | 프런트엔드 | QueryClient 설정, useQuery/useMutation 훅, 캐시 invalidation | P4-T9 |
| **P5-T7** | 목록/수정 간 상태 동기화 | 프런트엔드 | 수정 후 목록 자동 갱신, 낙관적 업데이트 (선택) | P5-T6 |

---

### 13.6 Phase 6: 완성 및 문서화 (1~2일)

**목표**: 에러 처리 통일, 전체 통합 테스트, 문서화

| 태스크 ID | 제목 | 분류 | 상세 | 의존성 |
|----------|------|------|------|--------|
| **P6-T1** | API 에러 포맷 통일 | 백엔드 | 모든 API에서 정의된 error code/message 포맷 적용 | P3-T1, P4-T2, P5-T1 |
| **P6-T2** | 클라이언트 에러 처리 | 프런트엔드 | API 에러 표시, toast/alert 메시지 | P3-T5, P4-T9 |
| **P6-T3** | 입력 검증 메시지 통일 | 프런트엔드 | 폼 에러, 서버 에러 메시지 일관성 | P3-T8, P4-T10 |
| **P6-T4** | README 및 셋업 가이드 | 기타 | DB 생성, 마이그레이션, 환경변수 설정, 실행 명령어 | P1-T4, P2-T2 |
| **P6-T5** | 전체 통합 테스트 (스모크 테스트) | 기타 | 가입 → 로그인 → Todo 추가/완료/수정/삭제 → 로그아웃 시나리오 | P5-T7 |
| **P6-T6** | 성능 및 보안 리뷰 | 기타 | password hashing 확인, SQL injection 방지, CORS 정책 검토 | P3-T1, P4-T2 |

---

### 13.7 의존성 트리

```
P1-T1 (프로젝트 초기화)
├── P1-T2 (레이아웃)
│   └── P1-T3 (라우팅 페이지)
│       ├── P3-T5 (회원가입 UI)
│       ├── P3-T6 (로그인 UI)
│       └── P4-T1 (useTodayDate)
├── P1-T4 (환경변수)
│   └── P2-T1 (Prisma 연결)
│       └── P2-T2 (스키마 마이그레이션)
│           ├── P2-T3 (리포지토리)
│           │   └── P2-T4 (서비스)
│           │       ├── P3-T1 (회원가입 API)
│           │       ├── P3-T2 (로그인 API)
│           │       │   ├── P3-T3 (로그아웃 API)
│           │       │   └── P3-T4 (인증 가드)
│           │       ├── P4-T2 (Todo 목록 조회 API)
│           │       ├── P4-T3 (Todo 생성 API)
│           │       ├── P4-T4 (Todo 토글 API)
│           │       ├── P4-T5 (Todo 삭제 API)
│           │       └── P5-T1 (Todo 수정 API)
├── P3-T8 (회원가입 검증 스키마)
│   └── P3-T1 (회원가입 API)
├── P4-T10 (Todo 검증 스키마)
│   ├── P4-T2 (Todo 조회 API)
│   └── P5-T1 (Todo 수정 API)
└── P4-T9 (목록 화면 통합)
    ├── P4-T6 (TodoInput)
    ├── P4-T7 (TodoList) + P4-T2
    ├── P4-T8 (TodoItem) + P4-T4, P4-T5
    └── P5-T6 (TanStack Query)
        └── P5-T7 (상태 동기화)
            └── P5-T4 (편집 페이지) + P5-T3

P6-T1, P6-T2, P6-T3, P6-T4 (완성)
```

---

### 13.8 실행 타임라인

| Phase | 기간 | 누적 | 주요 산출물 |
|-------|------|------|-----------|
| Phase 1 | 1~2일 | 1~2일 | Next.js 프로젝트, 라우팅 구조 |
| Phase 2 | 1~2일 | 2~4일 | 데이터베이스, 리포지토리 계층 |
| Phase 3 | 2~3일 | 4~7일 | 인증 API, 회원가입/로그인 UI |
| Phase 4 | 2~3일 | 6~10일 | Todo CRUD API, 목록 화면 |
| Phase 5 | 2~3일 | 8~13일 | 편집 화면, 상태관리 최적화 |
| Phase 6 | 1~2일 | 9~15일 | 문서화, 통합 테스트 |

**총 예상 소요 시간**: 9~15일 (협력 시 병렬 처리 가능)

---

### 13.9 위험 요소 및 완화 전략

| 위험 | 영향도 | 완화 전략 |
|------|--------|----------|
| MySQL/Prisma 연결 이슈 | 높음 | P2-T1에서 조기 테스트, mysql2 대체안 준비 |
| 세션 쿠키 보안 설정 | 중간 | HttpOnly/SameSite 설정 검증, 로컬 개발 시 Secure=false |
| 날짜 검증 로직 복잡도 | 중간 | P4-T2에서 철저한 테스트, 정규식 재검토 |
| 모달/별도 페이지 통합 | 중간 | P5-T5는 선택 사항, 먼저 별도 페이지로 구현 후 모달 추가 |
| 캐시 무효화 동기화 | 낮음 | P5-T7에서 TanStack Query 문서 참고, 테스트 케이스 작성 |

