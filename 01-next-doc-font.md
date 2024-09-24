### 목차
- [Next.js의 폰트 설정에 대해](#nextjs의-폰트-설정에-대해)
  - [`Next.js` 에서 폰트 스타일 적용하는 방법](#-nextjs-에서-폰트-스타일-적용하는-방법-)
  - [폰트 정의 파일 사용하는 방법](#-폰트-정의-파일-사용하는-방법)


# 01. Next.js의 폰트 설정에 대해

## 📌 `Next.js` 에서 폰트 스타일 적용하는 방법
### 1) `className` 사용하기
폰트 객체에서 제공하는 className 을 HTML 요소에 적용한다.
```html
<p className={inter.className}>Hello, Next.js!</p>
```
<br/>

### 2) `style` 객체 사용하기
인라인 스타일을 적용할 때 유용하며, 폰트 객체의 style 속성을 사용한다.
```html
<p style={inter.style}>Hello</p>
```
<br/>

### 3) CSS 변수 사용하기
외부 CSS 파일에서 스타일을 정의하고 싶을 때 유용하다.
- 폰트를 불러올 때 variable 옵션을 설정한다.
  ```typescript
  import { Inter } from 'next/font/google'
  import styles from '../styles/component.module.css'

  const inter = Inter({
    variable: '--font-inter',
  })
  ```

- 폰트를 적용하고 싶은 요소의 부모 요소에 variable 클래스를 설정한다.
  ```html
  <main className={inter.variable}>
    <p className={styles.text}>안녕하세요</p>
  </main>
  ```

- CSS 파일에서 변수를 사용하여 스타일을 정의한다
  ```css
  .text {
    font-family: var(--font-inter);
    font-weight: 200;
    font-style: italic;
  }
  ```
<br/>

### 요약
- `className` : 간단하게 폰트만 적용하고 싶을 때
- `style` : 인라인 스타일이 필요할 때
- `CSS 변수` : 더 복잡한 스타일링이 필요하거나 외부 CSS 파일을 사용할 때

<br/>

## 📌 폰트 정의 파일 사용하는 방법
`localFont`나 `GoogleFont` 함수를 호출할 때마다 폰트가 하나의 인스턴스로 호스팅된다.

같은 폰트를 여러 곳에 사용해야 한다면, 한 곳에서 로드하고 필요한 곳에서 가져와 사용하는 것이 효율적이다.

### 1) 폰트 정의 파일 만들기
```typescript
import { Inter, Lora, Source_Sans_3 } from 'next/font/google'
import localFont from 'next/font/local'
 
// 가변 폰트 정의
const inter = Inter()
const lora = Lora()

// 비가변 폰트의 두 가지 두께 정의
const sourceCodePro400 = Source_Sans_3({ weight: '400' })
const sourceCodePro700 = Source_Sans_3({ weight: '700' })

// 로컬 폰트 정의
const greatVibes = localFont({ src: './GreatVibes-Regular.ttf' })
 
export { inter, lora, sourceCodePro400, sourceCodePro700, greatVibes }
```
<br/>

### 2) 정의된 폰트 사용하기
```typescript
import { inter, lora, sourceCodePro700, greatVibes } from '../styles/fonts'
 
export default function Page() {
  return (
    <div>
      <p className={inter.className}>Hello world using Inter font</p>
      <p style={lora.style}>Hello world using Lora font</p>
      <p className={sourceCodePro700.className}>
        Hello world using Source_Sans_3 font with weight 700
      </p>
      <p className={greatVibes.className}>My title in Great Vibes font</p>
    </div>
  )
}
```
<br/>

### 3) 경로 별칭 설정하기
- 폰트 정의 파일에 쉽게 접근하기 위해 `tsconfig.json` 파일에서 경로 별칭을 설정할 수 있다.
  ```json
  {
    "compilerOptions": {
      "paths": {
        "@/fonts": ["./styles/fonts"]
      }
    }
  }
  ```
- 다음과 같이 쉽게 불러올 수 있다.
  ```typescript
  import { greatVibes, sourceCodePro400 } from '@/fonts'
  ```

<br/>

---


### 참고
[🔗 Next.js 공식 문서 - font](https://nextjs.org/docs/pages/api-reference/components/font#applying-styles)
