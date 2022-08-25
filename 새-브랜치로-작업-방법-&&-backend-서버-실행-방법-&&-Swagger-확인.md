# 1. 새 브랜치로 작업 방법
---

### gift_market 프로젝트 디렉토리를 클론 받는다.
`git clone https://github.com/sichoi42/gift_market.git`


### 새로운 브랜치를 만들고 해당 브랜치로 접속한다.
`git checkout -b [branch_name]`

### 작업을 하고 해당 브랜치로 푸쉬한다.
`git push origin [branch_name]`

### 마스터 브랜치로 푸쉬를 원한다면 pull request를 하기 바람 ^0^


# 2. Backend 서버 실행 방법
---

### mysql 설치 필요
`brew install mysql`


### server(백엔드) 디렉토리로 이동
`cd server`

### package.json에 있는 npm 모듈 설치
`npm i`

### server 실행
`npm run start:dev`



# 3. Swagger 확인
---

### config 디렉토리에 default.yml 파일 저장 후 서버 실행

`http://localhost:3000/docs` 로 접속

### try it을 누르고 테스트 가능

