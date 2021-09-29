## 로컬 환경
0. docker network create --gateway 172.18.0.1 --subnet 172.18.0.0/16 ecommerce-network
1. docker run -d -it --name rabbitmq --network ecommerce-network  -p 5672:5672 -p 15672:15672 rabbitmq:3.9-management
2. docker-compose -f docker-compose-single-broker.yml up -d 
3. docker run -d --network ecommerce-network  -p 3306:3306 -e MARIADB_ROOT_PASSWORD=1234 --name module-mydb kimkc1129/module-mydb:1.0
4. docker run -d --name config-service --network ecommerce-network  -p 9999:9999 -e "spring.rabbitmq.host=rabbitmq" -e "spring.profiles.active=git" kimkc1129/module-config-service:1.0 
5. docker run -d --name service-discovery --network ecommerce-network -p 8761:8761 -e "spring.cloud.config.uri=http://config-service:9999/" kimkc1129/module-service-discovery:1.0
6. docker run -d --name apigateway-service --network ecommerce-network -p 8000:8000 -e "spring.cloud.config.uri=http://config-service:9999/" -e "spring.rabbitmq.host=rabbitmq" -e "eureka.client.serviceUrl.defaultZone=http://service-discovery:8761/eureka/" kimkc1129/module-apigateway:1.0 
7. docker run -d -p 9411:9411 --name zipkin --network ecommerce-network openzipkin/zipkin
8. docker run -d --name user-service --network ecommerce-network -e "spring.cloud.config.uri=http://config-service:9999/" -e "eureka.client.serviceUrl.defaultZone=http://service-discovery:8761/eureka" -e "spring.rabbitmq.host=rabbitmq" -e "spring.zipkin.base-url=http://zipkin:9411/" -e "spring.datasource.url=jdbc:mariadb://module-mydb:3306/mydb" -e "logging.file=/api-logs/user-ms.log" kimkc1129/module-user-service:1.0
9. docker run -d --name catalog-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://service-discovery:8761/eureka" -e "spring.datasource.url=jdbc:mariadb://module-mydb:3306/mydb" -e "logging.file=/api-logs/catalog-ms.log" kimkc1129/module-catalog-service:1.0
10. docker run -d --name cart-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://service-discovery:8761/eureka" -e "spring.zipkin.base-url=http://zipkin:9411/" -e "spring.datasource.url=jdbc:mariadb://module-mydb:3306/mydb" -e "logging.file=/api-logs/order-ms.log" kimkc1129/module-cart-service:1.0
11. docker run -d --name order-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://service-discovery:8761/eureka" -e "spring.zipkin.base-url=http://zipkin:9411/" -e "spring.datasource.url=jdbc:mariadb://module-mydb:3306/mydb" -e "logging.file=/api-logs/order-ms.log" kimkc1129/module-order-service:1.0 


## EC2
### 도커 실행 linux 명령어
```
sudo yum update -y
sudo yum install docker
sudo service docker start
sudo usermod -a -G docker ec2-user : 도커 명령어 sudo를 생략 설정
```
### DB
- 로컬에서는 VOLUME MOUNT를 이용하여 MARIA DB에 DDL 초기화 후, 이미지를 생성하여 허브에 배포
- RDS 사용
### 주의사항
- 연동이 필요한 부분은 전부 도커 포트포워딩과 인바운드 규칙에 추가 필요
- 만약 한 ec2안에서 여러 도커 컨테이너를 돌릴 시 네트워크를 만들어 묶어야지 여러 도커끼리 통신 가능

### 실행 명령어
0. docker network create --gateway 172.18.0.1 --subnet 172.18.0.0/16 ecommerce-network
1. docker run -d -it --name rabbitmq --network ecommerce-network  -p 5672:5672 -p 15672:15672 rabbitmq:3.9-management
2. docker-compose -f docker-compose-single-broker.yml up -d 
==> https://velog.io/@jwpark06/AWS-EC2%EC%97%90-Kafka-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0 참고하여 실행 성공
3. docker run -d -p 9411:9411 --name zipkin --network ecommerce-network openzipkin/zipkin 

#### EC2 MESH AND GATEWAY
4. docker run -d --name config-service --network ecommerce-network  -p 9999:9999 -e "spring.rabbitmq.host=3.17.202.0" -e "spring.profiles.active=git" kimkc1129/module-config-service:1.0 
5. docker run -d --name service-discovery --network ecommerce-network -p 8761:8761 -e "spring.cloud.config.uri=http://3.141.221.223:9999/" kimkc1129/module-service-discovery:1.0
6. docker run -d --name apigateway-service --network ecommerce-network -p 8000:8000 -e "spring.cloud.config.uri=http://3.141.221.223:9999/" -e "spring.rabbitmq.host=3.17.202.0" -e "eureka.client.serviceUrl.defaultZone=http://3.141.221.223:8761/eureka/" kimkc1129/aws-apigateway:1.4 

#### EC2 MICRO SERVICE
8. docker run -d --name catalog-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://3.141.221.223:8761/eureka" -e "eureka.instace.prefer-ip-address=true" -e "eureka.instance.hostname=3.22.159.86" -e "spring.datasource.url=jdbc:mariadb://skuser20-module-3-mariadb.ckei73ux6bwm.ap-northeast-1.rds.amazonaws.com:3306/mydb" -e "spring.datasource.password=test1234" -e "eureka.instance.ip-address=3.22.159.86" -e "eureka.instance.instance-id=3.22.159.86:50002" -p 50002:50002 -e "logging.file=/api-logs/catalog-ms.log" kimkc1129/aws-catalog-service:1.4
9.. docker run -d --name cart-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://3.141.221.223:8761/eureka" -e "spring.zipkin.base-url=http://zipkin:9411/" -e "eureka.instace.prefer-ip-address=true" -e "eureka.instance.hostname=3.131.190.51" -e "eureka.instance.ip-address=3.131.190.51" -e "eureka.instance.instance-id=3.131.190.51:8080"  -e "spring.datasource.url=jdbc:mariadb://skuser20-module-3-mariadb.ckei73ux6bwm.ap-northeast-1.rds.amazonaws.com:3306/mydb" -e "spring.datasource.password=test1234" -p 50003:50003 -e "logging.file=/api-logs/cart-ms.log" kimkc1129/aws-cart-service:1.4
10. docker run -d --name order-service --network ecommerce-network -e "eureka.client.serviceUrl.defaultZone=http://3.141.221.223:8761/eureka" -e "spring.zipkin.base-url=http://zipkin:9411/" -e "eureka.instace.prefer-ip-address=true" -e "eureka.instance.hostname=3.22.159.86" -e "eureka.instance.ip-address=3.22.159.86" -e "eureka.instance.instance-id=3.22.159.86:0"  -e "spring.datasource.url=jdbc:mariadb://skuser20-module-3-mariadb.ckei73ux6bwm.ap-northeast-1.rds.amazonaws.com:3306/mydb" -e "spring.datasource.password=test1234" -p 50004:50004 -e "logging.file=/api-logs/order-ms.log" kimkc1129/aws-order-service:1.4 


## 개선사항
- 여러 서비스를 실행시켜야 하는 문제로 각 서비스를 docker hub에 배포하여 FE 개발자가 필요한 이미지를 받아 실행시킬 수 있는 환경 구성
- 추후, 각 서비스를 묶어서 docker-compose로 실행을 단순화 시킬 예정
- 자주 변경되지 않는 환경 변수는 따로 Config Server에서 관리 필요, 자주 변경되는 환경 변수만 docker, docker-compose의 환경 변수 설정하기
- k8s를 적용하여 해당 컨테이너는 pod로 묶고, scale out 가능한 MSA 구조 개선 권장