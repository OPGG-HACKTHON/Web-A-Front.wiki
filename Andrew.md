# 코드 컨벤션

### pr convention

>
> **#issue_name** 에 의해 ~~~ 기능 완료
> 
> ### Major Fix
> //... 내용
>
> ### Minor Fix
> //....내용
>

### code
- styled-component 위치 : import 바로 밑에 선호.
- import 순서 : 내부모듈과 외부모듈 공백으로 구분 (순서는 상관 x)
- 컴포넌트 내의 선언 순서
     1. 변수 : ```let```보다는 ```const```를 위에 선언
     2. 메소드 : 메소드 사이에 공백 사용 / arrow문법 사용 / 함수 선언문들 따로, 호출들 따로
     3. 마운트,언마운트 : deps는 무조건 추가해준다.

<br/>
<br/>



# 스타일 환경 구축

JamPick 서비스 Front-end 스타일 환경 구축 제안서.

<br/>

## Styled-Components의 ThemeProvider 사용

ThemeProvider를 사용해서 ```palette```, ```font-size```, ```font-weight```, ```padding```, ```margin```를 전역 상태로 관리하기


#### /src/styles/theme.js

```javascript
const rem = (size) => `${size / 16}rem`; //반응형 대비를 위해 rem 사용

const palette = {
    black: '#000000',
    white: '#FFFFFF',
    pointColor: '#836EFF',
    //...
};

const fontSizes = {
    small: rem(14),
    medium: rem(16),
    large: rem(18),
    //...
};
const fontWeight = {
    regular: 300,
    medium: 500,
    bold: 600,
    //...
};

const paddings = {
    small: rem(14),
    medium: rem(16),
    large: rem(18),
    //...
};

const margins = {
    small: rem(14),
    medium: rem(16),
    large: rem(18),
    //...
};

const theme = {
    palette,
    fontSizes,
    fontWeight,
    paddings,
    margins,
};

export default theme;
```

<br/>

## app.js에서 ThemeProvider로 감싸고, component에서 사용하기

#### app.js
```typescript
//...
import { ThemeProvider } from 'styled-components';
import theme from './styles/theme';

function App() {
    return (
        <ThemeProvider theme={theme}>
            //...
        </ThemeProvider>
    );
};

export default App;
```

#### component.js
```typescript
//...
import styled from 'styled-components';

const CustomCard = styled.div`
    padding: ${(props) => props.theme.paddings.large};
`;
```

<br/>

## 디자인 시스템 [Storybook](https://storybook.js.org/) 사용하기

- UI 컴포넌트의 효율적인 재사용을 위해 디자인 시스템 사용 제안드립니다.
- ```CRA```를 사용해서 우리 팀에게도 익숙할 것 같습니다.
- 해당 서비스 docs 문서 ([link](https://storybook.js.org/tutorials/design-systems-for-developers/react/ko/introduction/))