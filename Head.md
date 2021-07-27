### 문자
* react-intl 라이브러리를 사용해서 제작 or string객체 파일을 만들어서 조작 => strings 파일에 문자열을 모아 사용하면 될 듯.
* react-intl 사용법: https://code-masterjung.tistory.com/58
* 폰트 관련 자료 https://spoqa.github.io/spoqa-han-sans/ko-KR

### 스타일 코드 
#### styled-component Global-Theme사용하기 : https://styled-components.com/docs/api#themeprovider
* theme객체를 만들어 사용 ex)
```javascript
const theme = {
  grayScale: {
    50: "#ffffff",
    100: "#dfdfdf",
    200: "#c1c1c1",
    300: "#a5a5a5",
    400: "#8b8b8b",
    500: "#6f6f6f",
    600: "#555555",
    700: "#3d3d3d",
    800: "#242424",
    900: "#000000",
  },
....
```
* 색상은 모두 6진수로 표현
* fontWeight는 모두 숫자로 표현
* font컴포넌트를 각자 제작 ex
```javascript
const display3 = styled.span`
...스타일스타일~
`
```
* 혹은 Typography컴포넌트에 props를 받아서 제작
```javascript
const text1 = ~
const text2 = ~

const Typography = ({variant}) => {
switch(variant)
 case "text1"
   return text1
...
}
```