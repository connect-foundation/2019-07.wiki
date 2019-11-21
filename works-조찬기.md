# 제가 맡았던 기능들

## 작성자 : 조찬기

<a href="https://github.com/changicho">
  <img src="https://avatars1.githubusercontent.com/u/38618187?s=460&v=4" width="100px;" alt="changicho"/>
</a>

[GitHub](https://github.com/changicho)

## week1

> 1주는 개발 작업이 따로 이루어 지지 않았습니다.

1. 그라운드 룰 문서 초안 작성

   - commit convention 결정 및 문서 작성
   - git branch 전략 결정 및 가이드 작성

팀의 규칙을 정하는 작업을 했습니다.

commit convention의 경우 기존에 사용하던 Udacity의 가이드 라인을 변형해 제작했습니다.

가장 고려했던 부분은 atomic한 commit 단위를 유지하는 것과 이유를 꼭 한줄 적게 하는 것이였습니다.

commit의 단위가 atomic 해야 코드리뷰 시 보기 편할 것이고, commit에 이유를 적는 습관을 들이면 왜 그렇게 코딩을 했는지 스스로 되집어보는 계기가 되기 때문입니다.

## week2

> API 작성 양식을 정하고, 메인페이지 부분의 view와 API를 담당했습니다.

### front

1. 방 번호 입력 페이지 제작
2. 닉네임 입력 페이지 제작

### back

1. 방 번호 검사 API 제작
2. 닉네임 검사 API 제작
3. inMemory 설계

메인 페이지 부분을 담당해서 개발했습니다.

방 번호 입력과 닉네임 입력에 대한 validation을 정하고, 앞으로 제작하는 API의 규칙을 정했습니다.

API는 주석 정보를 제공했으며, 주석의 양식은 apidoc으로 통일했습니다.

API 호출 시 req.body의 key가 존재하는지 검사하는 safe guard를 구현했습니다.

## week3

> 네이버 oauth 로그인 기능을 담당했습니다.

### front

1. 네이버로 로그인 페이지 제작
2. 네이버로 로그인 후 프로필 API에서 정보를 가져오는 빈 페이지 추가

### back

1. 네이버 로그인 후 가져온 access_token으로 프로필 API를 호출하는 API 추가
