# code convention

> air-bnb guide line 을 바탕으로, clean code 철학을 추가

모든 규칙은 서로를 배려하고 이해하기 위해 존재한다!

## 개요

### 철학

모든 코드는 다른 사람이 봐도 이해할 수 있도록 작성하는 것을 목표로 한다.

### base

Airbnb JavaScript 스타일 가이드를 참고한다.

아래 세부 내용에 나와있지 않은 내용은 Airbnb의 가이드 라인을 참고한다.

## 세부 사항

### 탭 사이즈

size : 2
\t을 사용하지 않고 space로 사용한다.

### 한 줄의 최대 길이

80자로 제한한다.

vscode의 prettier 설정으로 통일하도록 한다.

### naming convention (변수, 함수 명)

- 변수, 함수, 인스턴스 : camelCase
- class와 constructor : PascalCase

함수의 경우는 동사+명사의 구성으로 한다.

#### 길이

글자의 길이는 20자 이내로 제한한다.

4 단어 이상이 들어가거나 부득이하게 20자 이상이 되는 경우는 상의 후 결정한다.

#### flag

boolean의 경우는 조동사+종류 로 구성된다.

- isNum
- hasNum

#### 약칭

약어는 사용하지 않는다

- idx > index
- cnt > count
- arr > array
- 2 > to

명칭의 길이가 길어져 약어가 필요한 경우는 상의한다.

### 최대 tab depth 제한

tab의 최대 depth는 4로 설정한다.

```javascript
function func(){
  // tab 1
  if(){
    // tab 2
    array.reduce((pre,cur)=>{
      // tab 3
      if(cur == status){
        // tab 4
```

이 이상으로 depth가 깊어지는 경우는 함수로 나눌 수 있도록 한다.

### 주석 규칙

한줄은 //로 적고 그 이상은 /\*\* \*/로 적는다.

```javascript
// 한줄 주석

/**
 * 여러줄
 * 주석
 */
```

#### 함수 주석

back end에서 공통적으로 사용하는 함수의 경우 모듈화를 통해 하나의 파일로 관리한다.

하나의 파일의 시작 부분에 주석으로 상세 내용을 작성한다.

- 함수의 전체 기능에 대한 설명
- 함수의 각 인자에 대한 설명
- type : Object인지 원시 값인지
- 역할

### {} 괄호 묶음

#### if 문 실행문이 한줄일때

반복문, 함수의 탈출문의 경우는 한줄로 작성하는 것을 원칙으로 한다.

다만 부득이하게 두 줄 이상이 되는 경우는 주석으로 표기한다.

탈출문의 경우 new line으로 구별을 해준다.

```javascript
if (trigger) return;

// ... 코드 진행
```

#### (arguments) 이후 {}, \n{} 유무

아래의 방법으로 통일한다.

```javascript
function func() {
  // ...
}
```

### magic number 지양

magic number나 문자열을 비교할 경우가 있는 경우 constant.js를 사용한다.

다음과 같이 사용한다.

```javascript
const LEFT = ‘left’;

if(dir === LEFT) {
  // ...
}

// 아래와 같은 경우는 금지한다.
if(direction === ‘left’)
```

예시) 에러 메시지를 반환할 필요가 있는 경우

- constant.js에 상수를 대문자로 생성한다.
- const 어쩌구\_ERROR_MESSAGE = ‘어쩌구에 실패했습니다’;

### else if 줄이기

불가피한 경우를 제외하고는 else if를 사용하지 않는다.

if문을 여러번 사용해서 구현하는 것을 지향한다.

(조건 만족하면 내부 처리 후 return으로 else if를 구현한다)

### arrow function

테스트가 필요한 기능이면 arrow를 사용하지 않는다.

간단한 경우 arrow를 사용한다.

### 함수 인자 최대 갯수 제한

함수 인자로 변수를 선언하는 것은 3개 까지 가능하다.

```javascript
function foo(x, y, z);

// 4개 부터는 객체로 묶어서 보낸다.
function foo(object);
```

### Promise

promise는 지양한다.

다만 로직을 짜는데 있어 promise를 불가피하게 사용한 경우

- 주석으로 promise를 썻음을 표시하고 (line number 표시) commit의 why에 이유를 적는다.

다른 인원은 code review시 promise를 중점적으로 review 한다.

### 데이터베이스 구성

#### 데이터 베이스 이름 (스키마)

Database Profile 이름을 의미한다.

데이터베이스 명은 영어 대문자로 구성한다.

길이는 8자 이내로 구성한다.

#### 테이블

테이블은 영어 대문자로 구성한다.

"대분류 구분\*의미있는 테이블명"의 형태를 따른다.

단어와 단어 사이를 이을 때는 '\*'를 이용한다. (snake 표기법과 유사함)

최대 3단어까지 사용할 수 있다.

각 단어의 최대 길이는 8자 이내로 구성한다.

길이는 26자 이내로 구성한다.

#### 칼럼

column명은 snake표기법을 따른다.
"의미있는 컬럼명\_접미사"의 형태를 따른다
컬럼의 성질을 나타내는 접미사를 사용한다.
(사용하는 데이터의 타입을 나타내는것이 아님에 유의한다)
접미사 list

- CNT : count 조회수 등의 count에 사용된다.
- DT : date 날짜인 경우를 나타낸다.
- FK : foreign key를 나타내는데 사용한다.
- FL : flag 0, 1로 구성된 상태를 나타낸다.
- ID : id 계정 등의 아이디를 나타낸다.
- NM : name 이름, 별명 등 식별 가능하며 중복이 가능한 문자열 나타내는 데 사용한다.
- NO : number 나이, 휴대폰 번호 등 숫자를 나타낸다.
- ORD : order 정렬에 사용되는 index를 나타낸다.
- PK : primary key를 나타내는데 사용한다.
- ST : status 회원의 등급, 성별 등의 상태를 나타낸다.

(WARN_UNRECOGNIZED_ELEMENT: PAGE_BREAK)

# 참고 자료

## reference

[air-bnb guide line](https://github.com/tipjs/javascript-style-guide)
[w3schools](https://www.w3schools.com/js/js_conventions.asp)
[google](https://google.github.io/styleguide/jsguide.html)

## vsCode 확장 모듈

[eslint + prettier](https://velog.io/@velopert/eslint-and-prettier-in-react)
[eslint + react](https://playon.tistory.com/27)
