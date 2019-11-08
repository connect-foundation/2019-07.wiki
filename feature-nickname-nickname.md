# 닉네임 설정 페이지/닉네임 설정

front
- 로고
- 닉네임 input
- 이름 정하기 button

## 닉네임 입력

front
- Enter 키 입력시 닉네임을 전송한다.
- 전송 버튼을 클릭하면 닉네임을 전송한다.
- 닉네임 input Validation 실패시 에러메세지 출력 함수를 실행한다.

back
- 서버에서 닉네임 validation을 진행한다.
- 검증이 성공하면 단일 방 페이지(Player)로 이동한다.

### 에러메세지 출력
- 페이지 하단에 에러메세지를 출력한다.
- 에러메세지는 3초 후 사라진다.
- 에러메세지 등장과 퇴장은 애니메이션으로 구현한다.

### 닉네임 input Validation
- 닉네임 input의 길이가 0이거나 20bytes 초과시 Validation 실패
- 영어 20자, 한글 10자가 최대
- 통과 여부를 boolean 형태로 return