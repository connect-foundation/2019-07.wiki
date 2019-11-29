# 기술 공유 문서

프로젝트를 진행하면서 다른 팀과 공유할 만한 기술을 적는 문서

<details><summary> <h3>our github flow - 조찬기</h3> </summary>

## our github flow

기존의 git flow의 branch 구성은 다음과 같다

1. 메인 브랜치(Main branch)
2. 피처 브랜치(Feature branch) 또는 토픽 브랜치(Topic branch)
3. 릴리스 브랜치(Release branch)
4. 핫픽스 브랜치(Hotfix branch)

일반적으로 팀원은 피처브랜치에서 작업하고, merge하는 구조.

아쉬웠던 점

1. 복잡하다.
2. 각자 저장소를 fork해서 작업하고 싶은 경우 어떻게 해야하지?
3. 코드 리뷰는 어떻게하지?

회의 결과

1. 차라리 github flow를 사용하자!
2. github에서 Pull Request라는 좋은 기능이 있는데... 적용해볼까?
3. 배포도 일주일에 한번 이상은 할텐데...

그래서 github flow를 수정해서 적용하기로 했습니다.

### our git-flow

> github-flow 기반으로 상황에 맞게 개조해서 사용함.

[링크](https://github.com/connect-foundation/2019-07/wiki/branch-strategy)

정리하자면

1. 코드리뷰를 위해 PR을 사용한다.
2. 각자의 개인 repo에서 connect_repo로 PR을 날리고, 리뷰하고 merge한다.
   - 이렇게 하면 원격 원본 저장소 connect_repo에는 feature branch가 남지 않는다.
3. 각자 connect_repo의 develop을 주기적으로 pull 해온다.

이렇게 하면 PR 잔디도 찍히고 좋네!

</details>

### [CSS 3D - 오창영](https://github.com/connect-foundation/2019-07/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B3%B5%EC%9C%A0%5D-CSS-3D)

<details><summary><h3>유효성 검사를 좀 더 간편하게! express-validator (이수정)</h3></summary>

- [express-validator(npm)](https://www.npmjs.com/package/express-validator)
- [express-validator(getting-started)](https://express-validator.github.io/docs/)

express에서 쓸 수 있는 유효성 검사 모듈이에요. 미들웨어나 API 형태로도 활용이 가능하고, 유효성 검사 뿐만 아니라 tokenizer처럼 활용될 수 있습니다! [validator.js](https://github.com/validatorjs/validator.js)를 활용해 좀 더 편리하게 제작되었다고 해요.

#### 저희는 원래 유효성 검사를 이렇게 해봤어요

```javascript
function checkJsonHasKeys(body, keys) {
  return !keys.find((element) => body[element] === undefined);
}
```
위 함수를 만들어서, `req.body`에 원하는 형태의 `element`들이 있는지 확인하는 방식이었죠!

#### 코드리뷰 덕분에..
![image](https://user-images.githubusercontent.com/42017052/69845025-46d40480-12b2-11ea-8140-7e164a4784cc.png)

리뷰어님 덕분에 이렇게 좋은 모듈이 있다는 것을 알게 되었습니다. 그리고 바로 api 리팩토링을 시작한 4주차, 드디어 모듈을 통해서 유효성 검사를 깔끔하게 할 수 있었어요. 얼만큼 깔끔해졌는지는 아래를 확인해보세요 :) 


#### 어떻게 바뀌었나요?
##### 원래는 이렇게 체크하던 코드가

```javascript
if (!roomNumber || roomNumber.length !== 6 || /[^0-9]/.test(roomNumber))
```

##### 이렇게 바뀌었습니다!

```javascript
  await check('roomNumber')
    .trim()
    .isLength(6)
    .bail()
    .isNumeric()
    .run(req);
```

코드는 좀 길어보이지만, 좀 더 명확한 형태로 확인할 수 있게 되었어요!

`trim()`을 통해 roomNumber에 공백이 있다면 자르게 되고, 이 이후에 roomNumber는 공백이 잘린 채로 넘어가게 되서, 다음 미들웨어에서도 활용할 수 있어요.

`isLength(6)`! 딱 봐도 길이가 6글자인지 확인하는 구문인 것 같죠? `{min: 0, max: undefined}`와 같이 최소 최대 값도 지정할 수 있습니다.

`bail()`은 여기서 만약 에러가 떴다면, 다음 검사를 하지 않겠다는 뜻이에요. 좀 더 빨리 에러를 확인할 수 있게 된답니다 👍 

`isNumeric()`은 숫자 형태가 맞는지를 확인해요. string으로 들어왔더라도, 그 string이 숫자인지 확인해주기 때문에 별도의 처리를 해주지 않아도 되는 편리함이 있었습니다..!  

___

여러분도 유효성 검사를 할 필요가 있다면, express-validator를 사용해보세요! 

더 많은 유효성 검사 함수들은  [공식 문서](https://express-validator.github.io/docs/)에서 확인하실 수 있습니다 :) 

validator로의 리팩토링 과정을 확인하시고 싶으시면 [#78 Refactor: api 형태 변경](https://github.com/connect-foundation/2019-07/pull/78/commits/1b904bc7a359247c7916085465633e62051f18f5)으로 구경오세요 🤭
</details>