### 커밋 규칙

- feat : 새로운 기능에 대한 커밋
- fix : 버그 수정에 대한 커밋
- build : 빌드 관련 파일 수정에 대한 커밋
- chore : 그 외 자잘한 수정에 대한 커밋
- ci : CI관련 설정 수정에 대한 커밋
- docs : 문서 수정에 대한 커밋
- style : 코드 스타일 혹은 포맷 등에 관한 커밋
- refactor : 코드 리팩토링에 대한 커밋
- test : 테스트 코드 수정에 대한 커밋
- add : 기능도 아니고 문서도 아니고 애매한 뭔가를 추가할 때
- delete : 삭제
- update : 버전 업데이트
- move : 코드나 파일 이동
- modify : 수정
- correct : 문법 오류, 타입 변경, 오타 등

( ex: 1. fix : fix nav bar 2. test : login server test )


### 팀원 개인 규칙

- 코딩하는 곳은 게더타운
- 회의는 구글밋

- 정규 코드리뷰시간은 오전10~11시 
- 정해놓은 코드리뷰 시간외에도 누구라도 코드리뷰 요청한다면 다 모여서 코드리뷰

```
오전 코드리뷰 일정

밤 10시에 각자 PR을 날린다.

밤 10시부터 댓글을 단다. 아침10시까지 댓글에 대한 답글을 단다. 

10시에 게더타운에서 만나서 잠깐 인사하고 11시까지 코드 리팩토링을 한다. 

11시에 구글밋으로 만나서 머지를 한다. 

점심을 먹는다.
```

- 저녁 : 18~20시
- 점심시간 : 1시간
- 4명 같이 회의할때는 1시간 30분마다 15분휴식
- 토요일은 10~18시, 일요일은 자율
- 이슈카드는 월~금까지 할당, 토요일은 그 주간 못한 이슈카드 해결

에러 해결한 것들은 공지해주기

본인 담당이 아닌, 다른 컴포넌트를 수정해야 할때, 해당 컴포넌트 담당자와 소통하기(예시: app.js 와 같은 상위 컴포넌트)

의사소통 해결이 도저히 안될때 엔지니어에게 권고받기



여기부터는 우리입맛에맞게 다시 수정
----------
### Branch 이름 형식
- master

- dev

- feature-기능 구현할 이름

- branch 이름 / 컴포넌트 이름

( ex: feature-login )

### 변수 & 함수 이름
*Camel-case

( ex: 1. clientLogin 2. serverSignUp ) *함수 이름: 동사형

### className Naming Case
kebab-case (케밥 케이스) - 하이픈으로 단어를 연결하는 표기법
(ex: <div className="sign-up>, <div className="container-box">)

### Directory & File 이름
Pascal-case ( ex: 1. ClientSide

            2. ServerSignOut)

### Node & npm 버전 통일
Node v16.13.0
NPM v8.10.0
