# 상품
|Name|Field Name|Type|
|:---:|:---:|:---:|
|상품 번호|itemId|Long|
|상품 이름|itemName|String|
|상품 설명|itemDescription|String|
|카테고리|itemCategory|String|
|가격|itemPrice|int|
|판매 지역|itemLocation|String|
|파일(이미지)|itemImage|String|
|등록 날짜|registerDate|LocalDateTime|
|수정 날짜|updateDate|LocalDateTime|

* 누구든 상품 목록을 조회할 수 있다.
* 누구든 상품 이름으로 상품을 검색할 수 있다.

# 회원과 상품
* 회원은 상품(item) 정보를 등록할 수 있다.
  + 상품 이미지를 등록할 수 있다(추후 구현)
* 권한을 가진 회원은 상품 정보를 수정할 수 있다.
* 권한을 가진 회원은 상품 정보를 삭제할 수 있다.
