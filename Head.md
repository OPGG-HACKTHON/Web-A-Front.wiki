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
### 관련 코멘트

* 기기별로 호환이 가능한 점도 고려를 해보는게 좋겠네요.
* styled-components에서는 font-size를 스타일로 정하고 적용하는 부분에서 사용하는게 일반적인가요? 저는 사용되는 폰트의 사이즈가 모두 정해져있다면 컴포넌트로 만들어서 사용하는 것도 좋다고 생각합니다.
* reset.css를 적용해보는 것도 괜찮을 것 같습니다.
* 저는 padding이나 margin은 가변성이 커서 굳이 테마에는 적용해주지 않아도 된다고 생각합니다.
* storybook을 react-testing-library와 병행하는게 좋을까요? 아니면 어느 한 개만 선택해서 진행하는게 좋을까요?, storybook 을 사용하신 경험이 있으실까요?