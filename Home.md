

#  (ว˙∇˙)ง  Cheer-Up ! 

## ✨ 프로젝트 기획
응원이 필요한 사람들에게 많은 응원을 받을 수 있게 해주는 서비스, Cheer-Up 입니다.
<div>
시험, 면접 등 큰일을 앞둔 사람들이 카드를 등록하면 그 카드에 다른 사용자들이 댓글을 남겨 응원을 해줄 수 있게 해줍니다.  

----

## 🖍 Wireframe & Flow-Chart
<img src="https://user-images.githubusercontent.com/62465445/94394389-31f92380-0198-11eb-9478-4ffecc0a14a7.jpg" width="80%"></img>

----

## 🖌 Schema
<img src="https://user-images.githubusercontent.com/62465445/94394376-29a0e880-0198-11eb-979c-3fdfeaf2c1f0.png" width="80%"></img>

----

## ⚙️ API
### 초기 표 설정
<img src="https://user-images.githubusercontent.com/64759538/91512086-222dbb80-e91c-11ea-8730-7e580cf68187.png" width="80%"></img>
### 진행중인 API 공유링크
https://documenter.getpostman.com/view/11915771/TVKBYJTu

----

## 📝 Pages
1. 인트로 (로그인으로 랜딩) 
   -   회원가입/로그인
   -   회원가입 => 이메일 인증 => 회원정보 입력 페이지
   -   비밀번호 찾기 => 이메일 인증(이메일API) => 비밀번호 재설정

2. 메인 페이지
   -   슬라이드 형식의 카드 렌더링
   -   댓글란(응원의 댓글)
   -   응원 받은 숫자 카운트

3. 마이페이지
   -   대시보드 (유저 레벨, 유저가 응원을 받거나 한 내용 카운트)
   -   응원 받은 내용 리스트 (후기등록)
   -   응원 한 내용 리스트

4. 알림
   -   후기가 달렸을 시 알림
   -   댓글이 달렸을 시 알림

5. 카드 작성 페이지 
   -   카드 내용 업로드

6. 네비게이션 바
   -   마이페이지
   -   카드 작성
   -   알림

----

## 🔥 Step By Step
1. Bare Minimum
   - 1.회원가입 및 로그인
     - 1. MODEL 구현
     - 2. Sequelize 작성
     - 3. token storage 사용으로 구현
     - 4. 서버 API 작성

   - 2.로그인 유지 구현

   - 3.Oauth 로그인
     - 1. 구글 로그인 구현
     - 2. 카카오 로그인 구현
     - 3. 구글/카카오에서 만들어지는 OpenID를 데이터베이스에 저장

   - 4.RDS설정 및 연동

   - 5.회원관리I
     - 1. 성별, 나이, 관심분야 수집 / 관심분야는 수집 가능하도록 구현
     - 2. Level, 응원카드 구현, 응원한 카드 정보 데이터베이스에 저장
     - 3. 후기 작성
     - 4. 알람 갯수 설정

   - 6.회원관리II
     - 1. 회원가입시, 이메일 인증코드 발송 구현
     - 2. 비밀번호 수정 기능 구현

   - 7.카드작성
     - 1. CRUD-Part1 : 카드 그림 URL설정(S3)
     - 2. CRUD-Part2 : 베이직 CRUD 가져오기
     - 3. 카드관련 서버 API 작성

   - 7.Alarm 작성
     - 1. CRUD
     - 2. Alarm관련 서버 API 작성

2. Advanced
   - 1.Python 리팩토링
   - 2.데이터 다루기   
 
3. Nightmare





----

## ✔ Team Rules ✔ 
1. 커밋 룰
   -   타이틀 규칙 https://blog.ull.im/engineering/2019/03/10/logs-on-git.html 
블로그 문법에 맞추기.
   -   VIM 에서 제목(영어)+본문(한글) 작성

2. PR 룰
   -   PR 기능이랑 이슈번호 적기 (한글) 
   -   Merge rule
) 충돌 시 : 반드시 상의 후 머지한다.
) 미 충돌 시 : 공지 후 머지한다.

3. esLint 룰
   -   백엔드와 프론트엔드 재량에 따른다.
   -   TsLint or normal

4. 대화의 온도
   -   따뜻하게 말하기
   -   짜증내지 않기
   -   눈으로 욕하지 않기
   -   싸우게되면 ~욤 체 쓰기 
   -   하지만, 해야할 말은 하기! 

5. Node 버전 
   -   NVM 12.18.3 v

6. 배포 룰
   -   프론트엔드 : 금요일 마다
   -   백엔드 : 기능 구현 리스트업 단위

----





## About Team Members

### 🍀 이호철
**Team Leader, FrontEnd**  

📧 Gmail :samiosae@gmail.com

🆔 Github Id : @samiosae  

💡 Blog : https://seagull-dev.tistory.com/

### 🍀 유호현
**Team member, FrontEnd**  

📧 Gmail : bbirds94@gmail.com

🆔 Github Id :@bbirds94

💡 Blog : https://velog.io/@bbirds94

### 🍀 홍진영
**Team member, BackEnd**  

📧 Gmail : aria2527@gmail.com

🆔 Github Id :@jeanDeluge

💡 Blog : https://jean-deluge.tistory.com

### 🍀 김도연
**Team member, BackEnd**  

📧 Gmail : gothone7092@gmail.com

🆔 Github Id :@doyeonkim7092

💡 Blog : https://gothone7092.tistory.com

----
