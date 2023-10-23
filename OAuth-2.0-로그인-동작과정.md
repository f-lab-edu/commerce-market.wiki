
# 고려사항

해당 프로젝트에서 로그인 방식은 OAuth 2.0 Authorization Code Grant 방식을 사용했습니다. 해당 WIKI에서는 로그인 구현 과정에서 고려했던 내용과 로그인 기능 동작을 시연하겠습니다.

## 1. 로그인 방식

OAuth 2.0

- OAuth를 사용하면 사용자 이름과 비밀번호를 제3자와 공유하지 않아도 되므로 보안 측면에서 이점을 얻을 수 있습니다.
- 또한 OAuth는 표준 프로토콜로써 많은 기업에서 지원하고 있습니다. 이로인해 개발자와 사용자 모두에게 높은 신뢰성을 제공할 수 있다고 생각했습니다.

JWT

- `Payload`에 `Claim` 정보가 포함되기 때문에 별도의 `Database Access` 과정이 생략될 수 있습니다.
- 하지만 토큰 발급, 변조방지 등 보안상 이슈를 고려했습니다.
- 토큰 발급 과정, 사용자 정보 변경 과정 등 발생하는 추가비용을 고려했습니다.
- 보안적인 부분에 대한 지식과 학습이 부족하다고 판단하여 OAuth 2.0 방식을 채택하게 되었습니다.

## 2. Grant Type

#### Authorization Code Grant 방식

- OAuth 프로바이더로 부터 제공받은 Authorization Code를 통해 Access Token을 얻는 방식

#### Password Grant 방식

- 클라이언트 애플리케이션이 사용자의 사용자 이름과 비밀번호를 직접 제공하여 액세스 토큰을 얻는 방식

#### Authorization Code Grant 방식 선택 이유

해당 프로젝트에서 로그인과 관련된 기능은 중요도가 낮아, 구현 초기에는 비교적 간단하게 구현 가능한 `Password Grant` 방식을 고려했습니다. 그러나 이 방식은 클라이언트 애플리케이션에서 사용자 정보를 노출시키는 문제가 있었습니다. 무엇보다 국내 서비스에서 자주 사용 되는 카카오, 네이버 등의 프로바이더에서 `Password Grant` 방식을 지원하지 않기 때문에 확장성 문제가 발생할 수 있다고 판단했습니다.

`Authorization Code Grant` 방식은 다른 OAuth 2.0 인증방식에 비해 구현이 복잡하지만 보안측면에서 얻을 수 있는 이점이 있었습니다. 해당 방식을 사용함으로써 얻은 이점은 다음과 같습니다. 

- 사용자 정보를 애플리케이션에 저장하지 않고, `Authorization code`를 통해 액세스 토큰을 얻기 때문에 사용자 정보 노출과 관련된 문제를 최소화할 수 있습니다.
- 클라이언트에서 액세스 토큰을 저장할 필요가 없기 때문에 토큰 탈취 문제 또한 최소화할 수 있었습니다.

# 로그인 시퀀스 다이어그램
![인가_시퀀스다이어그램](https://github.com/f-lab-edu/commerce-market/assets/96982575/a7221a97-c615-4041-b62c-8ffaa0c010f4)

1. 사용자가 로그인페이지(”`/login`") 또는 권한이 필요한 리소스에 접근합니다.
2. 클라이언트 애플리케이션은 `Authorization Server`로 로그인을 요청합니다.
3. `Authorization Server`는 사용자에게 로그인 페이지를 제공합니다.
4. 사용자는 username, password를 입력한 뒤 `Authorization Server`로 요청을 보냅니다.
5. `Authorization Server`는 username, password를 검증합니다.
    - 유효하다면 `Client`로 `Authorization Code`를 제공합니다.
    - 유효하지 않다면 로그인페이지를 다시 제공합니다.

# 로그인 동작 시연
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

### permitAll
```java
@GetMapping
public PageResponseDto<ProductResponseDto> getProducts(@RequestParam int page, @RequestParam int size) {
    // 내용 생략
}
```
<img width="777" alt="permitAll" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/ad2cbeda-c5b7-4547-863c-f3bd1d12e347">

- 상품(`product`)목록을 조회하는 메서드는 로그인 및 권한이 필요하지 않습니다.

### ROLE_USER
```java
@GetMapping
@PreAuthorize("isAuthenticated() and hasRole('ROLE_USER')")
public PageResponseDto<CartResponseDto> getCarts(@RequestParam long userId, @RequestParam int page, @RequestParam int size) {
    // 내용 생략
}
```
- 장바구니(`cart`) 목록을 조회하려면 USER 권한이 필요합니다. 따라서 "`/carts`" 엔드포인트로 접근하면 로그인 페이지로 리다이렉트 됩니다.

<img width="321" alt="스크린샷 2023-10-23 오후 3 17 14" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/9f86db04-ec86-486f-9f55-2665d11799a1">

> 데이터베이스에 사용자 정보가 없으므로 OAuth2 사용자 정보를 insert

<img width="842" alt="스크린샷 2023-10-23 오후 3 01 13" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/2e9d63d2-5895-43e7-b0fe-3004bc7597e2">

> 세션이 정상적으로 발급됨.

- USER 권한이 필요한 리소스에 접근하게 되면 사용자를 데이터베이스에서 조회하고 세션을 생성합니다. 
- 만약 사용자가 존재하지 않는다면 insert 한 뒤 세션을 생성합니다.
- 결과적으로 권한이 필요한 리소스에 정상적으로 접근이 가능합니다.

### ROLE_ADMIN

```java
@GetMapping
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

**ROLE을 ADMIN으로 변경**
``` sql
    update
        market_user 
    set
        role=ADMIN 
    where
        id=1
```

<img width="1211" alt="스크린샷 2023-10-23 오후 3 10 03" src="https://github.com/f-lab-edu/commerce-market/assets/96982575/174c4844-ff53-48b4-8304-79f2fbcba891">


