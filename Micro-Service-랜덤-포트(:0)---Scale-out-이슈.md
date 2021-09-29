## 문제
- Micro Service(user, catalog, cart, order): 랜덤 포트 지정(0)하면 도커 컨테이너가 실행되어야 포트가 정해짐
- 포트포워딩(–p 옵션에 설정)은 도커 컨테이너 실행 명령에서 미리 설정해야하므로 포트포워딩 불가
- jar 실행 후 지정된 포트를 확인하여 aws ec2 인바운드 규칙에 설정하면 되지만 scale out 불가능

## 해결
 1. Micro service의 랜덤 포트 범위 지정을 하고, docker 컨테이너와 AWS EC2 Inbound 규칙에 랜덤 포트의 범위를 지정하여 해당 범위까지의 요청을 받을 수 있게 설정. 
 2. 모든 요청이 API gateway를 통해서 전달되므로 Micro Service의 EC2 Inbound 규칙에 API gateway 주소를 열어놓아 모든 요청을 허용
