
![ERD](https://github.com/f-lab-edu/commerce-market/assets/96982575/86933de7-6507-41cd-999b-0b84e70ed5ef)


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


# 데이터베이스 스키마
데이터베이스 스키마 설계는 데이터의 무결성을 보장하는 핵심 부분입니다. 데이터 무결성을 지켜졌다는 의미는 데이터베이스 내의 정보가 정확하고 일관되며 신뢰할 수 있다는 것입니다. 이는 잘못된 데이터로 인한 오류와 문제를 방지할 수 있습니다. 

### 1. market_user(사용자)
``` sql
CREATE TABLE market_user (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    address VARCHAR(255),
    phoneNumber VARCHAR(20),
    email VARCHAR(255)
);
```

### 2. seller(판매자)
- seller가 존재하려면 market_user가 존재해야한다.
- market_user 데이터가 지워지면 seller 데이터도 같이 지워져야한다.
``` sql
CREATE TABLE seller (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    business_number VARCHAR(255) UNIQUE,
    business_name VARCHAR(255),
    business_address VARCHAR(255),
    account VARCHAR(255) UNIQUE,
    user_id BIGINT UNIQUE,
    CONSTRAINT fk_user_seller FOREIGN KEY (user_id) REFERENCES market_user(id)
);
```

### 3. product(상품)
- product가 존재하려면 seller가 존재해야한다.
- seller 데이터가 지워지면 product 데이터도 같이 지워져야한다.
``` sql
CREATE TABLE product (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    price DECIMAL(10, 2),
    image_url VARCHAR(255),
    description TEXT,
    stock_amount INT,
    sales_amount INT,
    like_count INT,
    seller_id BIGINT,
    CONSTRAINT fk_seller_product FOREIGN KEY (seller_id) REFERENCES seller(id) ON DELETE CASCADE
);
```

### 4. cart(장바구니)
- cart가 존재하려면 market_user와 product가 존재해야 한다.
- market_user 또는 product 데이터가 삭제되면 cart 데이터도 함께 삭제되어야 한다.
``` sql
CREATE TABLE cart (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES market_user(id),
    FOREIGN KEY (product_id) REFERENCES product(id),
    CONSTRAINT fk_product FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE,
    CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES market_user(id) ON DELETE CASCADE
);
```

### 5. wish_list(찜목록)
- wish_list가 존재하려면 market_user와 product가 존재해야 한다.
- market_user 또는 product 데이터가 삭제되면 wish_list 데이터도 함께 삭제되어야 한다.
``` sql
CREATE TABLE wish_list (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT,
    product_id BIGINT,
    CONSTRAINT fk_user_cart FOREIGN KEY (user_id) REFERENCES market_user(id) ON DELETE CASCADE,
    CONSTRAINT fk_product_cart FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE
);
```

### 6. market_order(주문)

- order가 존재하려면 market_user와 product 데이터가 항상 존재해야한다.
- market_user 또는 product 데이터가 삭제되면 order도 함께 삭제되어야 한다


``` sql
CREATE TABLE market_order (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    buyer_id BIGINT NOT NULL,
    request_message VARCHAR(255),
    ordered_at DATETIME,
    order_price DECIMAL(10, 2),
    CONSTRAINT fk_buyer FOREIGN KEY (buyer_id) REFERENCES market_user(id) ON DELETE CASCADE
);

CREATE TABLE order_product (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT,
    product_id BIGINT,
    quantity INT,
    total_price DECIMAL(10, 2),
    CONSTRAINT fk_order_product FOREIGN KEY (order_id) REFERENCES market_order(id) ON DELETE CASCADE,
    CONSTRAINT fk_product_order FOREIGN KEY (product_id) REFERENCES product(id) ON DELETE CASCADE
);
```
> market_user나 product 데이터가 삭제되면 연결된 market_order 와 order_product 데이터도 함께 삭제된다.

### 7. payment
- payment 데이터가 존재하려면 order 데이터가 항상 존재해야 한다.
- order 데이터가 삭제되어도 payment 데이터는 삭제되면 안된다.

``` sql
CREATE TABLE payment (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    merchant_uid VARCHAR(255),
    pay_method VARCHAR(255),
    amount DECIMAL(10, 2),
    status VARCHAR(255),
    paid_at DATETIME,
    failed_at DATETIME,
    cancelled_at DATETIME,
    receipt_url VARCHAR(255),
    pg_provider VARCHAR(255),
    buyer_name VARCHAR(255),
    success BOOLEAN,
    CONSTRAINT fk_order_payment FOREIGN KEY (order_id) REFERENCES market_order(id)
);
```

