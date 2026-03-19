# Jungle VS

간단한 양자택일 투표를 만들고, 참여하고, 댓글로 의견을 남길 수 있는 Flask + MongoDB 기반 웹 서비스입니다.  
회원가입과 로그인 후 실시간 투표에 참여할 수 있고, 만료된 투표는 종료된 투표함에서 결과와 댓글을 확인할 수 있습니다.

## 프로젝트 개요

- 백엔드: Flask
- 데이터베이스: MongoDB
- 템플릿 엔진: Jinja2
- 프론트엔드: HTML, Bulma CSS, jQuery
- 인증 방식: JWT 토큰을 쿠키(`mytoken`)에 저장
- 실행 포트: `5001`

## 주요 기능

### 1. 회원 기능
- 회원가입
- 로그인 / 로그아웃
- 비밀번호 해시 저장 (`werkzeug.security`)

### 2. 투표 기능
- 새로운 VS 주제 생성
- 실시간 투표 참여
- 사용자당 주제별 1회만 투표 가능
- 최신순 / 오래된순 / 인기순 정렬
- 전체 투표 / 내가 만든 투표 필터링

### 3. 종료된 투표 관리
- 투표 생성 시 기본 만료 시간은 3일 뒤
- 메인 페이지 진입 시 만료된 투표를 자동으로 종료 상태로 이동
- 종료된 투표함에서 결과 확인 가능

### 4. 댓글 기능
- 각 투표에 댓글 작성
- 댓글 목록 조회 / 토글 열기
- 종료된 투표에서도 댓글 확인 가능

### 5. 추가 UX
- 투표 더보기 페이징 (`10개` 단위)
- 로그인 상태에서 닉네임 표시
- 최초 실행 시 예시 투표 데이터 자동 생성

## 화면 구성

### `/login`
- 로그인 페이지
- 로그인 성공 시 JWT를 쿠키에 저장하고 메인 페이지로 이동

### `/signup`
- 회원가입 페이지
- 이메일, 비밀번호, 비밀번호 확인, 닉네임 입력

### `/`
- 실시간 투표 메인 페이지
- 정렬/필터 기능 제공
- 투표 선택, 확정, 댓글 작성/조회 가능

### `/make_topic_page`
- 새로운 VS 주제 생성 페이지

### `/end_vote`
- 종료된 투표 목록 페이지
- 결과와 댓글 확인 가능

## API 요약

### 인증
- `POST /api/signup`
  - 회원가입
- `POST /api/login`
  - 로그인 후 JWT 반환

### 투표
- `POST /api/topic`
  - 새 투표 주제 생성
- `POST /api/vote`
  - 특정 주제에 투표
- `GET /api/get_topics`
  - 투표 목록 조회
  - 파라미터:
    - `skip`: 페이징 offset
    - `sort`: `newest | oldest | popular`
    - `view`: `all | mine`
    - `trash`: `true | false`

### 댓글
- `POST /api/comment`
  - 댓글 작성
- `GET /api/get_comments`
  - 특정 투표의 댓글 목록 조회

## 데이터 구조

MongoDB 데이터베이스 이름은 `dbjungle`이며, 아래 컬렉션을 사용합니다.

### `users`
- `email`
- `password`
- `nickname`

### `topics`
- `left_item`
- `right_item`
- `left_count`
- `right_count`
- `created_by`
- `created_at`
- `expire_at`
- `trash`

`trash` 값의 의미:
- `True`: 진행 중인 투표
- `False`: 종료된 투표

### `votes`
- `user_email`
- `topic_id`
- `selected`
- `voted_at`

### `comments`
- `user_email`
- `user_nickname`
- `topic_id`
- `content`
- `created_at`

## 실행 방법

### 1. MongoDB 실행
로컬 MongoDB가 `mongodb://localhost:27017/` 에서 실행 중이어야 합니다.

### 2. 가상환경 생성 및 활성화
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. 패키지 설치
```bash
pip install flask pymongo pyjwt werkzeug
```

### 4. 애플리케이션 실행
```bash
python app.py
```

실행 후 브라우저에서 아래 주소로 접속합니다.

```text
http://localhost:5001
```

## 초기 데이터

앱 실행 시 아래 예시 주제가 없으면 자동으로 삽입됩니다.

- 전공자 vs 비전공자
- Windows vs Mac
- 개발자 vs 비개발자
- Android vs iOS
- 혼자 몰입 vs 같이 협업
- 프론트엔드 vs 백엔드

이 중 마지막 예시는 종료된 투표(`trash=False`)로 들어가고, 나머지는 진행 중 투표로 생성됩니다.

## 현재 코드 기준 참고 사항

- 시크릿 키는 `app.py` 내부에 하드코딩되어 있습니다.
- 환경변수 분리나 `requirements.txt`는 아직 구성되어 있지 않습니다.
- 백엔드와 프론트엔드가 하나의 Flask 애플리케이션 안에서 함께 동작합니다.
- 댓글 조회와 투표 목록 로딩은 jQuery AJAX로 처리됩니다.

## 파일 구조

```text
project_Jungle-VS/
├── app.py
├── README.md
├── static/
│   ├── logo.png
│   └── junglevs.png
└── templates/
    ├── index.html
    ├── login.html
    ├── signup.html
    ├── make_topic.html
    └── end_vote_page.html
```
