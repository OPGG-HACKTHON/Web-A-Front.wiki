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

해당 컴포넌트에서 props 타입을 인터페이스로 정의, 중복되는 경우 types/ 폴더에 생성 후 export

```tsx
import React from "react";

interface IComponentProps {
  children: React.ReactNode;
};

const Component: React.FC<IComponentProps> ({ children }) => {
...
```

인터페이스 네이밍은 앞에 I, enum은 E 붙이기

axios는 모듈화를 통해 커스터마이징, interceptor를 이용하여 토큰 자동 추가 및 갱신

순서

1. 상수
2. `const dispatch = useDispatch()` 등 hooks
3. 함수 정의
4. useEffect
5. return 부분

순서 사용

## config

jsconfig || tsconfig 에서 기본 경로를 src 로 설정

import 할 때 "hooks/Test"; 로 import 되도록 설정.

상위 경로 2개 초과 시 ? ("../../" 를 초과) "components/Test" 로 import

