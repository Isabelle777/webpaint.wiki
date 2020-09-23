<h1>WebPaint</h1>
<h2>Routes</h2>
/(index) : 메인<br>
<br>
/create : 그림 생성<br>
/search : 그림 검색 및 보기<br>
/draw : 그림 그리기<br>
<br>
/login : 로그인<br>
/signup : 회원가입<br>
/profile : 프로필<br>
<h2>기능</h2>
<h3>create</h3>
- 사진 업로드<br>
- 사진 없을때는 해상도 지정<br>
<h3>draw</h3>
- 사람들과 함께 실시간으로 그림 그리기<br>
- 특정 사람만 보기/보지 않기<br>
- 채팅<br>
<br>
- 선, 사각형, 원 등의 기본 도형<br>
- 두께, 색상<br>
- 텍스트, 지우개, 붓, 펜, 연필 등 그리기 도구<br>
- 레이어<br>
- 그림 자르기, 그림 저장<br>
<h2>데이터베이스</h2>
<h3>auth</h3>
로그인 인증<br>
- <b>id / int(11) / not null / primary key / auto increment</b> : 아이디 번호<br>
- <b>username / varchar(20) / not null</b> : 닉네임<br>
- <b>password / char(64)</b> : 비밀번호(해시)<br>
<h3>profile</h3>
프로필<br>
- <b>id / int(11) / not null / primary key / auto increment</b> : 아이디 번호(auth와 같이 생성)<br>
- <b>username / varchar(20) / not null</b> : 닉네임(auth와 일치)<br>
- <b>img / varchar(50)</b> : 프로필 이미지(s3에 저장된 파일명)<br>
- <b>intro / varchar(100)</b> : 자기소개글<br>
<h3>chat</h3>
채팅<br>
- <b>id / int(11) / not null / primary key / auto increment</b> : 아이디 번호<br>
- <b>channel / ?? / not null</b> : 채팅 채널<br>
- <b>username / varchar(20) / not null</b> : 닉네임<br>
- <b>content / varchar(100) / not null</b> : 채팅 내용<br>
- <b>time / datetime / not null</b> : 시간<br>