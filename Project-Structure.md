# 폴더 구조에 대한 고민
## Next.js의 폴더 구조 전략
폴더 구조에 정답은 없지만 프로젝트에 적합한 전략을 선택하고 일관성을 유지하는 것이 좋다.

### 1. `/app` 폴더 외부에 프로젝트 파일 저장
app 폴더는 라우팅 목적으로만 사용하고, 이외의 폴더는 루트 디렉토리에 위치하는 방법이다.
```
📁 app
  ├── 📄 layout.tsx
  ├── 📄 page.tsx
  └── (페이지 관련 폴더들)
📁 components
📁 lib
📁 store
```
<br/>

### 2. `/app` 폴더 내부에 프로젝트 파일 저장
모든 프로젝트 코드들을 app 폴더 안에 위치하는 방법이다.
```
📁 app
  ├── 📁 components
  ├── 📁 lib
  ├── 📁 store
  ├── 📄 layout.tsx
  ├── 📄 page.tsx
  └── (페이지 관련 폴더들)
```

### 3. `/app` 안에 기능 또는 경로별로 프로젝트 파일 분할
다른 컴포넌트와 공유되는 코드들은 app 의 루트 디렉토리에 두고, 이를 사용하는 라우트 세그먼트 안에 구체적인 코드를 위치하는 방법이다.
```
📁 app
  ├── 📁 components
  ├── 📁 lib
  ├── 📁 store
  └── 📁 dashboard
      ├── 📁 components
      ├── 📄 page.tsx
      └── 📁 analytics
          └── 📄 page.tsx
```

## 기능 분할 설계(Feature-Sliced Design, FSD) 아키텍처
FSD 는 애플리케이션을 기능 단위로 프로젝트를 구조화하는 방법론이다. 각 기능들을 독립적인 슬라이스로 나누어 관리하여 코드의 가독성과 유지보수성을 향상시킬 수 있다는 장점이 있다. 하지만 다른 아키텍처들에 비해 진입 장벽이 높고, 팀원들이 이 개념을 숙지하고 있어야한다.<br/><br/>
소규모 프로젝트에서는 오히려 복잡성을 증가시킬 수 있으므로 대규모 프로젝트에서 폴더 관리를 위해 사용하는 것이 좋다.<br/>

![image](https://github.com/user-attachments/assets/a1c8060c-6dfe-4837-942e-18d281153930)

### 최상위 디렉토리 `Layers`
```
📁 src/
  ├── 📁 app/
  ├── _📁 processes/ (사용하지 않음)_
  ├── 📁 pages/
  ├── 📁 widgets/
  ├── 📁 features/
  ├── 📁 entities/
  ├── 📁 shared/
```
- **app** : 애플리케이션의 진입점.
  - 프로바이더, 라우터, 전역 스타일, 전역 타입 선언 등
  - `src/app/index.tsx`, `src/app/store.ts`, `src/app/routes.ts`
- **pages** : 라우팅 페이지
- **widgets** : 독립적인 기능 및 재사용 가능한 UI
  - `src/widgets/Header`, `src/widgets/AdBlock`, `src/widgets/ProductList`, `src/widgets/ProductDetails`
- **features**(선택적) : 기능 구현과 관련
  - 좋아요 기능, 리뷰 작성 기능 등
  - `src/features/LoginForm`, `src/features/product/SortByDropDown`, `src/features/ChangeTheme`, `src/features/AddToWishlist`
- **entities**(선택적) : 도메인 객체와 관련된 로직
  - 사용자, 리뷰, 댓글 등
  - `src/entities/product/ProductCard/`
- **shared** : 비즈니스 로직에 종속되지 않은 프로젝트 전반에서 사용되는 재사용 가능한 컴포넌트 및 유틸리티
  - axios 설정, 애플리케이션 설정 등
  - `src/shared/ui/Button`
<br/>

![image](https://github.com/user-attachments/assets/d985b53c-3990-4cd1-a045-2ee994aede8e)<br/>
기능 분할 설계는 계층 구조를 이루고 있다.<br/>
상위 레이어에서는 하위 레이어를 import 할 수 있지만, 하위 레이어에서는 상위 레이어의 기능을 import 해서 사용할 수 없다.<br/><br/>
예를 들어서 entities 레이어는 features 레이어의 기능을 사용할 수 없다.<br/>
이에반해 shared 레이어는 어떤 레이어의 기능을 사용할 수 없지만 모든 레이어에서 사용된다. 즉, 계층 구조가 낮을 수록 더 많은 곳에서 사용된다.<br/>

### 도메인별로 그룹화하는 `Slice`

각 레이어에는 슬라이스라는 하위 디렉토리가 있다. 슬라이스는 비즈니스 도메인 별로 그룹화한다.<br/>
슬라이스는 디렉토리 내에서 그룹을 지을 수는 있지만 다른 슬라이스와 참조되어선 안 된다.<br/>

```
📁 src/
  ├── 📁 app/
  ├── 📁 pages/
       ├── 📁 home/
       ├── 📁 profile/
  ├── 📁 widgets/
       ├── 📁 header/
       ├── 📁 productList/
       ├── 📁 catalog/
  ├── 📁 features/
       ├── 📁 user/
       ├── 📁 auth/
       ├── 📁 favorites/
  ├── 📁 entities/
       ├── 📁 user/
       ├── 📁 product/
  ├── 📁 shared/
       ├── 📁 hooks/
       ├── 📁 utils/
```
<br/>

### 슬라이스가 세분화 된 `Segments`
세그먼트는 코드의 목적에 따라 슬라이스 내에서 코드를 세분화한 것이다. 팀 문화에 따라서 구성과 이름이 변경될 수 있다.
- **api** : 서버 요청
- **ui** : 슬라이스의 UI 컴포넌트
- **model** : 비즈니스 로직, state와 상호작용
- **lib** : 슬라이스 내에서 사용되는 보조 기능, 유틸리티 함수
- **config** : 슬라이스에 필요한 구성값(거의 사용하지 않음)
- **consts** : 상수
<br/>

```
📁 src/
├── 📁 features/
│   ├── 📁 cart/
│   │   ├── 📄 index.js 
│   │   ├── 📁 ui/
│   │   ├── 📁 model/
│   │   └── 📁 api/
```

### Public API

`Public API`는 `index.js` 또는 `index.ts` 파일을 통해 슬라이스나 세그먼트의 기능을 export 하여 사용자가 쉽게 import 할 수 있도록 도와준다. 이때 index.js 또는 index.ts 파일은 **진입점** 역할을 한다.<br/>
슬라이스 내부 구조를 직접 import 할 수 없고 진입점을 통해서만 import 할 수 있다. 즉, 필요한 기능은 **index.js 또는 index.ts 에서만 import**를 해야한다.<br/>
이를 통해 코드의 가독성과 재사용성을 높이며 **캡슐화**를 촉진할 수 있다.<br/>

```javascript
import { AddCartButton} from "./features/Cart/ui/AddCartButton" // ❌ 슬라이스 내부 구조를 직접 import 하지 말아야한다.
import { AddCartButton} frin "./features/Cart" // ✅ Public API를 사용하여 import
```

### Next.js와 FSD의 충돌
Next.js와 FSD를 함께 사용하는 추세가 증가하고 있다. 하지만 Next.js 에서 FSD 는 잘 작동하지만 두 가지 측면에서 충돌이 일어난다.<br/>
- `pages` layer 에서 파일 라우팅
- Next.js 안에서 `app` layer와 충돌하거나 부재
<br/>

> **`pages` layer 에서 FSD와 Next.js(페이지 라우터) 간의 충돌**

Next.js의 페이지 라우터의 경우 `pages` 폴더를 사용하여 경로를 정의한다. 이것은 FSD 개념에 해당하지 않는다. 따라서<br/>
1. **`pages` 폴더를 프로젝트의 루트 디렉토리로 이동한다.(추천)**
  - FSD `pages`를 Next.js `pages` 폴더로 가져오는 방법이다.
  - 이 방법은 FSD 구조를 src 폴더 내에 저장할 수 있는 방법이다.
    ```
    ├── 📁 pages              # NextJS pages folder
    ├── 📁 src
    │   ├── 📁 app
    │   ├── 📁 entities
    │   ├── 📁 features
    │   ├── 📁 pages          # FSD pages folder
    │   ├── 📁 shared
    │   ├── 📁 widgets
    ```
<br/>

2. FSD 구조에서 `pages` layer의 이름을 바꾼다.
```
├── 📁 app
├── 📁 entities
├── 📁 features
├── 📁 pages              # NextJS pages folder
├── 📁 views              # Renamed FSD pages folder
├── 📁 shared
├── 📁 widgets
```
<br/>

> Next.js 에 `app` 폴더가 없다

Next.js 13버전 이하에서 `app` 폴더가 없고, 대신 `_app.tsx` 파일이 존재한다.<br/>
- pages/_app.tsx 파일에 기능을 import
Next.js에 `app` 폴더가 없는 문제를 해결하기 위해 `app` layer 안에 App 컴포넌트를 만들어 이것을 pages/_app.tsx 로 import 할 수 있다.
  - `app/providers/index.tsx`
    ```typescript

    const App = ({ Component, pageProps }: AppProps) => {
      return (
        <Provider1>
          <Provider2>
            <BaseLayout>
                <Component {...pageProps} />
            </BaseLayout>
          </Provider2>
        </Provider1>
      );
    };

    export default App;
    ```
  - `pages/_app.tsx`
    ```typescript
    import 'app/styles/index.scss'

    export { default } from 'app/providers';
    ```
<br/>

> Next.js `App Router` 다루기

App Router 에서는 `pages` 폴더 대신에 `app` 폴더를 라우팅에 사용하면 된다. FSD 원칙을 준수하려면 위의 경우와 마찬가지로 Next.js의 `app` 폴더를 다뤄야한다.<bar/>

Next.js 의 `app` 폴더를 루트 디렉토리로 이동하고, FSD `pages`를 Next.js `app` 폴더로 가져오는 방법이다. 이 방법은 FSD 프로젝트 구조를 src 폴더에 저장할 수 있다.

```
├── 📁 app                # NextJS app folder
├── 📁 pages              # Stub NextJS pages folder
│   ├── 📄 README.md      # Description of why this folder exists
├── 📁 src
│   ├── 📁 app            # FSD app folder
│   ├── 📁 entities
│   ├── 📁 features
│   ├── 📁 pages
│   ├── 📁 shared
│   ├── 📁 widgets
```

---
### 참고
- [Feature-Sliced Design: The Best Frontend Architecture](https://dev.to/m_midas/feature-sliced-design-the-best-frontend-architecture-4noj)