## 📍 Ground Rules
- 회의 시간
  - 매주 목요일 7시 (직렬별 회의는 유동적으로)
- 소통 방식
  - Discord
- 팀 운영 규칙
  - 전체 회의 시간 이외에 질문, 의논사항은 바로 카톡으로 말하기!

## 📍 Git Strategy
- 브랜치 전략
  - FE
    <h3>1-1. 전체 브랜치</h3>

    main | 배포용
    -- | --
    dev | 통합 개발 브랜치
    feature/ | 기능 단위 별 작업 브랜치
    hotfix/ | 비상
    chore/ | 설정 관련 브랜치


    <h3>1-2. 작업 브랜치</h3>
    <ul>
    <li>형식: <code>feature/&lt;기능&gt;-&lt;이니셜&gt;</code></li>
    <li>버그: <code>hostfix/&lt;수정 부분&gt;-&lt;이니셜&gt;</code></li>
    <li>세팅: <code>chore/&lt;내용&gt;-&lt;이니셜&gt;</code></li>
    </ul>
    <p>✅ 작업브랜치는 항상 <code>dev</code> 에서 따기</p>
    <p>✅ 머지 대상은 항상 <code>dev</code></p>
    <!-- notionvc: 55974e04-7638-4dcb-af87-36cfb3cb2016 -->
  - BE
    - `type/{ticket number]`
    
- 커밋 & PR 규칙
  - FE
    <h2>⭐️ 2. 커밋 규칙</h2>
    <h3>2-1. 형식</h3>
    <pre><code>type(scope):&lt;작업내용&gt;
    </code></pre>
    <h3>2-2. type 목록</h3>

    type | 사용하는 곳
    -- | --
    feat | 기능 추가
    fix | 버그 수정
    refactor | 리팩토링(동작은 동일)
    style | CSS/레이아웃
    docs | 문서
    chore | 설정


    <h2>⭐️ 3. PR 규칙</h2>
    <h3>3-1. 제목</h3>
    <pre><code>&lt;type&gt;:&lt;작업내용&gt;
    </code></pre>
    <h3>3-2. 본문</h3>
    <pre><code>## 관련 이슈
    closes #이슈번호

    ### 작업 내용
    ### 스크린샷
    ### 필수 확인 사항
    - npm run dev
    - 콘솔 에러
    - 주요 페이지 진입 확인
    </code></pre>
    <h3></h3>
    <!-- notionvc: 12913390-82ad-4f7c-97d6-b54f6e0fe9f1 -->
  - BE
    <p><a href="https://velog.io/@shin6403/Git-git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0">Git | git 커밋 컨벤션 설정하기</a></p>

    ```makefile
    # 제목
    # 50글자 이내
    # 특수문자 사용 X
    # 개조식
    type: subject

    # 본문 (생략 가능)
    # 70글자 이내
    # 최대한 상세히 작성
    - {세부내용}
    - {세부내용}

    # 꼬리말 (생략 가능)
    # 여러 개 이슈의 경우 ,(콤마)로 구분
    - type: #{issue/pr no}
    - type: #{issue/pr no}
    ```

    **제목 `subject` 타입:**

    | feat | 새로운 기능 추가 |
    | --- | --- |
    | fix | 버그 및 오타 수정 |
    | refactor | 코드 리팩토링 |
    | comment  | 필요한 주석 추가 및 변경 |
    | style | 코드 포맷팅 |
    | test | 테스트 코드 추가, 수정, 삭제 |
    | chore | 기타 변경사항(빌드 스크립트, 패키지 매니저 수정 등) |
    | init | 프로젝트 초기 생성 |
    | rename | 파일 혹은 폴더명을 수정하거나 옮기는 경우 |
    | remove | 파일 삭제만 하는 경우 |
    | docs | 문서를 작성한 경우 |

    **꼬리말 `subject` 타입:**

    | fixes | 이슈 수정 중(아직 해결되지 않은 경우) |
    | --- | --- |
    | resolves | 이슈를 해결한 경우 |
    | ref | 참조할 이슈가 있을 때 사용 |
    | related to | 해당 커밋과 관련된 이슈 번호(아직 해결되지 않은 경우) |
    - **예시 1)**
    
        ```makefile
        fix: DB 타임아웃 시간 수정
    
        - GET /api/v1/users 요청 시 DB에서 가져오지 못하는 버그 발생
        - DB 타임아웃 시간 수정으로 해결
    
        resolve: #19
        related to: #17
        ```
    
    - **예시 2)**
    
        ```makefile
        refactor: ExampleService.java 중복 코드 변경
    
        - `ExampleService.getAll` 내부 중복 코드 발견
        - ~한 방법으로 리팩토링
    
        resolve: #3
        fixes: #3
        ref: #2
        ```