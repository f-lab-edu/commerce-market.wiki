# JMH 성능테스트의 필요성

### 비즈니스 요구사항
장바구니 요구사항 중에서 특정 사용자의 장바구니 목록의 총 금액을 계산해야 하는 부분이 있었습니다. 아래는 "cart" 테이블에 대한 예시 데이터입니다.

### cart 테이블

id | quantity | product_id | user_id
-- | -- | -- | --
1 | 3 | 101 | 1
2 | 2 | 102 | 1
3 | 1 | 103 | 1
4 | 4 | 104 | 1
5 | 5 | 105 | 1


이 테이블에서 "user_id"가 1인 특정 사용자의 장바구니 목록을 기반으로 총 금액을 계산하려면 SQL 쿼리를 사용할 수 있습니다. SQL 쿼리를 실행하면 특정 사용자의 장바구니에 있는 모든 항목의 수량을 합산하여 총 금액을 얻을 수 있습니다.
저는 스트림의 내부 반복 및 다른 여러 이점을 고려하여, for 루프 대신 스트림을 사용하는 것을 선호합니다. 뿐만 아니라 데이터 크기, 자료구조, 형변환 등으로 인한 오버헤드를 고려하여 병렬 스트림을 무분별하게 사용하지 않기 위해 노력합니다.
병렬 스트림의 성능이 항상 뛰어나지는 않으며, 특정 작업에는 스트림이 유용하고 다른 작업에는 for 루프가 더 적합할 수 있습니다.

### JIT 컴파일러를 고려하여 성능 측정
간단하게 성능을 비교하려면 메서드의 시작 부분과 종료 부분에 시간을 기록하고 이를 사용하여 실행 시간을 계산하는 방식을 사용할 수 있습니다. 하지만 이러한 방식은 정확성과 상세한 성능 분석에 한계가 있습니다.
자바의 JIT 컴파일러의 코드 캐싱으로 인해 애플리케이션이 “웜업”되므로 API를 호출하여 성능을 측적하는 것은 정확하지 않을 수 있습니다. JIT 컴파일러는 애플리케이션이 시작될 때 코드를 반복적으로 해석하고 실행하기 때문에 초기 실행에서는 코드가 최적화되지 않은 상태인 “콜드 스타트” 상태입니다. 이 시점에서 측정된 성능 지표는 실제 최적화 된 상태가 아니며, 애플리케이션이 코드를 “웜업”하는 동안 성능이 개선됩니다.
따라서 실제 성능을 수행하려면 웜업 프로엠워크나 도구를 사용하여 초기 실행에 의한 영향을 최소화하고 최종적으로 최적화 된 코드에 성능을 측정해야합니다.

# 비즈니스 로직
성능을 측정하고자 하는 비즈니스 로직은 다음과 같습니다.

``` java
@Transactional(readOnly = true)
public int calculateTotalPrice(long userId) {
    log.info("Start calculateTotalPrice. userId: {}", userId);

    List<Cart> carts = cartRepository.findAllByUserId(userId);

    int totalPrice = 0;

    for (Cart cart : carts) {
        int quantity = cart.getQuantity();
        long productId = cart.getProductId();
        int price = productService.getProduct(productId).getPrice();
        sum += quantity * price;
    }

    log.info("Calculate cart's total price");
    return totalPrice;
}
```

해당 메서드는 사용자의 장바구니(cart) 목록을 조회하고, 각 장바구니 항목의 가격을 계산하여 해당 사용자의 장바구니 총 가격을 계산하는 메서드입니다. 해당 메서드를 자세하게 설명하면 다음과 같습니다.

- `List<Cart> carts = cartRepository.findAllByUserId(userId);` 데이터베이스에서 주어진 userId에 해당하는 사요아의 장바구니 항목을 조회합니다.
- for 루프: 장바구니 목록에서 상품의 가격과 장바구니에 담은 상품 수량을 계산하여 totalPrice 객체에 저장합니다.
이후 totalPrice 를 반환합니다.
저는 해당 로직을 for루프, 순차스트림, 병렬 스트림 중 어떤 방법으로 처리해야 최적화 할 수 있을지 궁금했습니다. 이에 대해 jmh를 사용하여 밴치마킹 했습니다.

# 벤치마킹
벤치마킹시 데이터베이스와 연동하지 않고 임의의 객체를 생성하여 사용했습니다.  코드는 다음과 같습니다.
``` java
@State(Scope.Benchmark)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Fork(value = 1, warmups = 2)
public class CartJmh {
    List<Cart> cartList = new ArrayList<>();

    @Benchmark
    public void forLoopBenchmark(Blackhole blackhole) {
        blackhole.consume(forLoop(1));
    }

    @Benchmark
    public void streamBenchmark(Blackhole blackhole) {
        blackhole.consume(stream(1));
    }

    @Benchmark
    public void parallelStreamBenchmark(Blackhole blackhole) {
        blackhole.consume(parallelStream(1));
    }

    public int forLoop(long userId) {
        List<Cart> carts = findAllByUserId(userId);

        int sum = 0;

        for (Cart cart : carts) {
            int quantity = cart.getQuantity();
            long productId = cart.getProductId();
            int price = getProduct(productId).getPrice();
            sum += quantity * price;
        }
        return sum;
    }

    public int stream(long userId) {
        List<Cart> carts = findAllByUserId(userId);

        return carts.stream()
                .mapToInt(cart -> {
                    int quantity = cart.getQuantity();
                    long productId = cart.getProductId();
                    int price = getProduct(productId).getPrice();
                    return quantity * price;
                }).sum();
    }

    public int parallelStream(long userId) {
        List<Cart> carts = findAllByUserId(userId);

        return carts.parallelStream()
                .mapToInt(cart -> {
                    int quantity = cart.getQuantity();
                    long productId = cart.getProductId();
                    int price = getProduct(productId).getPrice();
                    return quantity * price;
                }).sum();
    }

    public List<Cart> findAllByUserId(long userId) {
        User user = User.builder().id(userId).build();
        for (int i = 1; i <= 100; i++) {
            Product product = Product.builder().id((long) i).price(i * 10000).build();
            cartList.add(Cart.builder().user(user).product(product).quantity(i).build());
        }
        return cartList;
    }

    public Product getProduct(long productId) {
        return cartList.get((int) (productId - 1)).getProduct();
    }
}
```

### @Benchmark

`@Benchmark` 어노테이션은 JMH 라이브러리에서 벤치마크 테스트 메서드를 정의할 때 사용됩니다.
해당 어노테이션을 사용하면 JMH가 벤치마크 테스트 대상으로 인식합니다. 
즉 성능 측정의 대상이 되며 실행 시간이나 다른 성능 지표를 측정하기 위해 호출됩니다. 
결과적으로 @Benchmark 어노테이션은 JMH를 사용하여 성능 측정을 수행하는 데 필요한 메서드를 정의하고 설정하는 역할을 합니다.

### Blackhole

JMH를 통해 성능 측정을 정확하게 수행하고 결과 값을 신뢰할 수 있게 만들기 위해 Blackhole 객체를 사용했습니다. 
벤치마크 테스트를 실행하면 코드의 실행 시간을 측정하고 그 결과 값을 분석합니다. 
하지만 이 과정에서 결과 값을 최적화 없이 소비하는 것이 중요하다고 판단했습니다. 
Blackhole 객체를 통해 벤치마크 코드의 최적화 없이 소비함으로써 컴파일러나 JVM이 결과값을 최적화 하지 않도록 보장했습니다.

### findAllByUserId()
데이터베이스와 연동하지 않고 임의의 CartList를 생성합니다. 파라미터로 받은 userId에 해당하는 User객체를 생성하고 1부터 100까지의 Product 객체와 Cart 객체를 생성하여 Cartlist목록에 추가합니다.

### getPorduct()
데이터베이스와 연동하지 않고 productId에 해당하는 Cart객체를 찾은 다음 Cart객체에 연결된 Product를 반환합니다.

### forLoop(), stream(), parallelStream()

각각 for루프, 스트림, 병렬스트림으로 장바구니 총 금액을 계산하는 연산을 수행합니다.

# 벤치마킹 결과
<img width="577" alt="벤치마크 수행 결과" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/45904292-05c9-48f1-a856-8ebdf83b6045">

[results.txt](https://github.com/f-lab-edu/commerce-market/files/13212480/results.txt)

벤치마크 수형 결과를 분석해보겠습니다. 위 벤치마크 결과는 세 가지 방식으로 연산을 수행하는 성능 측정 결과입니다.

**forLoopBenchmark:**

- 평균 실행 시간 (AverageTime)은 약 4,307,547.353 나노초 (ns/op) 입니다.
- 이 방식은 일반 for 루프를 사용하여 연산을 수행하며 가장 느린 성능을 나타냅니다.

**streamBenchmark:**
- 평균 실행 시간은 약 3,447,872.802 나노초 입니다.
- 이 방식은 스트림을 사용하여 연산을 수행하며, 일반 for 루프에 비해 약간 빠른 성능을 보입니다.

**parallelStreamBenchmark:**

- 병렬 스트림을 사용한 방식의 성능 측정 결과입니다.
- 평균 실행 시간은 약 2,784,700.007 나노초 입니다.
- 이 방식은 병렬 스트림을 사용하여 연산을 수행하며, 가장 빠른 성능을 나타냅니다.

일반 for 루프보다 스트림을 사용하는 것이 더 빠르며, 병렬 스트림은 더 빠른 성능을 보입니다. 이 결과는 데이터 처리에 대한 다양한 방식 중 어떤 방식을 선택하는 것이 성능에 어떠한 영향을 미칠 수 있는지 보여주고, 스트림 및 병렬 스트림을 사용하는 것이 일반 for 루프보다 성능 향상을 가져올 수 있음을 나타냅니다.

### Reference
https://github.com/melix/jmh-gradle-plugin
https://yangbongsoo.gitbook.io/study/undefined/container