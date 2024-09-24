# Next.js + Tailwind의 폰트 설정에 대해

### 목차
- [Next.js의 폰트 설정에 대해](#nextjs의-폰트-설정에-대해)
  - [`Next.js` 에서 폰트 스타일 적용하는 방법](#-nextjs-에서-폰트-스타일-적용하는-방법-)
  - [폰트 정의 파일 사용하는 방법](#-폰트-정의-파일-사용하는-방법)
- [폰트 설정 적용하기](#02-폰트-설정-적용하기)
  - [`tailwind` 와 함께 사용하기](#2-1-tailwind-와-함께-사용하기)
  - [프로젝트에 적용하기](#2-2-프로젝트에-적용하기)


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


# 02. 폰트 설정 적용하기
- 프리텐다드 폰트 파일 다운로드 : [Pretendard.woff2](https://noonnu.cc/font_page/694)

## 2-1. tailwind 와 함께 사용하기
`next/font` 는 구글 폰트 또는 로컬 폰트를 쉽게 가져와서 사용할 수 있는 기능이다.

`next/font`는 Tailwind CSS 와 함께 사용할 때는 **CSS 변수를 활용**한다.
<br/>

### Tailwind CSS와 next/font 연동하기
```typescript
import { Inter } from 'next/font/google'
 
const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter', // CSS 변수명을 '--font-inter'로 지정
})
 
export default function MyApp({ Component, pageProps }) {
  return (
    // ${inter.variable}은 CSS 변수 적용
    <main className={`${inter.variable} font-sans`}>
      <Component {...pageProps} />
    </main>
  )
}
```
- CSS 변수 설정
  - variable 옵션을 통해 폰트의 CSS 변수명을 `--font-inter`로 지정한다.
  - 이 변수는 나중에 Tailwind 설정에서 사용된다.

- `<main>` 태그에서 ${inter.variable}을 사용
  - CSS 변수 --font-inter를 HTML에 추가합니다. 이렇게 하면 폰트 정보를 HTML에서 사용할 수 있게 된다.

- `font-sans`
  - Tailwind에서 설정한 폰트 패밀리(이 경우 sans 폰트 패밀리)를 적용하는 것이다.
  - 나중에 Tailwind 설정에서 sans가 var(--font-inter)을 참조한다.

```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['var(--font-inter)'],  // sans 폰트 패밀리를 --font-inter로 설정
        mono: ['var(--font-roboto-mono)'], // mono 폰트 패밀리도 CSS 변수를 사용할 수 있음
      },
    },
  },
};
```

### 요약
1. `next/font`로 폰트를 가져오고 CSS 변수를 생성(variable 옵션 사용)
2. CSS 변수를 HTML 문서에 적용하려면 `${inter.variable}`처럼 클래스명에 포함시켜서 추가
3. Tailwind 설정 파일에서 fontFamily를 확장하여, `font-sans`나 `font-mono` 같은 클래스를 해당 CSS 변수와 연결
4. `font-sans` 클래스를 사용하면, 설정된 Inter 폰트가 적용됨

<br/>

## 2-2. 프로젝트에 적용하기
### Tailwind CSS 설정 파일 수정
Tailwind 에서 폰트 패밀리를 사용할 수 있도록 변수명을 지정해준다.
```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  theme: {
    extend: {
      fontFamily: {
        pretendard: ['var(--font-pretendard)'],
      },
    },
  },
};
```

- `pretendard`
  - tailwind 에서 사용할 클래스 명을 정의하는 것으로 임의로 지정해준 이름이다.
  - 폰트 파일의 이름과 일치할 필요는 없다.

- `['var(--font-pretendard)']`
  - tailwind 가 이 변수를 참조할 수 있도록 설정

<br/>

### 폰트 파일 추가 및 로드
`next/font/local` 에서 `localFont` 함수를 가져온다.
```typescript
import localFont from 'next/font/local'

const pretendard = localFont({
  src: '../fonts/PretendardVariable.woff2',
  display: 'swap',
  weight: '45 920',
  variable: '--font-pretendard',
})
```
- localFont 함수
  - 로컬 폰트 파일을 로드하는 데 사용된다.
  - `display: 'swap'`
    - 폰트가 로드되는 동안 시스템 폰트를 사용하다가 로드가 완료되면 Pretendard로 교체한다.
    - 사용자 경험 개선 가능!
  - `weight: '45 920'`
    - 폰트의 가용 가중치 범위를 지정한다.
    - 45에서 920까지의 가중치를 사용할 수 있다.
  - `variable: '--font-pretendard'`
    - CSS 변수의 이름을 지정하며, Tailwind 설정에서 참조된다.

<br/>

### `layout.tsx` 에 폰트 적용
```typescript
export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode
}>) {
  return (
    <html lang="ko">
      <body className={`${pretendard.variable} font-pretendard`}>
        {children}
      </body>
    </html>
  )
}
```
- `${pretendard.variable}`
  - 로컬 폰트 정보를 담고 있는 변수
  - CSS 변수 `--font-pretendard`를 활성화시켜주는 역할을 한다.
  - 즉, `localFont` 함수에서 생성된 CSS 변수를 Next.js 에서 직접적으로 사용하기 위해 클래스명으로 설정해주는 것이다.

- `font-pretendard`
  - 이 변수를 참조하여 폰트를 적용하기 위한 Tailwind 클래스이다.
  - `font-pretendard` 클래스가 Tailwind 설정의 `--font-pretendard` 변수를 참고하도록 설정한다.
  - 이 클래스를 사용하면 Tailwind가 해당 요소에 `font-family: var(--font-pretendard)`를 적용한다.

<br/>

---

### 참고
[🔗 Next.js 공식 문서 - font](https://nextjs.org/docs/pages/api-reference/components/font#applying-styles)
[🔗 블로그 : Next.js LocalFont 적용하기](https://velog.io/@pmthk__/Next.js-LocalFont-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-feat.-Pretendard)