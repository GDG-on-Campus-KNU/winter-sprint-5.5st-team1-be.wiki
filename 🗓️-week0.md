### What I learned today
- ORM(JPA)
    - 객체와 데이터베이스 테이블 간의 매핑을 통해, 개발자가 SQL 대신 객체 중심으로 DB를 다룰 수 있게 해주는 기술이고, JPA는 그 표준
    - SQL 대신 자바 객체로 DB를 다루게 해주는 기술
        - JPA: 어떻게 ORM을 쓸지 정해놓은 규칙 (표준)
        - Hibernate: 그 규칙을 실제로 구현한 도구 (구현체)
    - DB 테이블 하나 = 자바 클래스 하나
        
        ```java
        @Entity
        public class User {
            @Id
            @GeneratedValue
            private Long id;
        
            private String email;
            private String password;
            private String name;
        }
        ```
        
        ```java
        userRepository.save(user);
        ```
        
        - ORM이 SQL을 만들어 실행해주는 방식
    - 핵심 개념
        - Entity
            - DB 테이블 ↔ 자바 클래스
            - @Entity 붙은 클래스 = DB 테이블
            - 필드 = 컬럼
            
            ```java
            @Entity
            class Product { ... }
            ```
            
        - Repository
            - DB 조작 버튼 모음
            
            ```java
            public interface UserRepository 
                    extends JpaRepository<User, Long> {
            }
            ```
            
        - 영속성 컨텍스트
            - JPA는 DB에 바로바로 안 쓰고, 일단 메모리에서 관리하다가 한 번에 반영함
            - 객체를 관리 상태로 들고 있고, 값을 바꾸면, 트랜잭션이 끝날 때 자동 UPDATE
            
            ```java
            user.setName("여웅니");
            // save() 안 해도
            // 트랜잭션 끝나면 UPDATE 나감
            ```
            
- Docker compose
    - 단일 서버에서 여러개의 컨테이너를 하나의 서비스로 정의해 컨테이너의 묶음으로 관리할 수 있는 작업 환경을 제공하는 관리 도구
    - 동작 방식: 여러 개의 컨테이너의 옵션과 환경을 정의한 파일을 읽어 컨테이너를 순차적으로 생성함
        - 도커 컴포즈의 설정 파일은 도커 엔진의 run 명령어의 옵션을 그대로 사용 가능
        - 각 컨테이너의 의존성, 네트워크, 볼륨 등을 함께 정의할 수 있음
        - 설정 파일에 정의된 서비스의 컨테이너 수를 유동적을 조절할 수 있음
        - 컨테이너의 서비스 디스커버리도 자동으로 이뤄짐
        - 
- github wiki
    - 레포가 public이어야 wiki 활성화 가능
    - 사실상 별도의 Git 저장소
        - repo-name.wiki.git 이라는 별도의 Git repo
        - 페이지 생성, 내용 수정, 오타 수정, 문단 하나 추가 전부 커밋 1개씩 생성됨