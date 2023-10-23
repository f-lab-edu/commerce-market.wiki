
# 서론

해당 프로젝트에서는 `OAuth 2.0 Authorization Code Grant` 방식을 활용하여 로그인 기능을 구현했습니다. 이 문서에서는 다양한 로그인 방식 중 `OAuth`와 `Authorization Code Grant` 방식을 선택한 이유를 설명하고 로그인 기능을 시연할 것입니다.

# 로그인 방식 장단점 비교

**장점**

1. **보안강화**: 사용자 정보를 애플리케이션에 저장하지 않기 때문에 사용자 정보보호에 유리할 것이라고 판단했습니다.
2. **Single Sign-On**: 사용자가 다른 애플리케이션을 사용한다면 동일한 인증 정보를 다시 입력하지 않아도 되므로 사용자 경험을 향상시킬 수 있습니다.
3. **표준 프로토콜**: OAuth는 산업 표준 프로토콜로 여러 기업과 서비스에서 지원하고 있습니다. 결과적으로 개발자와 사용자 모두에게 신뢰성을 제공할 수 있을 것이라고 판단했습니다.

**단점**
1. 복잡성: OAuth 프로토콜을 이해하기 위한 학습곡선이 크다는 문제가 있었습니다. 실제로 Authorization Code Grant 방식을 이해하고 스프링 시큐리티를 통합하는데 많은 시간이 소모되었습니다.
2. 사용자 동의: OAuth를 통한 접근 권한 부여는 사용자의 명시적인 동의를 요구합니다. 만약 사용자의 동의가 이루어지지 않는다면 서비스 리소스를 제대로 활용할 수 없을 것입니다.

### JWT
**장점**
1. payload 정보: JWT에는 Claim에 필요한 데이터를 저장할 수 있습니다. 토큰을 디코딩하면 나오는 payload에 사용자 정보와 권한정보가 있기 때문에 데이터베이스 엑세스를 줄일 수 있습니다.
2. 분산환경에 적합: JWT는 http 헤더에 Claim 정보를 태워 전송하기 때문에 각 서비스나 시스템이 필요한 정보를 공유할 수 있습니다.

**단점**
1. 보안 취약성: JWT는 토큰에 사용자 정보를 담고 있기 때문에 보안 이슈가 발생할 가능성이 높습니다.
2. 크기 증가 문제: Claim에 포함된 정보가 커질수록 토큰의 크기가 증가하기 때문에 네트워크 부하가 커질 수 있습니다.
3. 재발행 어려움: JWT는 한 번 발급되면 유효 기간 동안 변경할 수 없습니다. 즉 토큰을 직접 제어할 수 없기 때문에 보안 이슈가 발생할 수 있습니다.

### OAuth를 선택한 이유
다른 로그인 방식에서 발생할 수 있는 보안 문제에 대한 이해도를 고려하여 OAuth를 선택하게 되었습니다.
특히, 사용자에게 제공되는 Single Sign-On 기능과 표준 프로토콜의 이용 가능성 또한 OAuth를 선택한 이유로 작용했습니다.

# OAuth - Grant Type 비교
처음 로그인 기능을 계획할 때 Password Grant 방식을 고려하였으나, 최종적으로 Authorization Code Grant 방식을 선택했습니다. 이유는 아래와 같습니다.

### Password Grant 방식을 고려한 이유
이 프로젝트에서 "인증/인가" 기능 구현의 중요도는 상대적으로 낮았습니다. 따라서 비교적 간단하게 구현할 수 있는 `Password Grant` 방식을 고려했습니다.
그러나 이 방식은 클라이언트 애플리케이션에 사용자의 정보를 저장해야 하기 때문에, OAuth로 얻을 수 있는 보안 관련 이점이 상쇄됩니다.
또한, "Naver", "Kakao"와 같이 다양한 서비스에서 자주 사용되는 프로바이더는 `Password Grant` 방식을 지원하지 않는 경우가 많아서, 확장성 문제도 고려하게 되었습니다.

### Authorization Code Grant 방식 선택 이유
Authorization Code Grant 방식을 도입하기 전, 다른 대안을 찾기 위해 노력하며 많은 고민을 했습니다. 
이유는 이 방식에 대한 지식이 전혀 없었기 때문이었습니다. 
중요도가 비교적 낮게 설정한 기능을 구현하는 과정에서, 새로운 개념을 학습하는 데 필요한 시간과 비용에 대한 우려가 있었습니다.

그럼에도 불구하고 `Authorization Code Grant` 방식을 도입한 이유는 해당 방식을 적용함으로써 얻게 되는 이점 때문이었습니다.
자세한 이유는 다음과 같습니다.
1. 더 나은 보안: `Authorization Code Grant` 방식은 사용자 정보를 클라이언트 측에 저장하지 않아도 되기 때문에 보안 측면에서 주는 이점이 크다고 판단했습니다. 사용자의 비밀번호를 클라이언트와 공유하지 않고, `Authorization Code`를 통해 Access Token을 얻기 때문에 보안성이 높아집니다.
2. 사용자 편의성: `Single Sign-On`을 통해 사용자의 비밀번호를 입력하지 않고도 로그인할 수 있어 사용자 경험을 향상 시킬수 있을 것이라고 판단했습니다.
3. 표준 프로토콜: `Authorization Code Grant` 방식은 표준 OAuth 2.0 프로토콜 중 하나로, 많은 서비스 및 개발자 커뮤니티에서 지원하고 있습니다. 이는 기존 및 미래의 확장성을 고려할 때 중요합니다.
4. 보안 업데이트 지원: OAuth 2.0는 계속해서 보안 업데이트를 받고 있습니다. 특히 `Authorization Code Grant` 방식은 OAuth에서 공식적으로 권장하는 방식이었습니다. 이로 인해 미래에 발생할 수 있는 보안 문제나 취약점에 효과적으로 대비할 수 있을것이라고 판단했습니다.

# 로그인 시퀀스 다이어그램
![인가_시퀀스다이어그램](https://github.com/f-lab-edu/commerce-market/assets/96982575/a7221a97-c615-4041-b62c-8ffaa0c010f4)

1. 사용자가 로그인페이지(”`/login`") 또는 권한이 필요한 리소스에 접근합니다.
2. 클라이언트 애플리케이션은 `Authorization Server`로 로그인을 요청합니다.
3. `Authorization Server`는 사용자에게 로그인 페이지를 제공합니다.
4. 사용자는 username, password를 입력한 뒤 `Authorization Server`로 요청을 보냅니다.
5. `Authorization Server`는 username, password를 검증합니다.
    - 유효하다면 `Client`로 `Authorization Code`를 제공합니다.
    - 유효하지 않다면 로그인페이지를 다시 제공합니다.

# 커스텀 필터 기능 소개
``` java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
            .csrf().disable()
            .oauth2Login()
            .userInfoEndpoint()
            .userService(customOAuth2UserService);
    return http.build();
}
```

`CustomOAuth2UserService` 클래스는 SpringSecurity에서 OAuth2 기반 사용자 인증 및 사용자 정보 관리를 커스터마이징 한 클래스입니다.

`CustomOAuth2UserService` 클래스는 Spring Security와 OAuth2를 통합하여 사용자 인증 및 사용자 정보 관리를 사용자 정의하는 역할을 합니다. 주요 역할은 다음과 같습니다.

#### loadUser()
``` java
@Override
public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
    OAuth2User oAuth2User = super.loadUser(userRequest);
    String userNameAttributeName = userRequest
            .getClientRegistration()
            .getProviderDetails()
            .getUserInfoEndpoint()
            .getUserNameAttributeName();

    User user = handleUserAuthentication(oAuth2User);

    return new DefaultOAuth2User(
            Collections.singleton(new SimpleGrantedAuthority(user.getRoleKey())),
            oAuth2User.getAttributes(),
            userNameAttributeName);
}
```

- `DefaultOAuth2UserService` 클래스를 확장하여 loadUser() 메서드를 재정의 했습니다.
- `super.loadUser(userRequest)`를 호출하여 OAuth2 사용자 정보를 로드합니다. 해당 정보는 OAuth2 프로바이더(Google)에서 제공되는 사용자 정보를 포함합니다.
- `handleUserAuthentication(oAuth2User)`를 호출합니다.
- `DefaultOAuth2User`를 생성하여 OAuth2 사용자 정보를 래핑하고 사용자의 권한 정보를 포함한 객체를 반환합니다.


#### handleUserAuthentication()

``` java
private User handleUserAuthentication(OAuth2User oAuth2User) {
    Optional<User> optionalUser = userRepository.findByEmail(oAuth2User.getAttribute("email"));

    User newUser = optionalUser.orElseGet(() -> {
        User user = toUser(oAuth2User);
        return userRepository.save(user);
    });

    httpSession.setAttribute(newUser.getName(), new SessionUser(newUser));
    return newUser;
}
```
- `handleUserAuthentication` 메서드는 OAuth2 사용자 정보를 기반으로 사용자를 인증하고 관리하는 메서드입니다.
- 먼저 `userRepository.findByEmail(oAuth2User.getAttribute("email"))`를 사용하여 이메일 주소를 기반으로 사용자를 검색합니다. 검색된 사용자가 없으면 새 사용자를 생성하고 데이터베이스에 저장합니다.
    - 해당 코드를 작성하면서 Optional 안티패턴을 작성하지 않기 위해 노력했습니다.
    - 자세한 내용은 [링크](https://velog.io/@taebong98/Optional-%EC%95%88%ED%8B%B0%ED%8C%A8%ED%84%B4)를 확인해 주시면 감사하겠습니다.
- 사용자가 인증되면, 해당 사용자의 정보를 세션에 저장합니다.
    - 여기서 분산환경에서 발생할 수 있는 세션 불일치 문제를 해결하기 위해 외부 저장소(`redis`)를 활용했습니다.
    - 자세한 내용은 [링크](https://velog.io/@taebong98/%EB%8B%A4%EC%A4%91-%EC%84%9C%EB%B2%84-%ED%99%98%EA%B2%BD%EC%9D%98-%EC%84%B8%EC%85%98-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EA%B3%A0%EB%A0%A4%EC%82%AC%ED%95%AD)를 확인해주시면 감사하겠습니다.

# 로그인 동작 과정 시연

아래와 같이 세 가지 엔드포인트가 있습니다.

### "`/products`" - permitAll (상품 목록 조회)

``` java
@GetMapping("/products")
public PageResponseDto<ProductResponseDto> getProducts(@RequestParam int page, @RequestParam int size) {
    // 내용 생략
}
```
<img width="777" alt="permitAll" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/ad2cbeda-c5b7-4547-863c-f3bd1d12e347">

- 상품(`product`)목록을 조회하는 메서드는 로그인 및 권한이 필요하지 않습니다.

### "`/carts`" - ROLE_USER (장바구니 목록 조회)
``` java
@GetMapping("/carts)
@PreAuthorize("isAuthenticated() and hasRole('ROLE_USER')")
public PageResponseDto<CartResponseDto> getCarts(@RequestParam long userId, @RequestParam int page, @RequestParam int size) {
    // 내용 생략
}
```
- 장바구니(`cart`) 목록을 조회하려면 USER 권한이 필요합니다. 따라서 "`/carts`" 엔드포인트로 접근하면 로그인 페이지로 리다이렉트 됩니다.

<img width="321" alt="스크린샷 2023-10-23 오후 3 17 14" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/9f86db04-ec86-486f-9f55-2665d11799a1">

> 데이터베이스에 사용자 정보가 없으므로 OAuth2 사용자 정보를 insert

<br>

<img width="842" alt="스크린샷 2023-10-23 오후 3 01 13" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/2e9d63d2-5895-43e7-b0fe-3004bc7597e2">

> 세션이 정상적으로 발급됨.

- USER 권한이 필요한 리소스에 접근하게 되면 사용자를 데이터베이스에서 조회하고 세션을 생성합니다.
- 만약 사용자가 존재하지 않는다면 insert 한 뒤 세션을 생성합니다.
- 결과적으로 권한이 필요한 리소스에 정상적으로 접근이 가능합니다.

### "`/users`" ROLE_ADMIN (사용자 목록 조회)

``` java
@GetMapping("/users)
@PreAuthorize("isAuthenticated() and hasRole('ROLE_ADMIN')")
public PageResponseDto<UserResponseDto> getAll(@RequestParam int page, @RequestParam int size) {
    // 내용 생략
}
```
- 사용자(`user`) 목록을 조회하는 메서드는 ADMIN 권한이 필요합니다.

<img width="421" alt="스크린샷 2023-10-23 오후 3 03 03" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/28a27fb1-5357-43f5-8bcf-59271c6be35f">

- 현재 로그인 된 사용자의 ROLE은 일반 사용자 권한입니다.(`ROLE_USER`)
- 따라서 아래와 같이 ADMIN 권한이 필요한 엔드포인트로 접근이 제한됩니다.

<br>

<img width="1211" alt="스크린샷 2023-10-23 오후 3 11 54" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/2191a9fc-8283-448b-863a-476409a303f8">

- 세션정보를 가지고 있지만 Status Code 403이 반환됩니다.

<br>

**ROLE을 ADMIN으로 변경**
``` sql
    update
        market_user 
    set
        role=ADMIN 
    where
        id=1
```

<br>

<img width="1211" alt="스크린샷 2023-10-23 오후 3 10 03" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/174c4844-ff53-48b4-8304-79f2fbcba891">


