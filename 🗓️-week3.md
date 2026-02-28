### What I learned today
- **요구사항**
    1. 권한 분리 완성
        - `/api/v1/admin/**` ADMIN만 허용
        - USER 접근 시 403 테스트 추가
    2. 마이페이지 API 구현
        - `GET /api/v1/my/orders` 기간(1/3/6개월) + 상태 필터
        - `GET /api/v1/my/orders/{id}` 상세
        - `GET /api/v1/coupons` 상태 필터 + `expiresInDays`
    3. 관리자 API 구현
        - `GET /api/v1/admin/products` 검색/상태/페이징
        - `POST/PATCH /api/v1/admin/products/{id}` 상품 메타데이터 CRUD 중심
        - `GET /api/v1/admin/orders` 상태 조회
    4. 로그/운영
        - 요청 로그(사용자ID, 엔드포인트, 결과 코드)
        - 헬스체크(`/ping` 또는 `/actuator/health`)
    5. 운영 문서
        - README, `.env.sample` 실행/환경 변수/점검 항목 정리
        - 확장 기능 1개 ADR 요약
- **TODO**
    - 마이페이지 API 구현
        - `GET /api/v1/my/orders` 기간(1/3/6개월) + 상태 필터
        - `GET /api/v1/my/orders/{id}` 상세
        - `GET /api/v1/coupons` 상태 필터 + `expiresInDays`
    - 사용자 정보 수정 API 구현
        - `PATCH /api/v1/my/info` 내 정보 수정
- **PRE-STUDY**
    - 인증 Autentication
        
        토큰이 있는지/유효한지 검사
        
    - 인가 Authorization
        
        이 사용자가 ADMIN인지 검사
        
    
    → 이 두 과정을 `JwtAuthenticationFilter`에서 처리함
    
    - 필터는 컨트롤러보다 먼저 실행됨
        - `OncePerRequestFilter`
        - 따라서 admin/products 같은 경로를 새로 만들면,요청이 들어올 때 자동으로 필터가 먼저 검사함
        - 그래서 컨트롤러에 별도 권한 코드가 없어도
            - 토큰 없음 → 401
            - USER 토큰 → 403
            - ADMIN 토큰 → 컨트롤러 진입(200 가능)
            
            관리자 경로 컨트롤러를 추가하면 즉시 권한 동작 확인이 됨
            
    - 트랜잭션
        - DB 작업을 하나의 묶음(단위 작업)으로 처리
            - 전부 성공하면 commit(반영)
            - 중간에 실패하면 rollback(전부 취소)
        - 스프링에서
            - `@Transactional` 붙이면 해당 메서드가 트랜잭션 경계가 됨
            - `@Transactional(readOnly = true)`는 조회 전용 힌트, 성능/의도 측면에서 조회 메서드에 보통 붙임
- **STUDY**
    
    ### 관리자 상품 목록 조회 API 추가
    
    - 서비스 메서드
        - `service/ProductService.java`
            
            ```java
                @Transactional(readOnly = true) // 조회 전용 트랜잭션
                public ProductListResponse getAdminProductList( // (Admin) 관리자 조회 전용 이름으로 분리해 의도를 명확히 함
                        Integer page,
                        Integer limit,
                        String status,
                        String search
                ) {
                    return getProductList(page, limit, status, search, null, null, null, null, null);
                    // 기존 공개 상품 조회 로직 재사용
                    // (관리자가 필요한 부분) 관리자 요구사항(검색+상태+페이징)만 먼저 사용하기 위해 나머지 필터(기존 로직에서 사용하지 않는 부분 = null 파라미터들)는 비활성화
                }
            ```
            
    - 컨트롤러 클래스
        - `controller/AdminProductController.java`
            
            ```java
            @RestController // JSON API 컨트롤러로 등록
            @RequestMapping("/api/v1/admin/products") // 이 클래스의 기본 URL
            @Validated // @Min, @Max 같은 파라미터 검증 활성화
            @RequiredArgsConstructor // final 필드 생성자 자동 주입
            public class AdminProductController {
            
            		private final ProductService productService;
            
                @GetMapping // `GET /api/v1/admin/products` 핸들러 // 응답을 공통 포맷(ApiResponse)으로 반환
                public ResponseEntity<ApiResponse<ProductListResponse>> getAdminProducts(
                        @RequestParam(required = false, defaultValue = "1") @Min(1) Integer page, // page: 기본값 1, 최소 1
                        @RequestParam(required = false, defaultValue = "20") @Min(1) @Max(100) Integer limit, // limit: 기본값 20, 1~100 제한
                        @RequestParam(required = false) String status, // 선택 필터
                        @RequestParam(required = false) String search // 선택 필터
                ) {
                    ProductListResponse data = productService.getAdminProductList(page, limit, status, search);
                    // 서비스 호출로 데이터 조회
            
                    String message = data.pagination().totalItems() == 0
                            ? "검색 결과가 없습니다."
                            : "관리자 상품 목록 조회 성공";
                    // 결과가 0건이면 안내 메시지 분기
            
                    return ResponseEntity.ok(ApiResponse.success(data, message));
                    // HTTP 200 + 공통 성공 응답 반환
                }
            }
            ```
            
            - API 컨트롤러
                - 컨트롤러 = HTTP 요청을 받는 입구
                - JSON 요청/응답을 처리하는 웹 레이어
                - 역할 분리
                    - 컨트롤러: 요청 파라미터 받기, 검증, 서비스 호출, 응답 포맷 반환
                    - 서비스: 비즈니스 로직 처리
                - 예시
                    - `GET /api/v1/admin/products` 요청이 오면
                    - 컨트롤러가 `page/limit/status/search` 받고
                    - `productService.getAdminProductList(...)` 호출
                    - `ApiResponse`로 감싸 반환
            - `@Validated` 파라미터 검증 활성화
                - 컨트롤러 메서드의 `@RequestParam`, `@PathVariable` 같은 값에 제약을 걸어 자동 검사하는 것
                    - `@Min(1) Integer page` → `page=0` 이면 자동으로 400 에러
                    - `@Max(100) Integer limit` → `limit=1000` 이면 자동으로 400 에러
                - 서비스 들어가기 전에 잘못된 요청을 빠르게 차단
                - 방어 코드(if문) 반복 감소
            - `@RequiredArgsConstructor` final 필드 생성자 자동 주입
                - 이 객체가 꼭 필요한 의존성을 반드시 받고 시작하게 만들기 위함
                    - `AdminProductController`는 `ProductService` 없으면 동작 불가
                    - 그래서 `private final ProductService productService;`로 선언
                - `final` 필드들만 받는 생성자를 Lombok이 자동 생성
                    - final 필드로 만들어진 생성자를 @RequiredArgsConstructor을 통해 Lombok이 자동 생성하여 주입되는 형식
                    - `final` 필드 = 반드시 처음에 값이 들어가야 하는 필드
                - 스프링이 그 생성자로 빈을 주입
    
    ### 마이페이지 주문 목록 조회 API 추가
    
    - 인터페이스 추가
        - `controller/api/MyPageApi`
            
            ```java
                // @Operation -> Swagger에 이 API의 목적/인증 필요 여부 설명
                @Operation(
                        summary = "내 주문 목록",
                        description = "기간(1/3/6개월) + 상태 필터로 내 주문 목록을 조회합니다.",
                        security = @SecurityRequirement(name = "bearerAuth")
                )
                @ApiResponse({
                        @io.swgger.v3.oas.annotations.responses.ApiResponse(responseCode = "200", description = "조회 성공")
                })
                ResponseEntity<ApiResponse<Page<OrderResponse>>> getMyOrders(
                        @Parameter(hidden = true) @CurrentUser UserContextHolder.UserContext user,
                        @Parameter(description = "페이지 번호 (기본: 1)", example = "1") @Min(1) Integer page,
                        @Parameter(description = "페이지당 항목 수 (기본: 10)", example = "10") @Min(1) @Max(100) Integer limit,
                        @Parameter(description = "주문 상태", schema = @Schema(
                                allowableValues = {"PENDING", "CONFIRMED", "SHIPPING", "DELIVERED", "CANCELLED"}
                        )) String status,
                        @Parameter(description = "조회 기간(개월)", schema = @Schema(allowableValues = {"1", "3", "6"})) Integer months
                );
                // ResponseEntity: HTTP 상태코드 + 바디
                // ApiResponse: 프로젝트 공통 응답 포맷
                // Page<OrderResponse>: 페이지 정보 포함 주문 목록
                // @CurrentUser ... user: JWT 필터에서 넣어준 로그인 유저 정보
                // @Min(1) page, @Min(1) @Max(100) limit: 잘못된 페이지/크기 값을 컨트롤러 진입 전에 막음
                // status: 주문 상태 문자열 필터
                // months: 1/3/6개월 필터용 파라미터
            ```
            
            - ‘마이페이지에 주문목록 API가 있다’는 계약(스펙)을 먼저 만듦
            - 구현(컨트롤러/서비스)은 다음 단계
            - `controller/api/*`인터페이스로 Swagger 스펙과 컨트롤러 계약을 먼저 정의하는 패턴을 사용하고 있음
                - `MyPageController`도 `implements MyPageApi`로 맞춰야 구조가 깔끔함
    - 컨트롤러 구현
        - `controller/MyPageController.java`
            
            ```java
            @Validated // 추가
            ```
            
            - 기존 클래스 선언 수정
                - `@RequestParam`에 붙인 `@Min/@Max`가 동작하려면 필요함
            
            ```java
            private final OrderService orderService // 추가
            ```
            
            - 기존 필드 아래에 추가
                - 주문 목록 비즈니스 로직을 서비스에 위임하기 위함
            
            ```java
            @Override
                @GetMapping("/orders") // `/api/v1/my/orders` 엔트포인트
                public ResponseEntity<ApiResponse<Page<OrderResponse>>> getMyOrders(
                        @CurrentUser UserContextHolder.UserContext user,
                        @RequestParam(required = false, defaultValue = "1") @Min(1) Integer page,
                        @RequestParam(required = false, defaultValue = "10") @Min(1) @Max(100) Integer limit,
                        @RequestParam(required = false) String status,
                        @RequestParam(required = false) Integer months
                ) {
                    Page<OrderResponse> data = orderService.getMyOrders(user.userId(), page, limit, status, months);
                    return ResponseEntity.ok(ApiResponse.success(data, "주문 목록 조회 성공"));
                }
                
                // @CurrentUser ... user: 로그인 사용자 ID를 받음
                // page/limit: 기본값 지정 + 숫자 범위 검증
                // status/months: 선택 필터
                // orderService.getMyOrders(...): 실제 조회 로직 호출
                // ApiResponse.success(...): 프로젝트 공통 성공 응답 포맷으로 반환
            ```
            
    - 서비스 + 레포지토리 구현
        - 레포지토리
            - `repository/OrderRepository.java`
                - `OrderRepository`에 기간 조회 메서드 2개 추가
                
                ```java
                    @EntityGraph(attributePaths = {"orderItems"})
                    Page<Order> findAllByUserIdAndCreatedAtGreaterThanEqual(
                            Integer userId,
                            LocalDateTime fromDate,
                            Pageable pageable
                    );
                
                    @EntityGraph(attributePaths = {"orderItems"})
                    Page<Order> findAllByUserIdAndOrderStatusAndCreatedAtGreaterThanEqual(
                            Integer userId,
                            OrderStatus orderStatus,
                            LocalDateTime fromDate,
                            Pageable pageable
                    );
                ```
                
                - `months` 필터가 있을 때 DB 단계에서 기간을 거르기 위함
                
                ---
                
                - JPA는 연관 객체를 기본적으로 ‘필요할 때 나중에’ 조회하는 경우가 많음 (지연로딩, LAZY)
                    - 예를 들어, 주문 목록 10건을 가져오고, 각 주문의 `orderItems`를 읽으면
                    - 주문 조회 1번
                    - 주문 10건 각각 `orderItems` 조회 10번
                    - 합계 11번 쿼리 (부모 데이터(주문 목록) 조회 쿼리 1번 + 조회된 부모 개수만큼 자식 데이터(주문 아이템) 쿼리 N번 추가)
                    
                    → 이게 흔한 N+1 문제
                    
                    - 데이터가 많아질수록 쿼리 수가 선형으로 늘어서 느려짐
                - `@EntityGraph`가 하는 일
                    - ‘이번 조회에서는 이 연관필드도 같이 가져와’ 라고 JPA에 힌트를 주는 어노테이션
                    - 즉, 나중에 따로 10번 더 조회하지 말고 처음에 한 번에 가져오게 유도
                - `attributePaths`
                    - 함께 로딩할 연관 필드 이름 목록
                    - 문자열로 ‘엔티티 필드명’을 적음
        - 서비스
            - `service/OrderService.java`
            
            ```java
                @Transactional(readOnly = true) // 마이페이지 주문 목록 전용 서비스 메서드
                // readOnly = true: 조회만 한다는 선언
                public Page<OrderResponse> getMyOrders(Integer userId, Integer page, Integer limit, String status, Integer months) {
                    int safePage = page != null && page >= 1 ? page : 1;
                    int safeLimit = limit != null && limit >= 1 ? Math.min(limit, 100) : 10;
                    // 사용자가 이상한 값 보내도 안전한 기본값으로 교정
                    // limit은 최대 100으로 제한
            
                    if (months != null && months != 1 && months != 3 && months != 6) {
                        throw new IllegalArgumentException("months must be one of 1, 3, 6");
                    }
                    // 요구사항대로 months는 1/3/6만 허용
                    // 그 외 값은 즉시 에러 처리
            
                    PageRequest pageable = PageRequest.of(
                            safePage - 1,
                            safeLimit,
                            Sort.by(Sort.Direction.DESC, "createdAt")
                    );
                    // DB 페이지 객체 생성
                    // 스프링 페이지는 0부터 시자하므로 `safePage - 1`
                    // 최신 주문 먼저 보려고 `createdAt DESC`
            
                    OrderStatus orderStatus = null;
                    if (status != null && !status.isBlank()) {
                        try {
                            orderStatus = OrderStatus.valueOf(status.toUpperCase());
                        } catch (IllegalArgumentException e) {
                            throw new IllegalArgumentException("invalid status: " + status);
                        }
                    }
                    // 문자열 status를 enum으로 반환
                    // 예: "pending" -> PENDING
                    // 잘못된 상태값은 명확히 에러 반환
            
                    Page<Order> orderPage; // 실제 DB 조회 결과를 담을 변수
                    if (months == null) {
                        if (orderStatus == null) {
                            orderPage = orderRepository.findAllByUserId(userId, pageable);
                        } else {
                            orderPage = orderRepository.findAllByUserIdAndOrderStatus(userId, orderStatus, pageable);
                        }
                        // 기간 필터 없을 때 분기
                        // 상태도 없으면 "내 주문 전체"
                        // 상태 있으면 "내 주문 + 상태"
                    } else {
                        LocalDateTime fromDate = LocalDateTime.now().minusMonths(months);
                        if (orderStatus == null) {
                            orderPage = orderRepository.findAllByUserIdAndCreatedAtGreaterThanEqual(userId, fromDate, pageable);
                        } else {
                            orderPage = orderRepository.findAllByUserIdAndOrderStatusAndCreatedAtGreaterThanEqual(
                                    userId, orderStatus, fromDate, pageable
                            );
                        }
                        // 기간 필터 있을 때 분기
                        // fromDate를 계산해서 "이 날짜 이후 주문만" 조회
                        // 상태 유무에 따라 쿼리를 다시 분기
                    }
            
                    return orderPage.map(OrderResponse::from);
                    // 엔티티 Order를 API 응답용 OrderResponse로 변환해 반환
                }
            ```
            
            - 입력 정규화 → 값 검증 → 필터 조합 분기 → 페이징 조회 → DTO 변환
    
    ### 마이페이지 주문 상세 조회 API 추가
    
    - `controller/api/MyPageApi`
        
        ```java
            @Operation(
                    summary = "내 주문 상세",
                    description = "내 주문 상세 정보(배송 정보 포함)를 조회합니다.",
                    security = @SecurityRequirement(name = "bearerAuth")
            )
            @ApiResponses({
                    @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "200", description = "조회 성공"),
                    @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "404", description = "주문 없음")
            })
            ResponseEntity<ApiResponse<OrderDetailResponse>> getMyOrderDetail(
                    @Parameter(hidden = true) @CurrentUser UserContextHolder.UserContext user,
                    @Parameter(description = "주문 ID", example = "1") @Positive Integer orderId
            );
        ```
        
    - `controller/MyPageController`
        
        ```java
            @Override
            @GetMapping("/orders/{id}") // 상세 조회 URL
            public ResponseEntity<ApiResponse<OrderDetailResponse>> getMyOrderDetail(
                    @CurrentUser UserContextHolder.UserContext user,
                    @PathVariable("id") @Positive Integer orderId
            ) {
                OrderDetailResponse data = orderService.getOrderDetail(user.userId(), orderId);
                return ResponseEntity.ok(ApiResponse.success(data, "주문 상세 조회 성공"));
            }
            
            // @PathVariable("id"): URL의 {id} 값을 orderId로 받음
            // @Positive: 1 이상 숫자만 허용
            // orderService.getOrderDetail(...): 기존 권한 검증 + 조회 로직 재사용
            // 성공 메시지와 함께 공통 응답 반환
        ```
        
    - 서비스 로직(`getOrderDetail`)이 이미 있기 때문에 API 계약 + 컨트롤러 메서드만 붙이면 끝남
    
    ### 마이페이지 쿠폰 상태 필터 확장 및 expiresInDays 추가
    
    - `dto/my/MyCouponResponse`
        
        ```java
            @Schema(description = "만료까지 남은 일수 (만료/사용완료 시 0)")
            Long expiresInDays
        ```
        
        - 레코드 필드 추가
        
        ```java
        public static MyCouponResponse from(UserCoupon uc) {
                boolean usable = uc.isUsable(); // 
                long days = 0L;
                if (usable && uc.getExpiredAt() != null) {
                    days = java.time.temporal.ChronoUnit.DAYS.between(LocalDate.now(), uc.getExpiredAt().toLocalDate());
                    if (days < 0) days = 0L;
                }
        
                return new MyCouponResponse(
                    uc.getId(),
                    uc.getCoupon().getName(),
                    uc.getCoupon().getMinOrderPrice(),
                    uc.getCoupon().getDiscountValue(),
                    uc.getCoupon().getCouponType().name(),
                    uc.getExpiredAt(),
                    uc.getUsedAt(),
                    usable,
                    days
                );
            }
        ```
        
        - 사용 가능 쿠폰이면 남은 일수 계산
        - 이미 사용했거나 만료면 0
    - `service/UserCouponService.java`
        
        ```java
                if ("AVAILABLE".equalsIgnoreCase(status)) {
                    stream = stream.filter(UserCoupon::isUsable);
                } else if ("USED".equalsIgnoreCase(status)) {
                    stream = stream.filter(uc -> uc.getUsedAt() != null);
                } else if ("EXPIRED".equalsIgnoreCase(status)) {
                    stream = stream.filter(uc -> uc.getUsedAt() == null && uc.getExpiredAt() != null && uc.getExpiredAt().isBefore(java.time.LocalDateTime.now()));
                }
        ```
        
        - `EXPIRED` 필터 추가
        - EXPIRED = ‘미사용 + 만료일 지남’ 으로 정의
    - `MyPageApi` 문서 설명 업데이트
    
    ### 사용자 정보 수정 api 추가
    
    - DTO 생성
        - 요청 스펙(어떤 필드를 받을지)을 먼저 고정하면 이후 컨트롤러/서비스 연결이 쉬워짐
        - 특히 PATCH는 ‘일부 필드만 수정’이라 DTO 규칙이 중요함
        - `dto/my/UpdateMyInfoRequest.java`
            
            ```java
            package com.gdg.sprint.team1.dto.my;
            
            import jakarta.validation.constraints.Size;
            import jakarta.validation.constraints.Pattern;
            
            import io.swagger.v3.oas.annotations.media.Schema;
            
            @Schema(description = "내 정보 수정 요청 (PATCH /api/v1/my/info)")
            public record UpdateMyInfoRequest (
                @Size(max = 100, message = "이름은 최대 100자까지 입력 가능합니다.")
                @Schema(description = "이름(선택)", example = "홍길동")
                String name,
            
                @Pattern(regexp = "^\\d{2,3}-\\d{3,4}-\\d{4}$", message = "전화번호 형식이 올바르지 않습니다. (예: 010-1234-5678)")
                @Schema(description = "전화번호(선택)", example = "010-1234-5678")
                String phone,
            
                @Size(max = 500, message = "주소는 최대 500자까지 입력 가능합니다.")
                @Schema(description = "주소(선택)", example = "서울특별시 강남구 테헤란로 123")
                String address
            ) {
                public boolean hasAnyField() {
                    return name != null || phone != null || address != null;
                }
            }
            ```
            
            - `record`: 요청 DTO를 간결하게 표현
            - `@Size/@Pattern`: 값이 들어왔을 때 형식 검증
            - `hasAnyField()`: 셋 다 null인 빈 PATCH 요청인지 판별할 때 사용
                - PATCH는 ‘일부만 수정’ 요청이라서 필드가 전부 optional임
                - 사용자가 아무 값도 안 보내는 경우 `{}`, 이 요청은 ‘수정할 게 없음’ 이라 보통 400으로 막는 게 맞음
                    - 그래서 DTO에 `hasAnyField()`를 두고 서비스/컨트롤러에서 체크함 `!request.hasAnyField() (= 수정할 필드가 하나도 없을 때 true)`
            - `@Schema`: Swagger(OpenAPI) 문서용 메타데이터 어노테이션
                - 런타임 비즈니스 로직을 바꾸는 게 아니고, API 문서 화면에 설명을 예쁘게 보여주는 역할
                - Swagger UI에서 필드 설명, 예시값을 보여줘서 프론트/팀원이 사용법을 이해하기 쉽도록 함
    - API 계약 + 컨트롤러 연결
        - API 스펙과 라우팅을 먼저 만들면 전체 흐름이 눈에 보임
            - API 계약: 프론트/백엔드가 ‘이렇게 주고받자’ 라고 약속한 내용
                - 예: `PATCH /api/v1/my/info`, 요청 body 필드, 성공/실패 응답 형태
            - API 스펙: 그 계약을 문서 형태로 명확히 쓴 것, 보통 OpenAPI(Swagger)로 표현함
                - `@Operation`, `@ApiResponses`, `@Schema`가 여기에 해당
            - 라우팅: 들어온 HTTP 요청을 어떤 컨트롤러 메서드로 보낼지 연결하는 것
                - 예: `@PatchMapping("/info")`가 라우팅을 담당
        - 서비스 구현(실제 수정 로직)은 나중에
            - `MyPageApi`: 계약/문서 중심(메서드 시그니처 + Swagger 설명)
            - `MyPageController`: 실제 라우팅 + 서비스 호출 실행
            - `UserService`: 비즈니스 로직(실제 사용자 ㅈ어보 수정)
        - `controller/api/MyPageApi`
            
            ```java
                @Operation(
                        summary = "내 정보 수정",
                        description = "로그인 사용자의 이름/전화번호/주소를 부분 수정합니다.",
                        security = @SecurityRequirement(name = "bearerAuth")
                ) // Swagger 문서에 API 이름/설명/인증 필요 여부를 적는 부분
                @ApiResponses({
                        @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "200", description = "수정 성공"),
                        @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "400", description = "잘못된 요청")
                }) // 가능한 응답 코드를 문서화
                ResponseEntity<ApiResponse<UserMeResponse>> updateMyInfo(
                        @Parameter(hidden = true) @CurrentUser UserContextHolder.UserContext user,
                        // 내부 인증 사용자 정보 파라미터
                        // Swagger에는 숨김(hidden = true)
                        @Valid UpdateMyInfoRequest request
                        // 요청 DTO 검증을 사용하겠다는 의미
                        // 실제 JSON body 바인딩은 MyPageController에서 @RequestBody와 함께 동작
                );
                // ResponseEntity: HTTP 상태코드 + body
                // ApiResponses<...>: 프로젝트 공통 응답 포맷
                // UserMeResponse: 수정 후 사용자 정보
            ```
            
        - `controller/MyPageController.java`
            
            ```java
                @Override
                @PatchMapping("/info") // `PATCH /api/v1/my/info` 요청을 이 메서드로 라우팅
                public ResponseEntity<ApiResponse<UserMeResponse>> updateMyInfo(
                        @CurrentUser UserContextHolder.UserContext user,
                        // JWT에서 꺼낸 로그인 사용자 정보(userId, role) 받음
                        @Valid @RequestBody UpdateMyInfoRequest request
                        // 요청 JSON을 DTO로 바인딩 + DTO 검증(@Pattern, @Size) 실행
                ) {
                    User updated = userService.updateMyInfo(user.userId(), request);
                    // 컨트롤러는 비즈니스 로직 안 하고 서비스에 위임
                    reutrn ResponseEntity.ok(ApiResponse.success(UserMeResponse.from(updated), "내 정보 수정 성공"));
                    // UserMeResponse.from(updated): 수정된 엔티티를 응답 DTO로 변환
                    // ApiResponse.success(..., "내 정보 수정 성공"): 프로젝트 공통 응답 포맷으로 반환
                }
            ```
            
    - 서비스 + 엔티티 구현
        - 엔티티 메서드(`updateProfile`)을 따로 생성
            - 필드 변경 규칙 `User` 안에 모아두면 응집도가 좋아짐
            - 서비스는 ‘누구를 수정할지’를 담당, 엔티티는 ‘어떻게 수정할지’를 담당
        - `entity/User.java`
            
            ```java
               public void updateProfile(String name, String phone, String address) {
                    if (name != null) {
                        this.name = name;
                    }
                    if (phone != null) {
                        this.phone = phone;
                    }
                    if (address != null) {
                        this.address = address;
                    }
                }
            ```
            
            - PATCH 의미에 맞게 null이 아닌 값만 업데이트
            - null은 ‘수정 안 함’ 으로 취급
        - `service/UserService.java`
            
            ```java
                @Transactional
                public User updateMyInfo(Integer userId, UpdateMyInfoRequest request) {
                    if (request == null || !request.hasAnyField()) {
                        throw new IllegalArgumentException("수정할 필드가 없습니다.");
                    }
                    // 빈 요청 차단 (hasAnyField)
                    
                    User user = findById(userId); // 본인 사용자 로드
                    user.updateProfile(request.name(), request.phone(), request.address());
                    // 엔티티 메서드로 부분 수정
                    return user;
                    // JPA Dirty Checking으로 트랜잭션 종료 시 업데이트 반영됨
                }
            ```
            
            - JPA Dirty Checking
                - 트랜잭션 안에서 `User user = findById(...)`로 엔티티를 조회하면
                    - JPA가 이 객체를 영속 상태(managed)로 관리함
                - 코드에서 `user.updateProfile(...)`로 값을 바꾸면
                    - JPA가 ‘처음 읽었을 때 값’과 ‘지금 값’을 비교해 변경(더티)을 감지함
                - 트랜잭션이 끝날 때(`@Transactional` 메서드 종료)
                    - 변경된 필드가 있으면 자동으로 `UPDATE users ...` SQL을 실행해 DB에 반영함
                    
                    → 즉, 우리가 `userRepository.save(user)`를 직접 안 써도 같은 트랜잭션 안의 managed 엔티티 변경은 자동 반영됨
                    
    - trim 처리
        - 지금 `hasAnyField()`는 null 여부만 봐서, `{"name":"   "}` 같은 요청도 ‘수정값 있음’ 으로 통과할 수 있기 때문에 막아줘야함
        - `trim()`: 문자열의 앞뒤 공백을 제거하는 메서드
            - 예: `“  홍길동  “.trim()` → `"홍길동"`
            - 예: `"   ".trim()` → `""` (빈 문자열)
            - 공백만 있는 값(”   “)을 ‘실질적으로 빈 값’ 으로 판별하기 위함
        - `dto/my/UpdateMyInfoRequest.java`
            
            ```java
                public boolean hasAnyField() {
                    return hasText(name) || hasText(phone) || hasText(address);
                }
            
                private boolean hasText(String value) {
                    return value != null && !value.trim().isEmpty();
                }
            ```
            
        - `entity/User.java`
            
            ```java
            public void updateProfile(String name, String phone, String address) {
                if (name != null) {
                    this.name = name.trim();
                }
                if (phone != null) {
                    this.phone = phone.trim();
                }
                if (address != null) {
                    this.address = address.trim();
                }
            }
            ```