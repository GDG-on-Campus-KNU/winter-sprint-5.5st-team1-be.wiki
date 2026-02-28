# What I learned today
### 💡 **CRA vs Vite**

- CRA
    - React 전용 개발 도구
    - Bundler로 JavaScript 기반 Webpack 사용(자바는 인터프리터 언어이기 때문에 속도에 한계가 존재함)
    - 서버 시작 시 프로젝트의 모든 코드를 번들링해야 함
    - 수정 사항이 생길 때마다 Webpack이 관련 파일들을 re-bundle해서 브라우저에 전송해야 함
    - 설정 변경 시 `eject` 명령어 사용→ 한번 사용하면 되돌릴 수 없고 복잡함
- Vite
    - 프론트엔드 범용 개발 도구(대부분의 프론트엔드 환경 지원)
    - Bundler로 Go 언어 기반 esbuild 사용, 속도 훨씬 빠름(Go는 low-level 언어)
    - 서버 시작 시 번들링을 건너뜀. 최신 브라우저가 ESM을 이해하고 있기 때문에 굳이 전체 다 번들링하지 않고 필요한 파일만 그때그때 전송 가능
    - 수정 사항이 있는 파일만 즉시 브라우저로 전송하고 교체 가능
    - 설정 변경 시 `vite.config.js` 파일 하나로 쉽게 변경 가능

### 💡 **ESLint & Prettier**

- ESLint
    - Code Quality(코드 품질) 관리
    - 자바스크립트 코드에서 발견된 문제 패턴을 식별하기 위한 정적 코드 분석 도구.
    - 소스 코드를 분석하여 문법적인 오류나 스타일적 오류, 적절하지 않은 구조 등에 표시를 달아줌
- Prettier
    - Code Formatting(코드 형식) 관리
    - 정해진 규칙에 따라 코드를 일관된 스타일로 교정해주는 포맷팅 도구

> ❓**코드가 잘 돌아가는데 굳이 빨간 줄을 띄우는 이유**
> 
> 
> 지금은 코드가 잘 돌아가더라도 나중엔 문제가 될 수 있는 코드이기 때문. 잠재적인 버그를 실행 전에 잡아내 디버깅 시간을 대폭 줄일 수 있다.
> 

> **❓파일을 저장할 때마다 코드를 자동으로 바꾸는 이유**
> 
> 
> 사람마다 코드를 쓰는 방식이 다를 경우 코드를 읽을 때 한 번 더 해석 과정을 거쳐야 한다. 모든 파일의 코드 형식을 맞춰주면 오로지 코드 로직에만 집중할 수 있다.
> 
- 사전에 코드 컨벤션을 확정하고 개발을 시작하면 추후 개발 도중 코드 스타일 불일치와 같은 불필요한 논쟁을 최소화할 수 있다.

### 💡 **Package Manager (npm vs yarn vs pnpm)**

- Package Manager
    - 의존성 관리 도구. 프로젝트에서 사용하는 외부 라이브러리(패키지)의 설치, 업데이트, 삭제를 관리한다.
- npm
    - Node.js의 공식 패키지 관리자
    - 과거에는 중첩 구조를 허용했으나 현재는 호이스팅을 사용해 구조를 최대한 평탄하게 만든다.(Flattening, 모든 라이브러리의 의존성을 검사해 공통으로 쓰이는 것들을 최상위 `node_modules` 폴더로 끌어올림)
- yarn Berry
    - npm의 성능 문제를 해결하기 위해 만들어진 도구
    - 라이브러리들을 압축 해제하지 않음, 압축 파일 형태 그대로 저장
    - `.pnp.cjs`  파일 안에 프로젝트에서 사용하는 모든 라이브러리에 대한 정보를 담고 있음→ O(1) 속도로 특정 라이브러리의 위치를 찾을 수 있음!
- pnpm
    - 현재 가장 효율적인 패키지 매니저
    - 라이브러리 파일을 해시값으로 변환하여 저장소에 딱 한번만 저장, 이미 있는 파일이면 재사용
    - 저장소의 파일을 사용할 때 내 프로젝트 폴더로 복사하지 않고 연결함. (Hard Link, Symlink 사용)

> ❓**팀원들끼리 패키지 매니저를 하나로 통일하지 않을 경우 발생하는 문제**
> 
> 
> 패키지 매니저마다 의존성 해결 알고리즘, 노드 모듈 구조 설계 방식 차이가 있다. 그렇기 때문에 패키지 매니저 차이로 팀원마다 설치되는 라이브러리의 세부 버전, 구조가 달라지고 특정 환경에서 빌드가 실패하는 문제가 발생할 수 있다.
> 

> **❓package-lock.json 파일을 꼭 커밋해야 하는 이유**
> 
> 
> `package.json` 에 명시된 버전의 범위를 특정한 한 버전으로 확정하고, 프로젝트 전체의 의존성 그래프를 고정해야 하기 때문이다. 이를 통해 모든 개발자가 동일한 개발 환경을 갖게 되고 버전 차이로 인헤 발생 가능한 버그를 방지할 수 있다. 
>

# Challenging (학습하며 어려웠던 점)
- 처음 접하는 용어가 너무 많아서 학습 내용을 이해하는 데에 어려움이 있었다ㅜ

# Resource Links
[[https://velog.io/@jaewoneee/리액트-보일러플레이트-Create-React-App-vs-Vite](https://velog.io/@jaewoneee/%EB%A6%AC%EC%95%A1%ED%8A%B8-%EB%B3%B4%EC%9D%BC%EB%9F%AC%ED%94%8C%EB%A0%88%EC%9D%B4%ED%8A%B8-Create-React-App-vs-Vite)](https://velog.io/@jaewoneee/%EB%A6%AC%EC%95%A1%ED%8A%B8-%EB%B3%B4%EC%9D%BC%EB%9F%AC%ED%94%8C%EB%A0%88%EC%9D%B4%ED%8A%B8-Create-React-App-vs-Vite)

[[https://velog.io/@treejy/React-ESLint와-Prettier가-무엇이며-왜-필요하고-어떻게-사용하는지](https://velog.io/@treejy/React-ESLint%EC%99%80-Prettier%EA%B0%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%98%EA%B3%A0-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EC%A7%80)](https://velog.io/@treejy/React-ESLint%EC%99%80-Prettier%EA%B0%80-%EB%AC%B4%EC%97%87%EC%9D%B4%EB%A9%B0-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%98%EA%B3%A0-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EC%A7%80)