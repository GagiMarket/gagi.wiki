# 주문
|Name|Field Name|Type|
|:---:|:---:|:---:|
|주문번호|orderId|Long|
|주문자|member|Member|
|주문상품|item|Item|
|주문상태|orderStatus|ORDER, CANCEL|
|주문일시|orderDate|LocalDateTime|

# 주문과 회원(N:1)
* 회원은 여러개 상품의 주문서를 등록을 할 수 있다.
* 회원은 주문한 상품에 한해서 주문서를 취소를 할 수 있다.
  + 주문 정보 접근 권한을 확인한다.
* 회원은 주문 내역 리스트를 조회할 수 있다.
* 회원은 주문 상세 내역을 조회할 수 있다.

# 주문과 상품(1:1)
* 등록된 상품은 하나의 주문서만 생성될 수 있다.