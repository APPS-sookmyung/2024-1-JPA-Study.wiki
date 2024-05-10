## ✨ 주문, 주문상품 엔티티 개발


```java
public static Order createOrder(Member member, Delivery delivery, OrderItem... orderItems) {
        
    }
```

... 문법을 사용하면 파라미터를 여러 개 받아올 수 있다

## ✨ 주문 서비스 개발
![image](https://github.com/APPS-sookmyung/2024-1-JPA-Study/assets/80907516/324325a2-a24b-4b22-868b-369e0cfb89e4)

- OrderService에서 OrderRepository, MemberRepository, ItemRepository를 의존하고 있음. 여기에서는 단순한 예제를 위해 이렇게 사용했지만 도메인 간 의존하는 것은 좋지 않다.
- 따라서 원래의 로직을 처리할 때는 각각의 도메인에 대한 서비스에서 각각 처리해주고, 컨트롤러나 DTO (쉽게 말해 데이터를 주고 받을 때 사용하는 일회성 객체) 를 통해 서로 의존하지 않도록 구성하는 것이 일반적이다.


### 도메인 모델 패턴과 트랜잭션 스크립트 패턴

- 기존에 정리했던 정리본 (인데 쓰다 말았나..? 작년에 써서 그런지 기억이... 잘 안 납니다...)

https://ajeong7038.tistory.com/20

## ✨ 주문 검색 기능 개발
- JPA에서 동적 쿼리는 어떻게 해결하는가?

1. jpql을 문자로 생성
: if-else 문 등으로 모든 케이스 따지기
- 실수할 확률이 굉장히 높으므로 권장하는 방법이 아님.

2. jpal 표준 제공 동적 쿼리 사용
: JPA Criteria
- 이것 또한 권장하지 않음.
- 무슨 쿼리를 생성할지 눈에 보이지 않음. (유지보수의 어려움)

3. QueryDSL
: 이거 많이 사용
- 실제로도 동적 쿼리를 생성할 때 진짜 많이 사용된다
