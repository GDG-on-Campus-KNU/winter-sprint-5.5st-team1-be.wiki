### What I learned today
<ul>
<li>
<p><strong>요구사항</strong></p>
<p><strong>장바구니 API</strong></p>
<ul>
<li>임시 헤더 <code>X-USER-ID</code>(혹은 <code>userId</code> 쿼리 파라미터)를 이용해 사용자별 장바구니를 구분합니다.
<ul>
<li>장바구니는 유저별로 다른데, 로그인 기능이 아직 구현 안됐기 때문에 임시로 유저를 구분할 방법이 필요함</li>
<li>임시 헤더
<ul>
<li>url: <code>localhost:3000/cart</code>, 추가 헤더: <code>user_id: X-USER-ID</code></li>
</ul>
</li>
<li>쿼리 파라미터
<ul>
<li>url: <code>localhost:3000/cart?userid=1</code></li>
</ul>
</li>
</ul>
</li>
<li><code>GET /api/cart</code>: CartItem + 메뉴 정보를 조합해 반환, 품절 상품은 <code>isAvailable=false</code>로 내려줍니다.</li>
<li><code>POST /api/cart</code>: 같은 메뉴를 담으면 수량 증가. 재고 초과 시 <code>OUT_OF_STOCK</code> 에러 코드로 응답.</li>
<li><code>PATCH /api/cart/{itemId}</code>: 수량 변경. <em>0 이하가 되면 서버에서 자동 삭제</em>.</li>
<li><code>DELETE /api/cart</code>: 선택된 itemIds 배열을 받아 일괄 삭제.</li>
</ul>
<p><strong>금액/쿠폰 계산 모듈</strong></p>
<ul>
<li><code>calculateTotal(items, coupon)</code> 형태의 유틸 함수를 구현해 금액/할인/배송비/최종 금액을 한 번에 계산합니다.</li>
<li>3만 원 이상 무료 배송, 퍼센트/정액 쿠폰 등 규칙을 상수/설정으로 관리합니다.</li>
<li>단위 테스트로 최소 2~3개의 케이스(쿠폰 없음, 정액 쿠폰, 퍼센트 쿠폰)를 검증합니다.</li>
</ul>
</li>
<li>
<p><strong>TODO</strong></p>
<ul>
<li>
<p>2주차부터 JWT 토큰 기반 인증 사용</p>
<ul>
<li>그전까지는 Authorization <code>Authorization: Bearer (access_token)</code>
<ul>
<li>
<p>헤더 사용</p>
<p>요청 헤더에</p>
<pre><code class="language-jsx">Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6...
</code></pre>
<p>보통 이 토큰(JWT) 안에 userId 같은 정보가 들어있고, 서버는 토큰을 검증한 다음 그 안에서 누가 요청했는지(user)를 알아내는 방식</p>
</li>
<li>
<p>JWT가 없으면 유저를 알아낼 수가 없기 때문에 week1에서는 임시로</p>
<p><code>X-USER-ID: 1</code> 같은 임시 헤더를 씀</p>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>공통 사항</p>
<ul>
<li>
<p>Base URL</p>
<p><a href="https://api.example.com/v1"><a href="https://~~~/api/v1">https://~~~/api/v1</a></a></p>
<ul>
<li>base path <code>/api/v1</code> : 서버 URL의 공통 앞부분
<ul>
<li>나중에 버전을 바꿀 때, <code>/api/v2</code> 처럼 새 API를 만들기 쉬워서 붙임</li>
<li>API이랑 프론트 페이지 URL이 섞이는 것을 방지함</li>
</ul>
</li>
</ul>
</li>
<li>
<p>공통 응답 형식</p>
<pre><code class="language-json">{
	&quot;success&quot;: true,
	&quot;data&quot;: {...},
	&quot;message&quot;: &quot;Success&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
</li>
<li>
<p>에러 응답 형식</p>
<pre><code class="language-json">{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;ERROR_CODE&quot;,
		&quot;message&quot;: &quot;Error message&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
</li>
<li>
<p>에러 코드 정리</p>

Code | HTTP Status | Description
-- | -- | --
PRODUCT_NOT_FOUND | 404 | 상품을 찾을 수 없음
OUT_OF_STOCK | 400 | 재고 부족
ALREADY_IN_CART | 409 | 이미 장바구니에 존재
CART_ITEM_NOT_FOUND | 404 | 장바구니에 해당 상품 없음
ORDER_NOT_FOUND | 404 | 주문을 찾을 수 없음
INVALID_COUPON | 400 | 유효하지 않은 쿠폰
MINIMUM_ORDER_NOT_MET | 400 | 최소 주문 금액 미달
CANNOT_CANCEL_ORDER | 400 | 취소 불가능한 상태
UNAUTHORIZED_ACCESS | 403 | 권한 없음
INVALID_REQUEST | 400 | 잘못된 요청
INTERNAL_SERVER_ERROR | 500 | 서버 내부 오류


</li>
<li>
<p>페이지네이션 표준</p>
<p>모든 목록 조회 API는 다음 페이지네이션 형식을 따릅니다:</p>
<pre><code class="language-json">{
&quot;pagination&quot;: {
	&quot;current_page&quot;: 1,
	&quot;total_pages&quot;: 10,
	&quot;total_items&quot;: 200,
	&quot;items_per_page&quot;: 20,
	&quot;has_next&quot;: true,
	&quot;has_prev&quot;: false
	}
}
</code></pre>
</li>
</ul>
</li>
<li>
<p>장바구니 API</p>
<ol>
<li>
<p>장바구니 조회</p>
<p><strong>Request</strong></p>
<p><code>GET /cart</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<p><strong>Response</strong></p>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;user_id&quot;: 1,
		&quot;items&quot;: [
			{
				&quot;product_id&quot;: 1,
				&quot;product_name&quot;: &quot;김치찌개&quot;,
				&quot;product_price&quot;: 9000.00,
				&quot;product_status&quot;: &quot;ACTIVE&quot;,
				&quot;store_id&quot;: 1,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;quantity&quot;: 2,
				&quot;subtotal&quot;: 18000.00,
				**&quot;is_available&quot;: true,**
				&quot;created_at&quot;: &quot;2024-02-08T09:00:00Z&quot;,
				&quot;updated_at&quot;: &quot;2024-02-08T09:30:00Z&quot;
			},
			{
				&quot;product_id&quot;: 3,
				&quot;product_name&quot;: &quot;비빔밥&quot;,
				&quot;product_price&quot;: 10000.00,
				&quot;product_status&quot;: &quot;ACTIVE&quot;,
				&quot;store_id&quot;: 1,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;quantity&quot;: 1,
				&quot;subtotal&quot;: 10000.00,
				**&quot;is_available&quot;: true,**
				&quot;created_at&quot;: &quot;2024-02-08T09:15:00Z&quot;,
				&quot;updated_at&quot;: &quot;2024-02-08T09:15:00Z&quot;
			}
		],
		&quot;summary&quot;: {
			&quot;total_items&quot;: 2,
			&quot;total_quantity&quot;: 3,
			&quot;total_price&quot;: 28000.00
			**&quot;delivery_fee&quot;: 3000.00,
			&quot;final_price&quot;: 31000.00**
		}
	},
	&quot;message&quot;: &quot;장바구니 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Success - Empty Cart (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;user_id&quot;: 1,
		&quot;items&quot;: [],
		&quot;summary&quot;: {
			&quot;total_items&quot;: 0,
			&quot;total_quantity&quot;: 0,
			&quot;total_price&quot;: 0.00
		}
	},
	&quot;message&quot;: &quot;장바구니가 비어있습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<p>Fields:
items[].is_available (boolean):</p>
<ul>
<li>상품 재고 &gt; 0 AND product_status = 'ACTIVE' 이면 true</li>
<li>그 외는 false (삭제하지 않고 표시만)</li>
</ul>
</li>
<li>
<p>장바구니 상품 추가</p>
</li>
</ol>
<p><strong>Request</strong></p>
<p><code>POST /cart/items</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;product_id&quot;: 1,
	&quot;quantity&quot;: 2
}
</code></pre>
<p>Fields:</p>
<ul>
<li>product_id (integer, required): 상품 ID</li>
<li>quantity (integer, required): 수량 (1 이상)</li>
<li>이미 존재하면 수량 누적</li>
<li>재고 초과 시 OUT_OF_STOCK</li>
</ul>
<p><strong>Response</strong></p>
<pre><code class="language-json">Success (201 Created):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;product_id&quot;: 1,
		&quot;user_id&quot;: 1,
		&quot;product_name&quot;: &quot;김치찌개&quot;,
		&quot;product_price&quot;: 9000.00,
		&quot;quantity&quot;: 2,
		&quot;subtotal&quot;: 18000.00,
		&quot;created_at&quot;: &quot;2024-02-08T10:30:00Z&quot;,
		&quot;updated_at&quot;: &quot;2024-02-08T10:30:00Z&quot;
	},
	&quot;message&quot;: &quot;장바구니에 추가되었습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Product Not Found (404 Not Found):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;PRODUCT_NOT_FOUND&quot;,
		&quot;message&quot;: &quot;존재하지 않는 상품입니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Out of Stock (400 Bad Request):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;OUT_OF_STOCK&quot;,
		&quot;message&quot;: &quot;재고가 부족합니다. (현재 재고: 1개)&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">~~Error - Already in Cart (409 Conflict):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;ALREADY_IN_CART&quot;,
		&quot;message&quot;: &quot;이미 장바구니에 있는 상품입니다. 수량을 변경하시려면 수정 API를 사용해주세요.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}~~
</code></pre>
<p><strong>→ 상품이 이미 장바구니에 있는 경우:</strong></p>
<p>상품의 수량을 1 증가시키고 200 처리하기</p>
<ol start="3">
<li>장바구니 수량 변경</li>
</ol>
<p><strong>Request</strong></p>
<p><code>PATCH /cart/items/{product_id}</code></p>
<p>Path Parameters:</p>
<ul>
<li>product_id (integer, required): 상품 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;quantity&quot;: 3
}
</code></pre>
<p>Fields:</p>
<ul>
<li>quantity (integer, required): 변경할 최종 수량
<ul>
<li>0 이하일 경우 해당 상품은 장바구니에서 자동 삭제됨</li>
<li>품절/비활성 상품은 자동 삭제하지 않음 (조회 시 is_available=false 표시)</li>
</ul>
</li>
</ul>
<p><strong>Response</strong></p>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;product_id&quot;: 1,
		&quot;user_id&quot;: 1,
		&quot;product_name&quot;: &quot;김치찌개&quot;,
		&quot;product_price&quot;: 9000.00,
		&quot;quantity&quot;: 3,
		&quot;subtotal&quot;: 27000.00,
		&quot;updated_at&quot;: &quot;2024-02-08T10:35:00Z&quot;
	},
	&quot;message&quot;: &quot;수량이 변경되었습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:35:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Not in Cart (404 Not Found):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;CART_ITEM_NOT_FOUND&quot;,
		&quot;message&quot;: &quot;장바구니에 해당 상품이 없습니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:35:00Z&quot;
}
</code></pre>
<ol start="4">
<li>장바구니 상품 삭제 (개별) (각 상품에 대해 삭제버튼 누릴 시 바로 적용)</li>
</ol>
<p><strong>Request</strong></p>
<p><code>DELETE /cart/items/{product_id}</code></p>
<p>Path Parameters:</p>
<ul>
<li>product_id (integer, required): 상품 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<p><strong>Response</strong></p>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;product_id&quot;: 1,
		&quot;deleted&quot;: true
	},
	&quot;message&quot;: &quot;장바구니에서 삭제되었습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:40:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Not in Cart (404 Not Found):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;CART_ITEM_NOT_FOUND&quot;,
		&quot;message&quot;: &quot;장바구니에 해당 상품이 없습니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:40:00Z&quot;
}
</code></pre>
<ol start="5">
<li>장바구니 전체 비우기</li>
</ol>
<p><strong>Request</strong></p>
<p><code>DELETE /cart</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<p><strong>Response</strong></p>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;user_id&quot;: 1,
		&quot;deleted_count&quot;: 5
	},
	&quot;message&quot;: &quot;장바구니가 비워졌습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:45:00Z&quot;
}
</code></pre>
<ol>
<li>
<p>장바구니 선택 비우기</p>
<p><strong>Request</strong></p>
<p><code>DELETE /cart/items</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;item_ids&quot;: [1, 3]
}
</code></pre>
<p>Fields:</p>
<ul>
<li>itemIds (array, required)
<ul>
<li>삭제할 상품 ID 목록</li>
<li>CartItems 테이블의 product_id 값</li>
</ul>
</li>
</ul>
<p><strong>Response</strong></p>
<pre><code class="language-jsx">Sucess (200 OK):
{
  &quot;success&quot;: true,
  &quot;data&quot;: {
    &quot;user_id&quot;: 1,
    &quot;deleted_item_ids&quot;: [1, 3],
    &quot;deleted_count&quot;: 2
  },
  &quot;message&quot;: &quot;선택한 상품이 장바구니에서 삭제되었습니다.&quot;,
  &quot;timestamp&quot;: &quot;2024-02-08T10:45:00Z&quot;
}
</code></pre>
</li>
</ol>
</li>
<li>
<p>금액/쿠폰 계산 모듈</p>
</li>
<li>
<p>Swagger</p>
</li>
</ul>
</li>
<li>
<p><strong>PRE-STUDY</strong></p>
<ul>
<li>Controller: HTTP 요청/응답 처리</li>
<li>Service: 비즈니스 로직(재고 검증, 금액 계산 등)</li>
<li>Repository: DB 접근(JPA 쿼리)</li>
<li>Entity/DTO: DB 모델과 API 응답 모델</li>
</ul>
</li>
<li>
<p><strong>STUDY</strong></p>
<ul>
<li>MySQL: 데이터를 저장하는 창고</li>
<li>JPA(ORM): 자바 객체를 DB 테이블에 자동으로 매핑해주는 자동 번역기
<ul>
<li>DB는 그대로 MySQL 쓰고, 코드에서 SQL을 직접 쓰는 대신 JPA로 객체 저장/조회를 함</li>
<li>JPA: 자바에서 DB 다루는 표준 규격
<ul>
<li>실제로 Spring Boot에서는 보통 Hibernate가 JPA를 구현해줌</li>
</ul>
</li>
</ul>
</li>
<li>복합키 설계
<ul>
<li>JPA에서 CartItem을 다루려면 ID를 어떻게 정의할지가 필요함</li>
<li>복합키 설계가 끝나면 Repository가 깔끔해지고, POST/PATCH/DELETE 로직이 잘 풀림</li>
<li>복합키를 JPA에 알려주는 방법
<ul>
<li><code>@EmbeddedId</code>
<ul>
<li>복합키 클래스를 하나 만들고 (CartItemId), 엔티티에 통째로 박음</li>
<li>ID를 하나의 객체로 들고 있는 느낌</li>
<li>JPA에게 이 클래스는 테이블이 되는 엔티티가 아니라, 엔티티 안에 끼워 넣을 수 있는 값 객체라고 말하는 표식</li>
</ul>
</li>
<li><code>@IdClass</code>
<ul>
<li>엔티티에 userId, productId를 그대로 두고, 바깥에 ‘이 두 개가 PK야’ 라고 선언하는 방식</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>domain
<ul>
<li>비즈니스 데이터의 핵심 모델(엔티티/값 객체)가 모이는 곳
<ul>
<li><code>CartItem</code> : 장바구니 항목이라는 도메인 엔티티</li>
<li><code>CartItemId</code> : 그 엔티티의 식별자를 표현하는 값 객체(Value Object)
<ul>
<li>복합키 → 한 줄(row)을 고유하게 구분하는 키가 2개</li>
<li>JPA는 엔티티를 관리할 때 항상 PK가 무엇인지 알아야함
<ul>
<li>PK가 2개면 JPA에게 PK가 user_id + product_id 두 개 조합이라고 알려줘야 함</li>
<li>대표적 방법이 <code>@EmbeddedId</code> + <code>@Embeddable</code></li>
<li>그때 필요한 PK 묶음 객체가 <code>CartItemId</code></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>CartItemId (복합키 클래스)
<ul>
<li>@Embeddable</li>
<li>Serializable</li>
<li>필드: userId, productId</li>
<li>기본 생성자(protected)</li>
<li>equals/hashCode</li>
</ul>
</li>
<li><code>implements Serializable</code>
<ul>
<li>복합키 클래스는 JPA에서 식별자로 쓰이는데, Hibernate가 내부적으로 캐시/프록시/세션에서 다룰 때 직렬화를 요구하는 경우가 있음</li>
<li>JPA 복합키 클래스는 Serializable 구현이 관례/규칙</li>
</ul>
</li>
<li><code>protected CartItemId() {}</code> 기본 생성자
<ul>
<li>
<p>JPA는 DB에서 값을 읽을 때</p>
<ul>
<li>객체를 빈 껍데기로 만들고</li>
<li>필드를 채워 넣는 방식으로 복원</li>
</ul>
<p>→ 파라미터 없는 생성자가 필요함</p>
</li>
<li>
<p>protected인 이유</p>
<ul>
<li>우리 코드에서 함부로 못 쓰게 하고, JPA만 쓰게 하려고</li>
</ul>
</li>
</ul>
</li>
<li><code>@Column(name=&quot;user_id&quot;)</code> 매핑
<ul>
<li>자바 필드는 보통 userId 처럼 camelCase를 사용하는데</li>
<li>DB 컬럼은 user_id 처럼 snake_case를 사용하기 때문에 정확히 매치시키기 위함</li>
</ul>
</li>
<li><code>equals/hashCode</code>
<ul>
<li>JPA는 엔티티를 PK 기준으로 같은 애인지 비교</li>
<li>복합키는 객체이므로 값 비교가 필요함</li>
<li>equals/hashCode가 없으면, 값은 같은데 객체는 다르기 때문에 다른 PK처럼 취급될 수 있음</li>
<li>userId와 productId가 같으면 같은 PK로 인정하도록 equals/hashCode를 반드시 구현해야함</li>
</ul>
</li>
</ul>
</li>
<li>repository
<ul>
<li>DB 접근(저장소) → DB에 저장/조회/삭제 같은 작업을 ‘메서드 호출’로 하게 해주는 인터페이스
<ul>
<li>원래는 SQL을 직접 써야 하는데, JPA는 save(), findById(), delete() 같은 메서드로 DB를 다룸</li>
<li>Spring Data JPA는 메서드 이름만 보고 SQL을 자동으로 만들어줌</li>
</ul>
</li>
<li><code>public interface CartItemRepository extends JpaRepository&lt;CartItem, CartItemId&gt; {</code>
<ul>
<li>interface인 이유
<ul>
<li>Repository는 구현체를 우리가 만들지 않아도 됨</li>
<li>Spring이 런타임에 자동으로 구현체를 만들어 줌</li>
</ul>
</li>
<li>extends JpaRepository&lt;엔티티, PK타입&gt;
<ul>
<li>CartItem: 이 Repository가 다룰 테이블(엔티티)</li>
<li>CartItemId: PK 타입(복합키라서 CartItemId)</li>
</ul>
</li>
<li>CartItem 테이블을 CartItemId(PK)로 관리하는 레포지토리</li>
</ul>
</li>
<li>JpaRepository를 상속하면 메서드들이 제공됨
<ul>
<li>save(entity) → insert/update</li>
<li>findById(id) → select 1개</li>
<li>findAll() → 전체 조회</li>
<li>delete(entity) / deleteById(id) → 삭제</li>
<li>existsById(id) → 존재 여부</li>
</ul>
</li>
<li><code>List&lt;CartItem&gt; findAllByIdUserId(Integer userId);</code>
<ul>
<li>기본 CRUD로는 부족한 조회이므로 메서드를 또 사용함</li>
<li>id.userId가 userId인 CartItem 전부 가져오란 뜻
<ul>
<li>id.userId → IdUserId로 이어짐</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>controller
<ul>
<li>HTTP 요청/응답 처리(겉단)</li>
</ul>
</li>
<li>service
<ul>
<li>비즈니스 로직(행동)</li>
</ul>
</li>
</ul>
</li>
</ul>
<!-- notionvc: e1f58005-c824-4761-ac29-e6d81b272748 -->

### Challenging (학습하며 어려웠던 점)
- 의존성/프로젝트 설정 문제
    - persistence, Embeddable, Column 해결 불가
    - JPA(=persistence) 의존성이 안 들어가 있음
        - @Entity, @embeddable, @Column 같은 건 JPA 라이브러리에 있는데, build.gradle에 spring-boot-starter-data-jpa가 없고, Gradle sync가 제대로 반영이 안돼있어서 오류 발생
    - build.gradle에 dependency에 JPA 의존성 추가 후, gradle 리로드 했더니 해결!
- 스스로 QnA
    1. `Controller`와 `Service`를 분리하는 이유
        
        `Controller`는 HTTP 입출력/검증/상태코드, `Service`는 ‘도메인 규칙’을 담당하기 때문에 분리함
        
    2. 복합키를 안 쓰고 `id` 단일 PK로 만들면 장바구니에서 어떤 중복 문제가 생길까
        
        장바구니는 ‘유저+상품’이 유일해야 하기 때문에 `(user_id, product_id)`가 자연키
        
    3. ‘원자적 업데이트’가 왜 동시성 문제를 줄이는지
        
        DB가 한 SQL로 증가를 처리해서 ‘읽고-더하고-저장’하므로 경쟁 상태를 줄임
        
    4. `isAvailable`을 `stock > 0`이 아니라 `stock >= quantity`로 바꾼 이유
        
        quantity가 누적돼서 수량이 바뀌는데 그 값을 재고랑 비교해야하기 때문에 사실 stock이 0보다 큰 것은 중요하지 않고, stock과 주문 수량과의 비교가 중요했기 때문
        
    5. 검증 실패를 전역 핸들러에서 한 번에 처리하면 어떤 장점이 있을까
        
        에러 응답 형식을 한 곳에서 통일하는 `ApiResponse`
        
        컨트롤러마다 try-catch 반복 안 해도 됨
        
        프론트가 에러 파싱하기 쉬움
        
    6. 계산 모듈을 Controller에 직접 넣지 않고 서비스로 분리하면 뭐가 좋아질까
        
        재사용 가능(주문/장바구니/테스트)
        
        단위 테스트 쉬움
        
        변경 영향 최소화(쿠폰 규칙 바뀌어도 계산 서비스만 수정)
        
        테스트 관점
        
        - Controller 테스트: HTTP, JSON, validation, status까지 확인해서 무겁고 느림
        - Service 테스트: 비즈니스 규칙만 바로 검증해서 빠르고 단순
        
        → 즉, 수량 규칙/재고 규칙 같은 핵심 로직은 Service 테스트가 더 정확함
        
    7. `addItem` 흐름
        1. `POST /api/v1/cart` 요청이 `CartController.addItem`으로 들어옴
        2. `@Valid`로 `productId`, `quantity` 기본 검증
        3. `CartService.addItem`에서
            1. `quantity >= 1` 확인
            2. 상품 존재 확인
            3. 재고 상한 검증
            4. 기존 장바구니 줄이 있으면 원자 증가, 없으면 신규 insert
        4. 성공 시 `ApiResponse.success` 반환
    8. `updateQuantity`에서 `quantity == 0`일 때 수정이 아니라 삭제로 처리한 이유
        
        수량 변경이 아니라 장바구니 항목 제거의 의미여서 삭제 처리함
        
        장바구니에 수량 0인 row를 남기면 조회/합계/유효성 로직이 불필요하게 복잡해짐
        
    9. `GlobalExceptionHandler`가 없으면 어떤 코드 중복이 생길까
        
        예외 처리 코드가 중복됨
        
        컨트롤러마다 `try-catch` + 에러 응답 포맷 생성(메시지/코드/상태값)이 반복되고, 에러 응답 형태도 API마다 달라지기 쉬움
        
    10. `PriceCalculationService`를 주문 API에 붙일 때 입력 데이터 2가지는 무엇? (`items`, `coupon`을 구체 타입으로)
        
        `items`: `List<PriceItem>`
        
        `coupon`: `CouponInfo`
        
        즉, 시그니처 기준으로 `calculateTotal(items, coupon)`
        
    11. `@Min(0)`으로 막는 것과 Service에서 한 번 더 체크하는 것을 둘 다 두는 이유는 뭘까
        
        DTO 검증 + Service 검증을 둘 다 두는 이유는 방어를 2겹으로 하기 위해서
        
        - DTO: API 입구에서 빠르게 걸러줌 (`@Min, @NotNull`)
        - Service: 내부 호출/예외
- 구현 순서
    1. DB 구조 확정 `mysql/init/schema.sql`
    2. 도메인 모델
        - `CartItemId` 작성
        - `CartItem` 작성: 수량 검증(`setQuantity`), 생성/수정 시각 관리
    3. Repository
        - `CartItemRepository`: 조회/삭제/원자 증가 쿼리
    4. DTO
        - 요청/응답 DTO 작성 (`dto/cart/*`)
    5. Service
        - `CartService`: 조회/추가/수량변경/삭제, 재고 검증, 가용성 계산, 배송비 계산
    6. Controller
        - `CartController`: API 엔드포인트 연결
    7. 예외/검증/문서화
        - `GlobalExceptionHandler`
        - `@Valid` 검증
        - Swagger 주석/설정
    8. 계산 모듈 분리
        - `PriceCalculationService`