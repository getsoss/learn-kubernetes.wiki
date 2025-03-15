
<br>
<br>
Learn KuberNetes
<br>
<br>

# 👪 구성원

<br>
| [김재연](https://github.com/getsoss)<br>                                                                                                                     
| [문병현](https://github.com/MBH992)
<br>

# 👊 프로젝트 목표

> ❗ <strong>팀목표: 쿠버네티스 입문자를 위한 튜토리얼, 각 명령어별 기능 시각화</strong>


<br>

# 💬 컨벤션

### 📌 커밋 컨벤션
<ul>
<li><code>feat</code> : 새로운 기능 추가</li>
<li><code>fix</code> : 버그 수정</li>
<li><code>refactor</code> : 코드 리팩토링</li>
<li><code>style</code> : 컴포넌트 생성 및 스타일 변경</li>
<li><code>chore</code> : 화면 및 로직의 변화가 없는 작업(ex: 주석 삭제)</li>
<li><code>setting</code> : Eslint, dependency, config 파일 등의 수정 사항 </li>
<li><code>docs</code> : README 파일 수정</li>
<li><code>file</code> : file 파일 수정</li>
<li><code>hooks</code> : hooks 생성 및 수정</li>
</ul>
<br>

## 브랜치 네임 컨벤션
`ui/pageName`
`feat/pageName`
- PR 후 브랜치 제거 원격/로컬 둘 다
- 필요시 재생성

## 네이밍 컨벤션

- **직관적인 네이밍**
  - 의미를 직관적으로 파악할 수 있도록 가급적 약어를 사용하지 않습니다.

  ```jsx
  // bad
  const cArchitecture;

  // good
  const cleanArchitecture;
  ```
- **변수명**
   - 카멜 케이스를 사용합니다.
```jsx
const menuPrice = 1000;

```


- **폴더명**
  - 소문자를 사용합니다.

- **파일명**
  - 파일명은 함수명과 동일하게 파스칼 케이스를 사용합니다.

- **컴포넌트**
  - 공용 컴포넌트는 components 폴더에 저장합니다.
  - 특정 페이지 전용 컴포넌트는 해당 페이지 폴더에 저장합니다.
  - 특정 페이지 전용 컴포넌트는 상위에 **comopnents** 폴더 하위에 생성합니다.
  - components/Button.tsx (공용)
  - myPage/components/MyPageComponent.tsx (특정)

- **상수**
  - 상수는 스네이크 케이스를 활용해 대문자와 _로 선언합니다.
```jsx
const THIS_IS_CONSTANT = 'string';
```

- **함수**
  - const와 화살표 함수를 사용합니다.
```jsx
const Home = () => {
  return <div>Home Page</div>;
};

export default Home;
```


- **Props 핸들러 함수**
  - props로 전달되는 핸들러 함수는 on 접두사를 사용합니다.

```tsx
interface Props {
  onClick: (event) => void;
}

const Component = ({ onClick }: Props) => {
  return <button onClick={onClick}>Click</button>;
};

```

- **컴포넌트 내부 핸들러 함수**
  - 컴포넌트 내부에서 정의하는 이벤트 핸들러 함수는 handle 접두사를 사용합니다.
```tsx
const Component = () => {
  const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
    console.log(event);
  };

  return <button onClick={handleClick}>Click</button>;
};
```

- **Children Props**
  - children을 포함하는 경우 React.ReactNode로 타입을 지정합니다.

```tsx
type Props = {
  children: React.ReactNode;
};

const Component = ({ children }: Props) => {
  return <div>{children}</div>;
};
```

- **any 사용 제한**
  - 타입이 매우 복잡한 경우를 제외하고 any 타입을 사용하지 않습니다.
  - unknown 사용 시 조건문 사용




