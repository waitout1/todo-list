# GitLab CLI 레이블 생성 가이드

## 1. glab 설치

```bash
winget install GLab.GLab
```

## 2. 인증 설정

```bash
glab auth login
```

## 3. 레이블 생성

### 개발 영역

```bash
glab label create "Frontend" --color "#1E90FF" --description "프런트엔드 작업"
glab label create "Backend" --color "#FF6347" --description "백엔드 작업"
glab label create "Infra" --color "#808080" --description "인프라/DevOps 작업"
glab label create "Fullstack" --color "#9370DB" --description "풀스택 작업"
```

### 복잡도

```bash
glab label create "Complexity::Easy" --color "#2ECC71" --description "쉬운 작업"
glab label create "Complexity::Normal" --color "#F39C12" --description "보통 복잡도"
glab label create "Complexity::Complex" --color "#E74C3C" --description "복잡한 작업"
```

### 작업 유형

```bash
glab label create "Type::Documentation" --color "#3498DB" --description "문서 작업"
glab label create "Type::Feature" --color "#27AE60" --description "기능 개발"
glab label create "Type::Test" --color "#8E44AD" --description "테스트 작업"
glab label create "Type::Bugfix" --color "#C0392B" --description "버그 수정"
```

## 4. 확인

```bash
glab label list
```

## 5. 이슈 생성 시 레이블 적용 예시

```bash
glab issue create --title "로그인 기능 구현" --label "Frontend,Complexity::Normal,Type::Feature"
```
