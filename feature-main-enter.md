# 메인 페이지/입장

## 방 번호 입력

front
- 방 번호를 입력하는 input tag
- 입장하는 button

back
- 서버로 방 번호를 전송한다.
- 서버로부터 해당 번호의 방이 열려있는지 여부를 boolean 형태로 응답 받는다.
- 방이 열려있다면 닉네임 설정 페이지로 이동한다.
- 방이 열려있지 않다면 에러메시지 출력 함수를 실행한다.
- 방 번호 input Validation을 통과시 서버로 방 번호 전송 함수를 실행한다.

## 방 번호가 유효한지 확인

back
- 방 번호 input의 value가 6자리 숫자가 아닌 경우 Validation 실패
- 통과 여부를 boolean 형태로 return

``` javascript
const ROOM_NUMBER_LENGTH: number = 6;
function validateRoomNumber(input): boolean{
    return input.value.length === ROOM_NUMBER_LENGTH;
}
```

## 방 번호가 유효하지 않을 때

front
- 에러 Type에 따라 에러메세지를 출력한다.
- 페이지 하단에 에러메세지를 출력한다.
- 에러메세지는 3초 후 사라진다.
- 에러메세지 등장과 퇴장은 애니메이션으로 구현한다.