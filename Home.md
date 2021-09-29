# 온라인 서점 구현 - `BE` 문제 해결 과정 및 문서화

## 이슈
- Spring Cloud를 이용하여 MSA 구조로 처음 구현을 해보며 기본적인 이슈를 마주침
- 이를 정리하며 어떤 부분이 부족하고 채워나가야할 지 알아보는 계기를 가지기 위해 작성
- 작성 규칙
    - 문제
    - 원인
    - 해결
    - 참고

- [CORS 처리 API Gateway](https://github.com/kimkc/tmax-msa-module-project/wiki/CORS-%EC%B2%98%EB%A6%AC---API-Gateway)
- [Gateway Header 이슈](https://github.com/kimkc/tmax-msa-module-project/wiki/Gateway-Header-%EC%9D%B4%EC%8A%88)
- [Micro Service 랜덤 포트(:0) Scale out 이슈](https://github.com/kimkc/tmax-msa-module-project/wiki/Micro-Service-%EB%9E%9C%EB%8D%A4-%ED%8F%AC%ED%8A%B8(:0)---Scale-out-%EC%9D%B4%EC%8A%88)
- [Service Discovery(Eureka Server) UnknownHostException](https://github.com/kimkc/tmax-msa-module-project/wiki/Service-Discovery(Eureka-Server)----UnknownHostException)

## Frontend 개발자를 위한 도커 컨테이너 실행 명령어
- 여러 서비스를 실행시켜야 하는 문제로 각 서비스를 docker hub에 배포하여 FE 개발자가 필요한 이미지를 받아 실행시킬 수 있는 환경 구성
- 추후, 각 서비스를 묶어서 docker-compose로 실행을 단순화 시킬 예정
- 자주 변경되지 않는 환경 변수는 따로 Config Server에서 관리 필요, 자주 변경되는 환경 변수만 docker, docker-compose의 환경 변수 설정하기
