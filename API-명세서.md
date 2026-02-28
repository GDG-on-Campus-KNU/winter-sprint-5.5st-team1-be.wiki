<h2>공통 사항</h2>
<h3>Base URL</h3>
<p><a href="https://api.example.com/v1"><a href="https://~~~/api/v1">https://~~~/api/v1</a></a></p>
<h3>인증</h3>
<p>모든 API는 JWT 토큰 기반 인증을 사용합니다.(2주차부터)
그전까지는 Authorization
<code>Authorization: Bearer {access_token}</code></p>
<h3>공통 응답 형식</h3>
<pre><code class="language-json">{
	&quot;success&quot;: true,
	&quot;data&quot;: {...},
	&quot;message&quot;: &quot;Success&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<h3>에러 응답 형식</h3>
<pre><code class="language-json">{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;ERROR_CODE&quot;,
		&quot;message&quot;: &quot;Error message&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<hr>
<h1>메뉴(상품) API</h1>
<h2>1. 상품 목록 조회 (페이지네이션)</h2>
<h3>Request</h3>
<p><code>GET /products?page=1&amp;limit=20&amp;store_id=1&amp;status=ACTIVE&amp;search=김치&amp;min_price=5000&amp;max_price=15000&amp;sort=price&amp;order=asc</code></p>
<p>Query Parameters:</p>
<ul>
<li>page (integer, optional): 페이지 번호 (default: 1)</li>
<li>limit (integer, optional): 페이지당 항목 수 (default: 20, max: 100)</li>
<li>store_id (integer, optional): 특정 상점 필터링</li>
<li>status (string, optional): 상품 상태 필터 (ACTIVE, INACTIVE)’</li>
<li>search (string, optional): 검색 키워드 (상품명, 설명 검색)</li>
<li>min_price (decimal, optional): 최소 가격 필터</li>
<li>max_price (decimal, optional): 최대 가격 필터</li>
<li>sort (string, optional): 정렬 기준 (created_at, price, name)</li>
<li>order (string, optional): 정렬 순서 (asc, desc, default: desc)</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;products&quot;: [
			{
				&quot;id&quot;: 1,
				&quot;store_id&quot;: 1,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;name&quot;: &quot;김치찌개&quot;,
				&quot;description&quot;: &quot;얼큰한 김치찌개&quot;,
				&quot;price&quot;: 9000.00,
				&quot;stock&quot;: 50,
				&quot;product_status&quot;: &quot;ACTIVE&quot;,
				&quot;created_at&quot;: &quot;2024-02-01T10:00:00Z&quot;,
				&quot;updated_at&quot;: &quot;2024-02-01T10:00:00Z&quot;
			},
			{
				&quot;id&quot;: 2,
				&quot;store_id&quot;: 1,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;name&quot;: &quot;된장찌개&quot;,
				&quot;description&quot;: &quot;구수한 된장찌개&quot;,
				&quot;price&quot;: 8000.00,
				&quot;stock&quot;: 30,
				&quot;product_status&quot;: &quot;ACTIVE&quot;,
				&quot;created_at&quot;: &quot;2024-02-01T10:05:00Z&quot;,
				&quot;updated_at&quot;: &quot;2024-02-01T10:05:00Z&quot;
			}
		],
		&quot;search_info&quot;: {
      &quot;keyword&quot;: &quot;김치&quot;,
      &quot;result_count&quot;: 2,
      &quot;filters_applied&quot;: {
        &quot;min_price&quot;: 5000.00,
        &quot;max_price&quot;: 15000.00,
        &quot;status&quot;: &quot;ACTIVE&quot;
      }
    },
		&quot;pagination&quot;: {
			&quot;current_page&quot;: 1,
			&quot;total_pages&quot;: 5,
			&quot;total_items&quot;: 100,
			&quot;items_per_page&quot;: 20,
			&quot;has_next&quot;: true,
			&quot;has_prev&quot;: false
		}
	},
	&quot;message&quot;: &quot;상품 목록 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Success - No Results (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;products&quot;: [],
		&quot;search_info&quot;: {
			&quot;keyword&quot;: &quot;존재하지않는상품&quot;,
			&quot;result_count&quot;: 0,
			&quot;filters_applied&quot;: {}
		},
		&quot;pagination&quot;: {
			&quot;current_page&quot;: 1,
			&quot;total_pages&quot;: 0,
			&quot;total_items&quot;: 0,
			&quot;items_per_page&quot;: 20,
			&quot;has_next&quot;: false,
			&quot;has_prev&quot;: false
		}
	},
	&quot;message&quot;: &quot;검색 결과가 없습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<hr>
<h2>2. 상품 상세 조회</h2>
<h3>Request</h3>
<p><code>GET /products/{product_id}</code></p>
<p>Path Parameters:</p>
<ul>
<li>product_id (integer, required): 상품 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;id&quot;: 1,
		&quot;store_id&quot;: 1,
		&quot;store_name&quot;: &quot;맛있는 식당&quot;,
		&quot;store_description&quot;: &quot;정성을 다하는 식당&quot;,
		&quot;name&quot;: &quot;김치찌개&quot;,
		&quot;description&quot;: &quot;얼큰한 김치찌개&quot;,
		&quot;price&quot;: 9000.00,
		&quot;stock&quot;: 50,
		&quot;product_status&quot;: &quot;ACTIVE&quot;,
		&quot;created_at&quot;: &quot;2024-02-01T10:00:00Z&quot;,
		&quot;updated_at&quot;: &quot;2024-02-01T10:00:00Z&quot;
	},
	&quot;message&quot;: &quot;상품 상세 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error (404 Not Found):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;PRODUCT_NOT_FOUND&quot;,
		&quot;message&quot;: &quot;존재하지 않는 상품입니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<hr>
<h2>3. 상점별 상품 목록 조회</h2>
<h3>Request</h3>
<p><code>GET /stores/{store_id}/products?page=1&amp;limit=20</code></p>
<p>Path Parameters:</p>
<ul>
<li>store_id (integer, required): 상점 ID</li>
</ul>
<p>Query Parameters:</p>
<ul>
<li>page (integer, optional): 페이지 번호 (default: 1)</li>
<li>limit (integer, optional): 페이지당 항목 수 (default: 20)</li>
<li>status (string, optional): 상품 상태 필터</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;store&quot;: {
			&quot;id&quot;: 1,
			&quot;name&quot;: &quot;맛있는 식당&quot;,
			&quot;description&quot;: &quot;정성을 다하는 식당&quot;
		},
		&quot;products&quot;: [
			{
				&quot;id&quot;: 1,
				&quot;name&quot;: &quot;김치찌개&quot;,
				&quot;description&quot;: &quot;얼큰한 김치찌개&quot;,
				&quot;price&quot;: 9000.00,
				&quot;stock&quot;: 50,
				&quot;product_status&quot;: &quot;ACTIVE&quot;
			}
		],
		&quot;pagination&quot;: {
			&quot;current_page&quot;: 1,
			&quot;total_pages&quot;: 3,
			&quot;total_items&quot;: 45,
			&quot;items_per_page&quot;: 20,
			&quot;has_next&quot;: true,
			&quot;has_prev&quot;: false
		}
	},
	&quot;message&quot;: &quot;상점 상품 목록 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T10:30:00Z&quot;
}
</code></pre>
<hr>
<h1>장바구니 API</h1>
<h2>1. 장바구니 조회</h2>
<h3>Request</h3>
<p><code>GET /cart</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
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
<hr>
<h2>2. 장바구니 상품 추가</h2>
<h3>Request</h3>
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
<h3>Response</h3>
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
<p><s>409 Conflict를 발생시킬 것인지?</s></p>
<p>상품의 수량을 1 증가시키고 200 처리하기</p>
<hr>
<h2>3. 장바구니 수량 변경</h2>
<h3>Request</h3>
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
<h3>Response</h3>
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
<hr>
<h2>4. 장바구니 상품 삭제 (개별) (각 상품에 대해 삭제버튼 누릴 시 바로 적용)</h2>
<h3>Request</h3>
<p><code>DELETE /cart/items/{product_id}</code></p>
<p>Path Parameters:</p>
<ul>
<li>product_id (integer, required): 상품 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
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
<hr>
<h2>5. 장바구니 전체 비우기</h2>
<h3>Request</h3>
<p><code>DELETE /cart</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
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
<hr>
<h2>6. 장바구니 선택 비우기</h2>
<h3><strong>Request</strong></h3>
<p><code>DELETE /cart/items</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;itemIds&quot;: [1, 3]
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
<h3><strong>Response</strong></h3>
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
<hr>
<h1>주문 API</h1>
<h2>1. 주문 생성</h2>
<h3>Request</h3>
<p><code>POST /orders</code></p>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;items&quot;: [
		{
			&quot;product_id&quot;: 1,
			&quot;quantity&quot;: 2
		},
		{
			&quot;product_id&quot;: 3,
			&quot;quantity&quot;: 1
		}
	],
	&quot;user_coupon_id&quot;: 5,
	&quot;delivery_address&quot;: &quot;서울특별시 강남구 테헤란로 123, 456호&quot;,
	&quot;delivery_fee&quot;: 3000.00
}
</code></pre>
<p>Fields:</p>
<ul>
<li>items (array, required): 주문 상품 목록
<ul>
<li>product_id (integer, required): 상품 ID</li>
<li>quantity (integer, required): 수량</li>
</ul>
</li>
<li>user_coupon_id (integer, optional): 사용할 쿠폰 ID (<a href="http://usercoupons.id/">UserCoupons.id</a>)</li>
<li>delivery_address (string, required): 배송 주소</li>
<li>delivery_fee (decimal, optional): 배송비 (default: 0)</li>
</ul>
<h3>Response</h3>
<pre><code class="language-json">Success (201 Created):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;order&quot;: {
			&quot;id&quot;: 101,
			&quot;user_id&quot;: 1,
			&quot;user_coupon_id&quot;: 5,
			&quot;order_status&quot;: &quot;PENDING&quot;,
			&quot;delivery_address&quot;: &quot;서울특별시 강남구 테헤란로 123, 456호&quot;,
			&quot;total_product_price&quot;: 28000.00,
			&quot;discount_amount&quot;: 3000.00,
			&quot;delivery_fee&quot;: 3000.00,
			&quot;final_price&quot;: 28000.00,
			&quot;created_at&quot;: &quot;2024-02-08T11:00:00Z&quot;,
			&quot;updated_at&quot;: &quot;2024-02-08T11:00:00Z&quot;
		},
		&quot;order_items&quot;: [
			{
				&quot;product_id&quot;: 1,
				&quot;product_name&quot;: &quot;김치찌개&quot;,
				&quot;quantity&quot;: 2,
				&quot;unit_price&quot;: 9000.00,
				&quot;subtotal&quot;: 18000.00
			},
			{
				&quot;product_id&quot;: 3,
				&quot;product_name&quot;: &quot;비빔밥&quot;,
				&quot;quantity&quot;: 1,
				&quot;unit_price&quot;: 10000.00,
				&quot;subtotal&quot;: 10000.00
			}
		],
		&quot;coupon_applied&quot;: {
			&quot;coupon_id&quot;: 2,
			&quot;coupon_name&quot;: &quot;신규가입 할인&quot;,
			&quot;discount_amount&quot;: 3000.00
		}
	},
	&quot;message&quot;: &quot;주문이 생성되었습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T11:00:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Out of Stock (400 Bad Request):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;OUT_OF_STOCK&quot;,
		&quot;message&quot;: &quot;재고가 부족한 상품이 있습니다.&quot;,
		&quot;details&quot;: [
			{
				&quot;product_id&quot;: 1,
				&quot;product_name&quot;: &quot;김치찌개&quot;,
				&quot;requested&quot;: 5,
				&quot;available&quot;: 3
			}
		]
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:00:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Invalid Coupon (400 Bad Request):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;INVALID_COUPON&quot;,
		&quot;message&quot;: &quot;사용할 수 없는 쿠폰입니다.&quot;,
		&quot;reason&quot;: &quot;ALREADY_USED&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:00:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Minimum Order Not Met (400 Bad Request):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;MINIMUM_ORDER_NOT_MET&quot;,
		&quot;message&quot;: &quot;최소 주문 금액을 충족하지 못했습니다.&quot;,
		&quot;details&quot;: {
			&quot;current_amount&quot;: 15000.00,
			&quot;minimum_required&quot;: 20000.00
		}
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:00:00Z&quot;
}
</code></pre>
<hr>
<h2>2. 주문 목록 조회 (페이지네이션)</h2>
<h3>Request</h3>
<p><code>GET /orders?page=1&amp;limit=10&amp;status=PENDING</code></p>
<p>Query Parameters:</p>
<ul>
<li>page (integer, optional): 페이지 번호 (default: 1)</li>
<li>limit (integer, optional): 페이지당 항목 수 (default: 10)</li>
<li>status (string, optional): 주문 상태 필터 (PENDING, CONFIRMED, SHIPPING, DELIVERED, CANCELLED)</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;orders&quot;: [
			{
				&quot;id&quot;: 101,
				&quot;order_status&quot;: &quot;PENDING&quot;,
				&quot;total_product_price&quot;: 28000.00,
				&quot;discount_amount&quot;: 3000.00,
				&quot;delivery_fee&quot;: 3000.00,
				&quot;final_price&quot;: 28000.00,
				&quot;delivery_address&quot;: &quot;서울특별시 강남구 테헤란로 123, 456호&quot;,
				&quot;created_at&quot;: &quot;2024-02-08T11:00:00Z&quot;,
				&quot;item_count&quot;: 2
			},
			{
				&quot;id&quot;: 100,
				&quot;order_status&quot;: &quot;DELIVERED&quot;,
				&quot;total_product_price&quot;: 35000.00,
				&quot;discount_amount&quot;: 0.00,
				&quot;delivery_fee&quot;: 3000.00,
				&quot;final_price&quot;: 38000.00,
				&quot;delivery_address&quot;: &quot;서울특별시 강남구 테헤란로 123, 456호&quot;,
				&quot;created_at&quot;: &quot;2024-02-07T15:30:00Z&quot;,
				&quot;item_count&quot;: 3
			}
		],
		&quot;pagination&quot;: {
			&quot;current_page&quot;: 1,
			&quot;total_pages&quot;: 5,
			&quot;total_items&quot;: 48,
			&quot;items_per_page&quot;: 10,
			&quot;has_next&quot;: true,
			&quot;has_prev&quot;: false
		}
	},
	&quot;message&quot;: &quot;주문 목록 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T11:05:00Z&quot;
}
</code></pre>
<hr>
<h2>3. 주문 상세 조회</h2>
<h3>Request</h3>
<p><code>GET /orders/{order_id}</code></p>
<p>Path Parameters:</p>
<ul>
<li>order_id (integer, required): 주문 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;order&quot;: {
			&quot;id&quot;: 101,
			&quot;user_id&quot;: 1,
			&quot;user_coupon_id&quot;: 5,
			&quot;order_status&quot;: &quot;PENDING&quot;,
			&quot;delivery_address&quot;: &quot;서울특별시 강남구 테헤란로 123, 456호&quot;,
			&quot;total_product_price&quot;: 28000.00,
			&quot;discount_amount&quot;: 3000.00,
			&quot;delivery_fee&quot;: 3000.00,
			&quot;final_price&quot;: 28000.00,
			&quot;created_at&quot;: &quot;2024-02-08T11:00:00Z&quot;,
			&quot;updated_at&quot;: &quot;2024-02-08T11:00:00Z&quot;
		},
		&quot;order_items&quot;: [
			{
				&quot;product_id&quot;: 1,
				&quot;product_name&quot;: &quot;김치찌개&quot;,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;quantity&quot;: 2,
				&quot;unit_price&quot;: 9000.00,
				&quot;subtotal&quot;: 18000.00,
				&quot;created_at&quot;: &quot;2024-02-08T11:00:00Z&quot;
			},
			{
				&quot;product_id&quot;: 3,
				&quot;product_name&quot;: &quot;비빔밥&quot;,
				&quot;store_name&quot;: &quot;맛있는 식당&quot;,
				&quot;quantity&quot;: 1,
				&quot;unit_price&quot;: 10000.00,
				&quot;subtotal&quot;: 10000.00,
				&quot;created_at&quot;: &quot;2024-02-08T11:00:00Z&quot;
			}
		],
		&quot;coupon&quot;: {
			&quot;user_coupon_id&quot;: 5,
			&quot;coupon_id&quot;: 2,
			&quot;coupon_name&quot;: &quot;신규가입 할인&quot;,
			&quot;coupon_type&quot;: &quot;FIXED&quot;,
			&quot;discount_value&quot;: 3000.00,
			&quot;discount_amount&quot;: 3000.00
		}
	},
	&quot;message&quot;: &quot;주문 상세 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T11:05:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Order Not Found (404 Not Found):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;ORDER_NOT_FOUND&quot;,
		&quot;message&quot;: &quot;존재하지 않는 주문입니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:05:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Unauthorized (403 Forbidden):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;UNAUTHORIZED_ACCESS&quot;,
		&quot;message&quot;: &quot;본인의 주문만 조회할 수 있습니다.&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:05:00Z&quot;
}
</code></pre>
<hr>
<h2>4. 주문 취소</h2>
<h3>Request</h3>
<p><code>PATCH /orders/{order_id}/cancel</code></p>
<p>Path Parameters:</p>
<ul>
<li>order_id (integer, required): 주문 ID</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<pre><code class="language-json">Request Body:
{
	&quot;cancel_reason&quot;: &quot;단순 변심&quot;
}
</code></pre>
<p>Fields:</p>
<ul>
<li>cancel_reason (string, optional): 취소 사유</li>
</ul>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
		&quot;order_id&quot;: 101,
		&quot;order_status&quot;: &quot;CANCELLED&quot;,
		&quot;cancel_reason&quot;: &quot;단순 변심&quot;,
		&quot;cancelled_at&quot;: &quot;2024-02-08T11:10:00Z&quot;,
		&quot;refund_amount&quot;: 28000.00
	},
	&quot;message&quot;: &quot;주문이 취소되었습니다.&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T11:10:00Z&quot;
}
</code></pre>
<pre><code class="language-json">Error - Cannot Cancel (400 Bad Request):
{
	&quot;success&quot;: false,
	&quot;error&quot;: {
		&quot;code&quot;: &quot;CANNOT_CANCEL_ORDER&quot;,
		&quot;message&quot;: &quot;배송 중인 주문은 취소할 수 없습니다.&quot;,
		&quot;current_status&quot;: &quot;SHIPPING&quot;
	},
	&quot;timestamp&quot;: &quot;2024-02-08T11:10:00Z&quot;
}
</code></pre>
<hr>
<h2>5. 사용 가능한 쿠폰 조회</h2>
<h3>Request</h3>
<p><code>GET /coupons/available?total_price=25000</code></p>
<p>Query Parameters:</p>
<ul>
<li>total_price (decimal, optional): 주문 예정 금액 (쿠폰 적용 가능 여부 확인용)</li>
</ul>
<pre><code class="language-json">Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
</code></pre>
<h3>Response</h3>
<pre><code class="language-json">Success (200 OK):
{
	&quot;success&quot;: true,
	&quot;data&quot;: {
	&quot;available_coupons&quot;: [
			{
				&quot;user_coupon_id&quot;: 5,
				&quot;coupon_id&quot;: 2,
				&quot;coupon_name&quot;: &quot;신규가입 할인&quot;,
				&quot;coupon_type&quot;: &quot;FIXED&quot;,
				&quot;discount_value&quot;: 3000.00,
				&quot;min_order_price&quot;: 20000.00,
				&quot;description&quot;: &quot;신규가입 고객 3,000원 할인&quot;,
				&quot;expired_at&quot;: &quot;2024-03-08T23:59:59Z&quot;,
				&quot;is_applicable&quot;: true,
				&quot;expected_discount&quot;: 3000.00
			},
			{
				&quot;user_coupon_id&quot;: 6,
				&quot;coupon_id&quot;: 3,
				&quot;coupon_name&quot;: &quot;10% 할인 쿠폰&quot;,
				&quot;coupon_type&quot;: &quot;PERCENTAGE&quot;,
				&quot;discount_value&quot;: 10.00,
				&quot;min_order_price&quot;: 30000.00,
				&quot;description&quot;: &quot;전 상품 10% 할인&quot;,
				&quot;expired_at&quot;: &quot;2024-04-08T23:59:59Z&quot;,
				&quot;is_applicable&quot;: false,
				&quot;expected_discount&quot;: 0.00,
				&quot;reason&quot;: &quot;최소 주문 금액 미달 (30,000원 이상)&quot;
			}
		],
	&quot;total_available&quot;: 1
	},
	&quot;message&quot;: &quot;사용 가능한 쿠폰 조회 성공&quot;,
	&quot;timestamp&quot;: &quot;2024-02-08T11:15:00Z&quot;
}
</code></pre>
<hr>
<h2>에러 코드 정리</h2>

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


<hr>
<h2>페이지네이션 표준</h2>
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
<!-- notionvc: a92c88bc-69f0-4dd7-ad34-c1af8a97a2db -->## 공통 사항

### Base URL

[https://~~~/api/v1](https://api.example.com/v1)

### 인증

모든 API는 JWT 토큰 기반 인증을 사용합니다.(2주차부터)
그전까지는 Authorization
`Authorization: Bearer {access_token}`

### 공통 응답 형식

```json
{
	"success": true,
	"data": {...},
	"message": "Success",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

### 에러 응답 형식

```json
{
	"success": false,
	"error": {
		"code": "ERROR_CODE",
		"message": "Error message"
	},
	"timestamp": "2024-02-08T10:30:00Z"
}
```

---

# 메뉴(상품) API

## 1. 상품 목록 조회 (페이지네이션)

### Request

`GET /products?page=1&limit=20&store_id=1&status=ACTIVE&search=김치&min_price=5000&max_price=15000&sort=price&order=asc`

Query Parameters:

- page (integer, optional): 페이지 번호 (default: 1)
- limit (integer, optional): 페이지당 항목 수 (default: 20, max: 100)
- store_id (integer, optional): 특정 상점 필터링
- status (string, optional): 상품 상태 필터 (ACTIVE, INACTIVE)’
- search (string, optional): 검색 키워드 (상품명, 설명 검색)
- min_price (decimal, optional): 최소 가격 필터
- max_price (decimal, optional): 최대 가격 필터
- sort (string, optional): 정렬 기준 (created_at, price, name)
- order (string, optional): 정렬 순서 (asc, desc, default: desc)

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"products": [
			{
				"id": 1,
				"store_id": 1,
				"store_name": "맛있는 식당",
				"name": "김치찌개",
				"description": "얼큰한 김치찌개",
				"price": 9000.00,
				"stock": 50,
				"product_status": "ACTIVE",
				"created_at": "2024-02-01T10:00:00Z",
				"updated_at": "2024-02-01T10:00:00Z"
			},
			{
				"id": 2,
				"store_id": 1,
				"store_name": "맛있는 식당",
				"name": "된장찌개",
				"description": "구수한 된장찌개",
				"price": 8000.00,
				"stock": 30,
				"product_status": "ACTIVE",
				"created_at": "2024-02-01T10:05:00Z",
				"updated_at": "2024-02-01T10:05:00Z"
			}
		],
		"search_info": {
      "keyword": "김치",
      "result_count": 2,
      "filters_applied": {
        "min_price": 5000.00,
        "max_price": 15000.00,
        "status": "ACTIVE"
      }
    },
		"pagination": {
			"current_page": 1,
			"total_pages": 5,
			"total_items": 100,
			"items_per_page": 20,
			"has_next": true,
			"has_prev": false
		}
	},
	"message": "상품 목록 조회 성공",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
Success - No Results (200 OK):
{
	"success": true,
	"data": {
		"products": [],
		"search_info": {
			"keyword": "존재하지않는상품",
			"result_count": 0,
			"filters_applied": {}
		},
		"pagination": {
			"current_page": 1,
			"total_pages": 0,
			"total_items": 0,
			"items_per_page": 20,
			"has_next": false,
			"has_prev": false
		}
	},
	"message": "검색 결과가 없습니다.",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

---

## 2. 상품 상세 조회

### Request

`GET /products/{product_id}`

Path Parameters:

- product_id (integer, required): 상품 ID

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"id": 1,
		"store_id": 1,
		"store_name": "맛있는 식당",
		"store_description": "정성을 다하는 식당",
		"name": "김치찌개",
		"description": "얼큰한 김치찌개",
		"price": 9000.00,
		"stock": 50,
		"product_status": "ACTIVE",
		"created_at": "2024-02-01T10:00:00Z",
		"updated_at": "2024-02-01T10:00:00Z"
	},
	"message": "상품 상세 조회 성공",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
Error (404 Not Found):
{
	"success": false,
	"error": {
		"code": "PRODUCT_NOT_FOUND",
		"message": "존재하지 않는 상품입니다."
	},
	"timestamp": "2024-02-08T10:30:00Z"
}
```

---

## 3. 상점별 상품 목록 조회

### Request

`GET /stores/{store_id}/products?page=1&limit=20`

Path Parameters:

- store_id (integer, required): 상점 ID

Query Parameters:

- page (integer, optional): 페이지 번호 (default: 1)
- limit (integer, optional): 페이지당 항목 수 (default: 20)
- status (string, optional): 상품 상태 필터

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"store": {
			"id": 1,
			"name": "맛있는 식당",
			"description": "정성을 다하는 식당"
		},
		"products": [
			{
				"id": 1,
				"name": "김치찌개",
				"description": "얼큰한 김치찌개",
				"price": 9000.00,
				"stock": 50,
				"product_status": "ACTIVE"
			}
		],
		"pagination": {
			"current_page": 1,
			"total_pages": 3,
			"total_items": 45,
			"items_per_page": 20,
			"has_next": true,
			"has_prev": false
		}
	},
	"message": "상점 상품 목록 조회 성공",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

---

# 장바구니 API

## 1. 장바구니 조회

### Request

`GET /cart`

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"user_id": 1,
		"items": [
			{
				"product_id": 1,
				"product_name": "김치찌개",
				"product_price": 9000.00,
				"product_status": "ACTIVE",
				"store_id": 1,
				"store_name": "맛있는 식당",
				"quantity": 2,
				"subtotal": 18000.00,
				**"is_available": true,**
				"created_at": "2024-02-08T09:00:00Z",
				"updated_at": "2024-02-08T09:30:00Z"
			},
			{
				"product_id": 3,
				"product_name": "비빔밥",
				"product_price": 10000.00,
				"product_status": "ACTIVE",
				"store_id": 1,
				"store_name": "맛있는 식당",
				"quantity": 1,
				"subtotal": 10000.00,
				**"is_available": true,**
				"created_at": "2024-02-08T09:15:00Z",
				"updated_at": "2024-02-08T09:15:00Z"
			}
		],
		"summary": {
			"total_items": 2,
			"total_quantity": 3,
			"total_price": 28000.00
			**"delivery_fee": 3000.00,
			"final_price": 31000.00**
		}
	},
	"message": "장바구니 조회 성공",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
Success - Empty Cart (200 OK):
{
	"success": true,
	"data": {
		"user_id": 1,
		"items": [],
		"summary": {
			"total_items": 0,
			"total_quantity": 0,
			"total_price": 0.00
		}
	},
	"message": "장바구니가 비어있습니다.",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

Fields:
items[].is_available (boolean):

- 상품 재고 > 0 AND product_status = 'ACTIVE' 이면 true
- 그 외는 false (삭제하지 않고 표시만)

---

## 2. 장바구니 상품 추가

### Request

`POST /cart/items`

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

```json
Request Body:
{
	"product_id": 1,
	"quantity": 2
}
```

Fields:

- product_id (integer, required): 상품 ID
- quantity (integer, required): 수량 (1 이상)
- 이미 존재하면 수량 누적
- 재고 초과 시 OUT_OF_STOCK

### Response

```json
Success (201 Created):
{
	"success": true,
	"data": {
		"product_id": 1,
		"user_id": 1,
		"product_name": "김치찌개",
		"product_price": 9000.00,
		"quantity": 2,
		"subtotal": 18000.00,
		"created_at": "2024-02-08T10:30:00Z",
		"updated_at": "2024-02-08T10:30:00Z"
	},
	"message": "장바구니에 추가되었습니다.",
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
Error - Product Not Found (404 Not Found):
{
	"success": false,
	"error": {
		"code": "PRODUCT_NOT_FOUND",
		"message": "존재하지 않는 상품입니다."
	},
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
Error - Out of Stock (400 Bad Request):
{
	"success": false,
	"error": {
		"code": "OUT_OF_STOCK",
		"message": "재고가 부족합니다. (현재 재고: 1개)"
	},
	"timestamp": "2024-02-08T10:30:00Z"
}
```

```json
~~Error - Already in Cart (409 Conflict):
{
	"success": false,
	"error": {
		"code": "ALREADY_IN_CART",
		"message": "이미 장바구니에 있는 상품입니다. 수량을 변경하시려면 수정 API를 사용해주세요."
	},
	"timestamp": "2024-02-08T10:30:00Z"
}~~
```

**→ 상품이 이미 장바구니에 있는 경우:**

~~409 Conflict를 발생시킬 것인지?~~

상품의 수량을 1 증가시키고 200 처리하기

---

## 3. 장바구니 수량 변경

### Request

`PATCH /cart/items/{product_id}`

Path Parameters:

- product_id (integer, required): 상품 ID

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

```json
Request Body:
{
	"quantity": 3
}
```

Fields:

- quantity (integer, required): 변경할 최종 수량
    - 0 이하일 경우 해당 상품은 장바구니에서 자동 삭제됨
    - 품절/비활성 상품은 자동 삭제하지 않음 (조회 시 is_available=false 표시)

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"product_id": 1,
		"user_id": 1,
		"product_name": "김치찌개",
		"product_price": 9000.00,
		"quantity": 3,
		"subtotal": 27000.00,
		"updated_at": "2024-02-08T10:35:00Z"
	},
	"message": "수량이 변경되었습니다.",
	"timestamp": "2024-02-08T10:35:00Z"
}
```

```json
Error - Not in Cart (404 Not Found):
{
	"success": false,
	"error": {
		"code": "CART_ITEM_NOT_FOUND",
		"message": "장바구니에 해당 상품이 없습니다."
	},
	"timestamp": "2024-02-08T10:35:00Z"
}
```

---

## 4. 장바구니 상품 삭제 (개별) (각 상품에 대해 삭제버튼 누릴 시 바로 적용)

### Request

`DELETE /cart/items/{product_id}`

Path Parameters:

- product_id (integer, required): 상품 ID

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"product_id": 1,
		"deleted": true
	},
	"message": "장바구니에서 삭제되었습니다.",
	"timestamp": "2024-02-08T10:40:00Z"
}
```

```json
Error - Not in Cart (404 Not Found):
{
	"success": false,
	"error": {
		"code": "CART_ITEM_NOT_FOUND",
		"message": "장바구니에 해당 상품이 없습니다."
	},
	"timestamp": "2024-02-08T10:40:00Z"
}
```

---

## 5. 장바구니 전체 비우기

### Request

`DELETE /cart`

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"user_id": 1,
		"deleted_count": 5
	},
	"message": "장바구니가 비워졌습니다.",
	"timestamp": "2024-02-08T10:45:00Z"
}
```

---

## 6. 장바구니 선택 비우기

### **Request**

`DELETE /cart/items`

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

```json
Request Body:
{
	"itemIds": [1, 3]
}
```

Fields:

- itemIds (array, required)
    - 삭제할 상품 ID 목록
    - CartItems 테이블의 product_id 값

### **Response**

```jsx
Sucess (200 OK):
{
  "success": true,
  "data": {
    "user_id": 1,
    "deleted_item_ids": [1, 3],
    "deleted_count": 2
  },
  "message": "선택한 상품이 장바구니에서 삭제되었습니다.",
  "timestamp": "2024-02-08T10:45:00Z"
}
```

---

# 주문 API

## 1. 주문 생성

### Request

`POST /orders`

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

```json
Request Body:
{
	"items": [
		{
			"product_id": 1,
			"quantity": 2
		},
		{
			"product_id": 3,
			"quantity": 1
		}
	],
	"user_coupon_id": 5,
	"delivery_address": "서울특별시 강남구 테헤란로 123, 456호",
	"delivery_fee": 3000.00
}
```

Fields:

- items (array, required): 주문 상품 목록
    - product_id (integer, required): 상품 ID
    - quantity (integer, required): 수량
- user_coupon_id (integer, optional): 사용할 쿠폰 ID ([[UserCoupons.id](http://usercoupons.id/)](http://usercoupons.id/))
- delivery_address (string, required): 배송 주소
- delivery_fee (decimal, optional): 배송비 (default: 0)

### Response

```json
Success (201 Created):
{
	"success": true,
	"data": {
		"order": {
			"id": 101,
			"user_id": 1,
			"user_coupon_id": 5,
			"order_status": "PENDING",
			"delivery_address": "서울특별시 강남구 테헤란로 123, 456호",
			"total_product_price": 28000.00,
			"discount_amount": 3000.00,
			"delivery_fee": 3000.00,
			"final_price": 28000.00,
			"created_at": "2024-02-08T11:00:00Z",
			"updated_at": "2024-02-08T11:00:00Z"
		},
		"order_items": [
			{
				"product_id": 1,
				"product_name": "김치찌개",
				"quantity": 2,
				"unit_price": 9000.00,
				"subtotal": 18000.00
			},
			{
				"product_id": 3,
				"product_name": "비빔밥",
				"quantity": 1,
				"unit_price": 10000.00,
				"subtotal": 10000.00
			}
		],
		"coupon_applied": {
			"coupon_id": 2,
			"coupon_name": "신규가입 할인",
			"discount_amount": 3000.00
		}
	},
	"message": "주문이 생성되었습니다.",
	"timestamp": "2024-02-08T11:00:00Z"
}
```

```json
Error - Out of Stock (400 Bad Request):
{
	"success": false,
	"error": {
		"code": "OUT_OF_STOCK",
		"message": "재고가 부족한 상품이 있습니다.",
		"details": [
			{
				"product_id": 1,
				"product_name": "김치찌개",
				"requested": 5,
				"available": 3
			}
		]
	},
	"timestamp": "2024-02-08T11:00:00Z"
}
```

```json
Error - Invalid Coupon (400 Bad Request):
{
	"success": false,
	"error": {
		"code": "INVALID_COUPON",
		"message": "사용할 수 없는 쿠폰입니다.",
		"reason": "ALREADY_USED"
	},
	"timestamp": "2024-02-08T11:00:00Z"
}
```

```json
Error - Minimum Order Not Met (400 Bad Request):
{
	"success": false,
	"error": {
		"code": "MINIMUM_ORDER_NOT_MET",
		"message": "최소 주문 금액을 충족하지 못했습니다.",
		"details": {
			"current_amount": 15000.00,
			"minimum_required": 20000.00
		}
	},
	"timestamp": "2024-02-08T11:00:00Z"
}
```

---

## 2. 주문 목록 조회 (페이지네이션)

### Request

`GET /orders?page=1&limit=10&status=PENDING`

Query Parameters:

- page (integer, optional): 페이지 번호 (default: 1)
- limit (integer, optional): 페이지당 항목 수 (default: 10)
- status (string, optional): 주문 상태 필터 (PENDING, CONFIRMED, SHIPPING, DELIVERED, CANCELLED)

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"orders": [
			{
				"id": 101,
				"order_status": "PENDING",
				"total_product_price": 28000.00,
				"discount_amount": 3000.00,
				"delivery_fee": 3000.00,
				"final_price": 28000.00,
				"delivery_address": "서울특별시 강남구 테헤란로 123, 456호",
				"created_at": "2024-02-08T11:00:00Z",
				"item_count": 2
			},
			{
				"id": 100,
				"order_status": "DELIVERED",
				"total_product_price": 35000.00,
				"discount_amount": 0.00,
				"delivery_fee": 3000.00,
				"final_price": 38000.00,
				"delivery_address": "서울특별시 강남구 테헤란로 123, 456호",
				"created_at": "2024-02-07T15:30:00Z",
				"item_count": 3
			}
		],
		"pagination": {
			"current_page": 1,
			"total_pages": 5,
			"total_items": 48,
			"items_per_page": 10,
			"has_next": true,
			"has_prev": false
		}
	},
	"message": "주문 목록 조회 성공",
	"timestamp": "2024-02-08T11:05:00Z"
}
```

---

## 3. 주문 상세 조회

### Request

`GET /orders/{order_id}`

Path Parameters:

- order_id (integer, required): 주문 ID

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"order": {
			"id": 101,
			"user_id": 1,
			"user_coupon_id": 5,
			"order_status": "PENDING",
			"delivery_address": "서울특별시 강남구 테헤란로 123, 456호",
			"total_product_price": 28000.00,
			"discount_amount": 3000.00,
			"delivery_fee": 3000.00,
			"final_price": 28000.00,
			"created_at": "2024-02-08T11:00:00Z",
			"updated_at": "2024-02-08T11:00:00Z"
		},
		"order_items": [
			{
				"product_id": 1,
				"product_name": "김치찌개",
				"store_name": "맛있는 식당",
				"quantity": 2,
				"unit_price": 9000.00,
				"subtotal": 18000.00,
				"created_at": "2024-02-08T11:00:00Z"
			},
			{
				"product_id": 3,
				"product_name": "비빔밥",
				"store_name": "맛있는 식당",
				"quantity": 1,
				"unit_price": 10000.00,
				"subtotal": 10000.00,
				"created_at": "2024-02-08T11:00:00Z"
			}
		],
		"coupon": {
			"user_coupon_id": 5,
			"coupon_id": 2,
			"coupon_name": "신규가입 할인",
			"coupon_type": "FIXED",
			"discount_value": 3000.00,
			"discount_amount": 3000.00
		}
	},
	"message": "주문 상세 조회 성공",
	"timestamp": "2024-02-08T11:05:00Z"
}
```

```json
Error - Order Not Found (404 Not Found):
{
	"success": false,
	"error": {
		"code": "ORDER_NOT_FOUND",
		"message": "존재하지 않는 주문입니다."
	},
	"timestamp": "2024-02-08T11:05:00Z"
}
```

```json
Error - Unauthorized (403 Forbidden):
{
	"success": false,
	"error": {
		"code": "UNAUTHORIZED_ACCESS",
		"message": "본인의 주문만 조회할 수 있습니다."
	},
	"timestamp": "2024-02-08T11:05:00Z"
}
```

---

## 4. 주문 취소

### Request

`PATCH /orders/{order_id}/cancel`

Path Parameters:

- order_id (integer, required): 주문 ID

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

```json
Request Body:
{
	"cancel_reason": "단순 변심"
}
```

Fields:

- cancel_reason (string, optional): 취소 사유

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
		"order_id": 101,
		"order_status": "CANCELLED",
		"cancel_reason": "단순 변심",
		"cancelled_at": "2024-02-08T11:10:00Z",
		"refund_amount": 28000.00
	},
	"message": "주문이 취소되었습니다.",
	"timestamp": "2024-02-08T11:10:00Z"
}
```

```json
Error - Cannot Cancel (400 Bad Request):
{
	"success": false,
	"error": {
		"code": "CANNOT_CANCEL_ORDER",
		"message": "배송 중인 주문은 취소할 수 없습니다.",
		"current_status": "SHIPPING"
	},
	"timestamp": "2024-02-08T11:10:00Z"
}
```

---

## 5. 사용 가능한 쿠폰 조회

### Request

`GET /coupons/available?total_price=25000`

Query Parameters:

- total_price (decimal, optional): 주문 예정 금액 (쿠폰 적용 가능 여부 확인용)

```json
Request Headers:
Authorization: Bearer {access_token}
Content-Type: application/json
```

### Response

```json
Success (200 OK):
{
	"success": true,
	"data": {
	"available_coupons": [
			{
				"user_coupon_id": 5,
				"coupon_id": 2,
				"coupon_name": "신규가입 할인",
				"coupon_type": "FIXED",
				"discount_value": 3000.00,
				"min_order_price": 20000.00,
				"description": "신규가입 고객 3,000원 할인",
				"expired_at": "2024-03-08T23:59:59Z",
				"is_applicable": true,
				"expected_discount": 3000.00
			},
			{
				"user_coupon_id": 6,
				"coupon_id": 3,
				"coupon_name": "10% 할인 쿠폰",
				"coupon_type": "PERCENTAGE",
				"discount_value": 10.00,
				"min_order_price": 30000.00,
				"description": "전 상품 10% 할인",
				"expired_at": "2024-04-08T23:59:59Z",
				"is_applicable": false,
				"expected_discount": 0.00,
				"reason": "최소 주문 금액 미달 (30,000원 이상)"
			}
		],
	"total_available": 1
	},
	"message": "사용 가능한 쿠폰 조회 성공",
	"timestamp": "2024-02-08T11:15:00Z"
}
```

---

## 에러 코드 정리

| Code | HTTP Status | Description |
| --- | --- | --- |
| PRODUCT_NOT_FOUND | 404 | 상품을 찾을 수 없음 |
| OUT_OF_STOCK | 400 | 재고 부족 |
| ALREADY_IN_CART | 409 | 이미 장바구니에 존재 |
| CART_ITEM_NOT_FOUND | 404 | 장바구니에 해당 상품 없음 |
| ORDER_NOT_FOUND | 404 | 주문을 찾을 수 없음 |
| INVALID_COUPON | 400 | 유효하지 않은 쿠폰 |
| MINIMUM_ORDER_NOT_MET | 400 | 최소 주문 금액 미달 |
| CANNOT_CANCEL_ORDER | 400 | 취소 불가능한 상태 |
| UNAUTHORIZED_ACCESS | 403 | 권한 없음 |
| INVALID_REQUEST | 400 | 잘못된 요청 |
| INTERNAL_SERVER_ERROR | 500 | 서버 내부 오류 |

---

## 페이지네이션 표준

모든 목록 조회 API는 다음 페이지네이션 형식을 따릅니다:

```json
{
"pagination": {
	"current_page": 1,
	"total_pages": 10,
	"total_items": 200,
	"items_per_page": 20,
	"has_next": true,
	"has_prev": false
	}
}
```