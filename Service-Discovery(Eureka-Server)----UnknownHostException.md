## 문제
1. Gateway와 Micro service가 다른 EC2(서버)에 있을 때, Micro Service가 컨테이너명으로 유레카 서버에 등록됨 
    - 로컬에서 테스트 시, 컨테이너명이나 랜덤 ID 값을 설정해도 서비스를 제대로 찾아감
2. API gateway나 openFeign이 유레카 서버를 통해 서비스에 접근 시, 등록된 인스턴스 정보가 컨테이너 ID로 접근하여 에러가 나며 접근 불가 상황

## 원인
- Eureka 설정 정보와 동작 방식에 대한 이해 부족
- Eureka 서버에서 서비스가 등록되고 서비스 경로를 알려줄 때, Eureka Server Web GUI에 보이는 instance-id로 접근하는 것이 아니라 인스턴스(서비스)의 hostname으로 접근

## 해결
1. application.yml: Eureka 클라이언트에서 `eureka.instance.hostname="정확한 주소"` 설정 필요 
2. docker 컨테이너 실행 명령이나 docker-compose 설정에서 환경 변수로 위 eureka 설정 추가(적용)
    - Micro Service의 주소가 변경될 수 있으므로 고정 값을 사용하는 1번보다는 2번으로 유연하게 대응할 수 있는 방법 추천
3. 개선사항으로 해당 설정 정보를 Config-server에서 관리하면 2번보다 유연하게 대처 가능

## 참고 
- https://github.com/spring-cloud/spring-cloud-netflix/issues/1249
- https://authentication.tistory.com/24
- https://brunch.co.kr/@springboot/451