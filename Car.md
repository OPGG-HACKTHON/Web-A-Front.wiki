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