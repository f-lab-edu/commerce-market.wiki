
![스크린샷 2023-09-02 오후 11 27 41](https://github.com/f-lab-edu/commerce-market/assets/96982575/26c6e547-77c6-49b5-ba70-8a2ba7c850a5)


ERD PDF파일 첨부하겠습니다.
[ERD.pdf](https://github.com/f-lab-edu/commerce-market/files/12504159/ERD.pdf)


### `product` : `cart`

- `cart → product` **단방향 1:1**
- `product`에서 `cart`의 정보를 알 필요가 없습니다.
- 예를들면 `cart`(장바구니)가 여러개의 상품을 가질수 있지만 `product`(상품) 측에서 어떤 사용자의 `cart`(장바구니)의 정보를 추적할 필요가 없습니다.
- “하나의 상품은 여러개의 장바구니에 포함될 수 있다.”라는 말은 맞지만, `product → cart` 참조가 필요없습니다.
- 즉, **데이터관점에서 보면 일대다 관계를 맺어줄 필요가 없습니다.**

### `product` : `wish_list`

- `wish_list` → `product` **단방향 1:1**
- `product`에서 `wish_list`의 정보를 알 필요가 없습니다.
- 해당 연관관계를 one to one 으로 풀어낸것도 product : cart 와 같은 맥락입니다.

### `product` : `seller`

- **양방향 1:N**
- 기능적인 관점에서 판매자가 어떤 상품을 판매 하는지 알아야 하고, 상품을 판매하는 사용자의 정보도 파악할 수 있어야 합니다.

### `order` : `order_product` : `product`

- `order → order_product` **단방향 1:N**
- `order_prdocut → product` **단방향 M:1**
- many-to-many 관계를 조인테이블을 사용하여 1:N, M:1 관계로 풀었습니다.

### `market_user` : `seller`

- `market_user → seller` **단방향 one to zero-or-one**

### `market_user` : `cart`

- `cart → user` **단방향 1:1**
- 사용자 정보에서 장바구니를 조회할 일이 없습니다.
- 사용자는 장바구니의 정보를 알고 있을 필요가 없습니다.
- 따라서 해당 테이블의 관계를 단방향 one to one 관계로 풀어냈습니다.

### `market_user` : `wish_list`
- 위 `cart`와 동일한 내용입니다.

### `market_user` : `order`

- `user → order` **양방향 1:N**
- **양방향**
    - 주문정보에서 사용자 정보를 조회할 수 있어야하고,
    - 사용자가 어떤 주문을 했는지에 대한 정보도 알 수 있어야 합니다.
- **1:N**
    - 한명의 사용자는 여러건의 주문을 할 수 있습니다.

### `market_user` : `user_role`

- `user → user_role` 단방향 1:1
- 특정 사용자의 `role`이 무엇인지에 대한 정보만 알 수 있으면 됩니다.
- “하나의 role은 여러 사용자에 의해 사용된다” 라는 말은 맞지만,
- **`role → user` 로의 정보를 알 필요가 없기 때문에 1:N으로 풀어낼 필요가 없습니다.**
- 시스템(애플리케이션)에서 “판매자” 권한은 일반사용자의 권한을 포함합니다.
    - 즉 판매자는 일반 사용자의 모든 기능과 권한을 가지고있습니다.
- `user_role`을 컬럼으로 사용하지 않고 별도의 테이블을 생성한 이유는 스프링시큐리티 적용을 고려했기 때문입니다.

### `market_user` : `payment`

- `payment` 테이블의 `buyer_name` 컬럼과 `user` 테이블의 `username` 컬럼 간의 관계는 비식별관계 입니다.
- 테이블 간의 연결은 제공하지만, 이 관계로 개별 레코드를 고유하게 식별하는 데 사용되지 않기 때문입니다.
- `buyer_name`과 `username`이 서로 다른 엔터티의 속성이며, 이 두 속성 간의 관계는 주로 정보를 연결하거나 조회하는 데 사용될 수 있습니다.
- 즉, `payment` 테이블의 각 결제는 `user` 테이블의 특정 사용자에 대한 정보를 나타내는 것이 아니라, 해당 결제와 연결된 사용자의 이름을 보여주는 용도로 사용될 수 있습니다.

### `order` : `payment`

- 주문 고유 번호인 merchant_uid를 PK로 설정하고
- payment 테이블과 **양방향 1:1 관계를 맺었습니다.**