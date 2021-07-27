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
…
```

이후 `_app.tsx` 에서 적용