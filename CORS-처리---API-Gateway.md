CORS(Cross-Origin Resource Sharing):
- 한 출처에서 실행 중인 웹 애플리케이션이 다른 출처의 선택한 자원에 접근할 수 있는 권한을 부여하도록 브라우저에 알려주는 체제
- 웹 애플리케이션은 리소스가 자신의 출처(도메인, 프로토콜, 포트)와 다를 때 교차 출처 HTTP 요청 제한
- 해결책: 올바른 CORS 헤더를 포함한 응답을 반환

## 문제:
- 클라이언트에서 외부 API 서버로 요청을 보내서 CORS 문제 발생
  - 모놀리틱 서버에서 CORS 처리 경험만 있고 MSA API Gateway 처음인 문제

### Micro service에서 CORS 에러 처리
- 기존 모놀리틱 서버에서 해결한 WebMvcConfigurer 사용
```java
@Configuration
//public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowCredentials(true)
                .allowedOrigins("http://ec2-3-142-173-27.us-east-2.compute.amazonaws.com:3000")
                .allowedMethods(
                        HttpMethod.GET,
                        HttpMethod.POST,
                        HttpMethod.PUT,
                        HttpMethod.OPTIONS,
                        HttpMethod.DELETE,
                );
    }
}
```
- CORS 에러를 해결할 수 있음
- 문제점: 
  - API Gateway가 더 앞 단에 있으므로 Micro Service에 접근 불가

## Gateway 설정을 통한 해결
- 가독성이 높고 수정 용이한 설정 정보로 해결 
- Gateway에서 WebMvcConfigurer로도 해결 가능
```yml
spring:
  application:
    name: gateway-service
  cloud:
    gateway:
     globalcors:
        add-to-simple-url-handler-mapping: true
        corsConfigurations:
          '[/**]':
            allowedOrigins:
              - "http://ec2-3-142-173-27.us-east-2.compute.amazonaws.com:3000"
            allowCredentials: true
            allowedHeaders:
              - x-requested-with
              - authorization
              - content-type
              - credential
              - X-AUTH-TOKEN
              - X-CSRF-TOKEN
            allowedMethods:
              - POST
              - GET
              - PUT
              - OPTIONS
              - DELETE

```

