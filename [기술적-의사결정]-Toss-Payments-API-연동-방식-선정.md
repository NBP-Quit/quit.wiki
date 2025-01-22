### RestTemplate vs RestClient vs OpenFeign
<br>

## 도입 배경
- 결제 기능 구현에서 Toss Payments API를 연동하기 위해 HTTP 통신 방식을 선택 필요
- 결제와 같은 민감한 서비스에서 안정성과 유지보수성을 보장할 수 있어야 하며, 코드의 간결성과 확장성도 고려해야함

<br>

## 기술적 선택지
- **RestTemplate**
    - **장점**: Spring에서 널리 사용되며, 비교적 간단하게 설정 및 사용 가능.
    - **단점**: **Boilerplate 코드가 많아 코드 가독성과 유지보수성에서 불리.
    - Spring 5부터는 `Deprecated`로 선언되어 장기적인 사용이 권장되지 않음.
- **RestClient**
    - **장점**: Spring 6부터 제공되는 HTTP 클라이언트로, 현대적인 HTTP 요청 처리를 지원.
    - **단점**: 초기 사용자가 적어 커뮤니티 지원이 부족하며, 프로젝트 초기에 안정성을 보장하기 어려움.
- **OpenFeign**
    - **장점**: 선언형 HTTP 클라이언트를 통해 직관적인 코드 작성 가능.
    - Boilerplate 코드를 줄이고, 유지보수성과 확장성이 뛰어남.
    - **단점**: 학습 곡선이 존재하며, 설정이 RestTemplate보다 복잡할 수 있음.

_**Boilerplate 코드 : 반복적이고 구조적으로 큰 변화 없이 자주 작성되는 코드_

<br>

## 의사 결정
**✅ OpenFeign**을 선택하여 HTTP 통신을 구현

- **선택 이유**
    - **선언형 HTTP 클라이언트**를 제공하여 API 연동 시 **코드가 간결하고 직관적**임.
    - 기존에 내부 서비스 호출에서도 OpenFeign을 사용 중이어서 **자연스러운 통합**이 가능.
    - **유지보수성과 확장성** 측면에서 RestTemplate와 RestClient보다 더 유리함.
    - **ErrorDecoder**, **Retryer** 등의 설정을 활용하여 **요청 실패 처리 및 안정성을 효과적으로 강화**.