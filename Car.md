## 스타일 환경

- `styled-components` 의 ThemeProvider 사용

`src/style/theme.ts`

```ts
const devides = {
  mobile: 500,
  tablet: 768,
  desktop: 1200
}

const colors = {
  white: {
    100: “#ffffff”
  }
}
// 그 밖의 폰트 사이즈 등등
…
```

이후 `_app.tsx` 에서 ThemeProvider로 적용

`component` 에서 사용하기

```tsx
import styled from “styled-components”

const Example = styled.div`
  font-size: ${({ theme }) => theme.fontSize.big };
`
```
props로 테마 받아서 처리

## 다국어 처리

- [react-intl](https://techoi.github.io/posts/react-intl) (다른 패키지와의 비교 포함)


# 컨벤션

## style

component 파일에 정의 및 사용

```jsx
import styled from "styled-components";

const Component: React.FC = () => {
...
}

const ComponentWrapper = styled.div`

`;

export default Component;
```

공통적으로 사용되는 부분이 있다면,

style/Test.ts

```ts
export const TestComponent = styled.div``;
```

외부 컴포넌트에서
```tsx
import { TestComponent } from "style/Test";

...

const Test2 = styled(TestComponent)`

`;
```

로 사용.

## 코드

상수
`const dispatch = useDispatch()` 등 hooks
함수 정의
useEffect
return 부분

순서 사용

## config

jsconfig || tsconfig 에서 기본 경로를 src 로 설정

import 할 때 "hooks/Test"; 로 import 되도록 설정.

상위 경로 2개 초과 시 ? ("../../" 를 초과) "components/Test" 로 import

