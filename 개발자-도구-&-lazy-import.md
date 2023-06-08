# [DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi/related?hl=ko)
- props 확인 가능
- Profilier를 통해 지연 원인 찾을 수 있음

# Redjx DevTools

# lazy import
- Single Page Application : js 파일에 모든 코드가 생긴다.
  - html, css, Big js 파일을 다운로드 받으므로 매우 오래걸릴 수 있다. -> 로딩 시간이 길다.
- js file을 나누고 싶을 때 사용

```js
import { lazy, Suspense } from 'react'
const Detail = lazy(() => import('./routs/Detil.js'));
const Cart = lazy(() => import('./routs/Cart.js'));

...js
   <Suspense fallback={<div>로딩중</div>}>
     <Route ...
        <Detail shoes={shoes}/>
   </Suspense>
```
- App.js
- 필요해질 때 import 해달라는 뜻을 사용할 수 있다.
  - 사이트 발행 시에도 별도 js 파일로 분리된다.
- main page에서 보여줄 필요없는 경우, lazy import 한다.
- 그래도 해당 컴포넌트 로드시 오래 걸려서 흰화면으로 나올 수 있으므로 Suspense 를 사용해 로딩중일 때 보여줄 html을 작성해준다. 