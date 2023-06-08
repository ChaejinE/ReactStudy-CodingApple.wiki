# 재렌더링 막기
```js
function Child() {
    console.log("재렌더링");
    return <div>자식임</div>
}
function Cart() {
    let carts = useSelector((state) => { return (state.carts) });
    let dispatch = useDispatch();
    let [count, setCount] = useState(0);

    return (
        <div>
            <Child></Child>
            <button onClick={() => { setCount(count + 1) }}>+</button>
...
```
<img width="261" alt="image" src="https://github.com/ChaejinE/ReactStudy-CodingApple/assets/69780812/814e539e-c488-4212-a730-db510ebff3b9">

- 버튼을 누르면 재렌더링이 되며(useState), 재렌더링 시, 자식들도 재렌더링 된다.
- 자식 컴포넌트가 무거워서 재렌더링 성능에 영향을 미칠 수 있다.

```js
import { useState, memo } from "react";

let Child = memo(function () {
    console.log("재렌더링")
    return <div>자식임</div>
})

...
```
- memo라는 것을 통해 무거운 컴포넌트를 감싸서 재렌더링 상황을 막을 수 있다.
- 특정 상황에서만 재렌더링이 된다.

```js
...

   return (
        <div>
            <Child count={count}></Child>
```
- props가 변할 때만 재렌더링해준다.
- 기존 props와 현재 props의 비교를 통해 재렌더링 되므로 너무 오래걸리는 props에서는 안좋을 수 있으므로 남용하면 안좋다.

# useMemo
```js
import { useState, useMemo } from "react";

function 함수() {
    return 1000000000;
}
function Cart() {
    let result = useMemo(()=>{return 함수()}, [state])
...
```
- 컴포넌트 렌더링 시 1회만 실행한다. (useEffect이랑 거의 동일. 실행 시점만 다름. useEffect는 return 후 실행, useMemo는 return 실행 중에 실행)