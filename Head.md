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


---

### 매주 무슨요일이든 정해서 프론트엔드 회의 진행 (간단한 30분)
* 이번주 어떤 이슈를 클리어하였는지, 어떤 이슈가 목표인지 이슈및 프로젝트 공유
* 에러사항공유
* wiki에 추가해야하는 컨벤션이라던가 규정이 있다면 공유

### 이슈작성
* 필요한 태그 만들기 (진행중, 보류, 새기능, 에러수정 등등...)
* 만드는, 수정하는 기능에 대한 내용 = 제목, 세부적인 기능 = * 어쩌구저쩌구..

### 프로젝트 작성
* 큰 feature기능에 대한 프로젝트를 제작, 관련 이슈들을 프로젝트에 추가

### pr룰
* 관련 기능이모지 pr을 보내는 날짜: pr에 작성된 코드내용에 대한 큰제목
* pr내용은 관련 이슈넘버 추가 및 추가된 기능에 대한 간략한 설명

### 컴포넌트 코드 컨벤션
#### 컴포넌트
* 컴포넌트 이름, 폴더 이름, 파일의 이름은 모두 같게 사용 (ex, component.style.ts, component.tsx, component.type.ts, component.test.tsx, component. stories.ts)이름 명은 마음대로
* import 할 때 중복된 폴더이름을 사용하지 않도록 index.ts 파일을 새로 만들어export 해주도록 제작 or index를 없애고 중복된 폴더이름 사용
* 함수형 컴포넌트로 작성: Context API와 React Hooks를 이용
* 다른 라이브러리의 커스텀 훅스를 적극 이용 (useRouter)
* props가 2개 이상일 땐 type파일을 따로 분리하여 작성   
ex1) `const Carousel: React.FC<ICarouselProps> = ({ title, description }) => {...`   
ex2) `const Carousel: React.FC<{ title: string }> = ({ title }) => {...`   

#### 컴포넌트 내부의 코드 순서
package custom hooks - indent   
state - indent   
custom hooks - indent   
API calls(useFetch) - indent   
handling function - indent   
return TSX   

#### import 양식
* ES Modules를 기본으로 사용하되, export 불가한 파일(예: *.md)에 제한적으로 commonJS require 사용
* import 순서   
// package-things   
// Type   
// Global-State   
// Styled-Components
// Custom-Components (ErrorComponents etc...)       
// Static   
// Lib (Custom-Hooks, libs, etc...)

* import는 최대한 디스트럭쳐링을 통해 가져올 수 있도록

**상대 참조**

* 1단계까지만 허용 (예: `./target/sub`, `../target/sub`)
* 2단계 이상의 참조는 **src 폴더 기준** 절대경로로 기재 (예: `../../target/sub` (X) => `target/sub` (O))
* 절대경로가 1계층일 경우, node_modules와 구별 위해 '/'를 경로 끝에 기재 (예: src/mock의 참조 경로는 'mock/')

#### 일관성   
* 변수명을 일관성 있도록 제작 (상태에 배열이 쓰이면 list, 그냥 배열 데이터는 arr)    
* 컴포넌트를 랜더링해주는 함수일 경우 함수표현식(const functionComponent = () => {})으로 표현
* 유틸 함수의 경우 함수선언식 (function utility() {}) 으로 표현
* 컴포넌트를 객체단위로만 볼 수 있다면 그 역할은 명사로만 표현(컴포넌트 자체에 동사를 넣지 않도록)   
* 타입스크립트를 사용하므로 헝가리안 표기법 사용 금지 (bOpen X, open: boolean O)   
* try / catch 문의 분기점 에는 꼭 err상태를 확인하는 코드 추가, 분기점 확인   
* typescript의 type이 아닌 interface를 사용하여 타입 선언. Enum 은 E..., Interface는 I... 으로 타입명 결정   

#### Type 코드 컨벤션
* 여러 곳에서 사용되는 타입이라면 @type 디렉토리에서 작성 후 사용
* 하위 컴포넌트 혹은 동등한 컴포넌트에 중복되는 타입 코드가 있다면 상위 폴더의 타입 코드를 재활용   
* 아니라면 그냥 그 폴더에 {해당컴포넌트 이름}.type.ts 로 사용 

#### Styled-Component 코드 컨벤션
* 다른 파일에서(component.style.tsx) 컴포넌트 스타일을 만든 후 export
* 스타일 코드가 하나라면 jsx 코드에 inline 으로 추가   
ex) `<div style={{ position: "relative" }}></div>`