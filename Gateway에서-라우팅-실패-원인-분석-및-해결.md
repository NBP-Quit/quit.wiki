## 문제 정의
Eureka에 모든 서비스가 정상적으로 등록되고, Gateway에도 각 서비스가 잘 등록된 것이 확인되었음.
그러나 Gateway에서 각 서비스로 요청을 보내지 못하는 문제가 발생함.

## 가설
- 인프라 구조상 모든 서비스는 각 EC2 인스턴스에서 Docker 컨테이너로 실행 중이며, 이 Docker 컨테이너는 외부에서 직접 접속이 불가함.
- 서비스가 Eureka에 등록될 때, 도커 컨테이너 이름으로 등록되며, Gateway가 라우팅 시 이 도커 내부 컨테이너 이름으로 요청을 보내려 함.
 - 결과적으로 외부 네트워크에서 접근 불가능한 컨테이너 이름으로 요청이 이루어짐.

## 해결 방안
- Gateway의 application.yml에서 routes 설정을 변경하여, 서비스 이름 대신 각 서비스의 IP 주소를 직접 참조하도록 수정.
이를 통해 Gateway에서 라우팅 시 도커 컨테이너 이름 대신 서비스의 외부 IP로 요청을 보낼 수 있도록 설정함.

gateway application.yml의 routes 설정에서 각 서비스를 이름으로 찾는 것이 아닌 직접적으로 서비스의 Ip를 통해 라우팅 되도록 설정했다.

```    
cloud:
    gateway:
    discovery:
      locator:
        enabled: true
    routes:
      - id: user-service
        uri: http://3.137.169.105:19092
        predicates:
          - Path=/api/users/**, /api/auth/**

```

## 적용 결과
- Gateway가 각 서비스로 올바르게 요청을 보낼 수 있게 되었으며, 도커 컨테이너 이름으로 인한 라우팅 문제가 해결됨.
- 직접 IP 주소를 참조함으로써 외부 네트워크를 통한 요청이 가능해졌음.
