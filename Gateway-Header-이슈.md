## 문제
1. 백오피스를 위한 관리자와 유저의 권한을 JWT 파싱한 Claims의 id와 email 값으로 관리자 권한 확인
2.  파싱한 id와 email을 request header에 담아 Micro service 전달 필요
    - 관리자 및 사용자 재검증 필요
    - query 마다 해당 사용자 id 필요 = URL에 사용자 id를 전달하지 않기 위함
3. 2번 header 추가 과정에서 문제 발생
- `exchange.getRequest().getHeaders().setHeader("userId", claims.get("userId").toString());`
```java
java.lang.UnsupportedOperationException
    at org.springframework.http.ReadOnlyHttpHeaders.set(ReadOnlyHttpHeaders.java:99)
    at org.springframework.http.HttpHeaders.setBearerAuth(HttpHeaders.java:774)
```


- [참고 - 전체 코드](https://github.com/kimkc/tmax-msa-module-project/blob/main/Backend/apigatewayService/apigateway-service/src/main/java/com/example/apigatewayservice/filter/AuthorizationHeaderFilter.java)


```java
@Component
@Slf4j
public class AuthorizationHeaderFilter extends AbstractGatewayFilterFactory<AuthorizationHeaderFilter.Config> {
    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();

            if(!request.getHeaders().containsKey(HttpHeaders.AUTHORIZATION)){
                return onError(exchange, "No authorization header", HttpStatus.UNAUTHORIZED); // 401
            }

            // 문제 발생
            exchange.getRequest().getHeaders().setHeader("userId", claims.get("userId").toString());
           .
           .
           .
           .
```

## 발생 원인
- ServerWebExchange는 불변이다.
- ServerHttpRequest mutate()와 함께 각각에 대해 빌더를 반환하는 메소드를 사용해야함
- 아래와 같은 과정이 필요
```java
@Component
@Slf4j
public class AuthorizationHeaderFilter extends AbstractGatewayFilterFactory<AuthorizationHeaderFilter.Config> {
    @Override
    public GatewayFilter apply(Config config) {
        return (exchange, chain) -> {
            ServerHttpRequest request = exchange.getRequest();

        
            // exchange.getRequest().getHeaders() = readableHttpOnly이므로 헤더 추가나 수정 불가능
            // 해결 코드
            ServerHttpRequest mutateRequest = exchange.getRequest().mutate()
                                                .header("userId", claims.get("userId").toString())
                                                .header("email", claims.get("email").toString())
                                                .build();
            ServerWebExchange mutateExchange = exchange.mutate().request(mutateRequest).build();

            return chain.filter(mutateExchange);

        };
    }
```
https://github.com/kimkc/tmax-msa-module-project/wiki/_new
## 개선 사항
- 구체적인 원인 파악 필요: serverWebExchange 불변 이유와 이와 관련된 WebFlux에 대한 추가 공부 필요
 

## 참고
- https://parkcheolu.tistory.com/134