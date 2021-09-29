## 문제
1. Gateway와 Micro service가 다른 EC2(서버)에 있을 때, Micro Service가 컨테이너명으로 유레카 서버에 등록됨 
  - 로컬에서 테스트 시, 컨테이너명이나 랜덤 ID 값을 설정해도 서비스를 제대로 찾아감
2. API gateway나 openFeign이 유레카 서버를 통해 서비스에 접근 시, 등록된 인스턴스 정보가 컨테이너 ID로 접근하여 에러가 나며 접근 불가 상황

## 원인
- Eureka 설정 정보와 동작 방식에 대한 이해 부족

- application.yml, docker 실행 명령어, docker-compose의 환경변수에 “eureka.instance.hostname=3.131.190.51” 이와 같은 설정이 필요하다. 해당 설정이 인스턴스 정보로 uri 설정됨. 유레카 서버 WEB GUI에 보이는 것은 instance id, href 값은 hostname
