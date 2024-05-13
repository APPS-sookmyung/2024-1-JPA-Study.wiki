# 4주차 정리

## 수강 강의

- 섹션 4. 회원 도메인 개발
- [x]  회원 리포지토리 개발
- [x]  회원 서비스 개발
- [x]  회원 기능 테스트
- 섹션 5. 상품 도메인 개발
- [x]  상품 엔티티 개발(비즈니스 로직 추가)
- [x]  상품 리포지토리 개발
- [x]  상품 서비스 개발

[[4주차 과제](https://www.notion.so/4-3724e8a499ac42ae9bf04ed8cf6da900?pvs=21)](https://www.notion.so/4-3724e8a499ac42ae9bf04ed8cf6da900?pvs=21)

# 섹션 4. 회원 도메인 개발

- 구현 기능
    - 회원 등록
    - 회원 목록 조회
- 순서
    - 회원 엔티티 코드 다시 보기
    - 회원 리포지토리 개발
    - 회원 서비스 개발
    - 회원 기능 테스트

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/001b12b2-a789-4e54-89b2-8427b84fb79c/Untitled.png)

- id
- 회원명
- 주소
- 일대다 매핑(order)

## 회원 리포지토리 개발

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/7df1dfc9-aa6f-424a-9743-fce6dff0a7f4/Untitled.png)

- repository package
    - MemberRepository 생성

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/f9e60632-77a2-45d2-8f78-ac74aeb98812/Untitled.png)

- repository annotation 사용
    
    → 컴포넌트 스캔에 의해 자동으로 스프링 빈으로 관리됨
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/1c289049-bcea-4080-8342-8a35dac5bc83/Untitled.png)

- @PersistenceContext
    - 스프링 JPA 표준 어노테이션
    - 스프링이 EntityManager를 만들어서 em에 주입해줌
    
    → 저장 로직은 그냥 만들면 됨
    
    - 저장 로직
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/10995499-02c1-4d4e-8e99-97737dcfdf66/Untitled.png)
    
    - 조회 로직(단건 조회)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/674580cd-f0af-4850-8cfc-5dd10fd97f7d/Untitled.png)
    
    - 조회 로직(리스트 조회)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/8108b082-7158-47bc-ba68-f7bd2706fac8/Untitled.png)
    
    - em.createQuery
        - JPQL+ 반환 타입
            - JPQL : 테이블이 아닌 엔티티 객체를 대상으로 검색하는 객체지향 쿼리(SQL은 테이블을 대상으로 쿼리)
        - .getResultList() → 멤버를 리스트로 만들어줌
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/1c7aa23f-3356-4ce8-824e-d337c489c2a3/Untitled.png)
    
    - result에서 단축기 ctrl+alt+N ⇒ inline variable(return이랑 합쳐짐)
    - 이름으로 회원을 검색하는 경우
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/131d24ab-b879-4502-bb2d-7a7851652aba/Untitled.png)
    

## 회원 서비스 개발

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/4c2a9ba3-3bdd-41d9-8e1f-9db81dd9134a/Untitled.png)

- service package 제작
- MemberService 생성

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/ab4f149e-8c53-4fe5-bfc6-4759f91254dd/Untitled.png)

- @Service
    - 컴포넌트 스캔의 대상 → 스프링 빈으로 자동 등록

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/c7d7d404-0131-4fc9-857f-317f9d042dcd/Untitled.png)

- MemberRepository 사용 → @Autowired를 사용해서 인젝션
- 개발해야 할 핵심 기능
    - 회원 가입
    - 회원 전체 조회

### 회원 가입

- MemberRepository의 save 사용
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/af54bad6-9d8b-4258-b383-8c5c6b8d91f2/Untitled.png)
    
    - return member.getId();
        - JPA에서 em.persist를 하면 영속성 컨텍스트에 이 멤버 객체를 올림
        
        → id값이 영속성 컨텍스트의 pk키가 됨 ⇒ member.getId()하면 항상 값이 있다는게 보장됨
        
- 중복 회원 검증 로직 추가
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/98096957-b5fd-430f-a49f-88aac6fc38b5/Untitled.png)
    

### 전체 회원 조회

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/bb010361-e0b4-4b67-8546-e7944807b953/Untitled.png)

- 단건 조회
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/07baf078-fd5d-4d59-85de-8ce85e5c117b/Untitled.png)
    

- @Transactional
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/8303c906-79c9-4fc8-8374-46baf933bd93/Untitled.png)
    
    JPA의 모든 데이터 변경이나 로직들은 가급적 트랜잭션 안에서 실행
    
    → 트랜잭션 어노테이션 추가
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/f541608d-01d6-4a2b-9d8f-6b36c334a3af/Untitled.png)
    
    조회 메소드에 readOnly = true → 성능 최적화 가능
    
    (데이터를 변경해야 할때는 작성X)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/5901e15f-ad22-40bc-bf82-50e11136dcf5/Untitled.png)
    

- Setter Injection
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/8d191ab1-e417-4260-b74f-f29bd9230ae1/Untitled.png)
    
    테스트 코드 작성시 직접 주입 가능
    
    단점 : 런타임에 누군가 수정할 수 있음 → 사실 런타임에 수정할 필요 X
    
    ⇒ 생성자 인젝션 사용
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/a1f8d2e5-6ccc-436d-a290-ba7eba491bf6/Untitled.png)
    
    (스프링 최신 버전에서는 autowired 어노테이션이 없어도 생성자가 하나만 있으면 자동으로 주입해줌)
    
    ⇒ 롬복 사용 (@AllArgsConstructor)
    
    → 자동으로 생성자와 같은 것을 만들어줌
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/7104da8a-415f-4873-a479-aaf932fa45c8/Untitled.png)
    
    ⇒ @RequiredArgsConstructor
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/55cb4332-005b-4088-8214-c099db10cb6d/Untitled.png)
    
    파이널이 있는 필드만 가지고 생성자를 만들어줌
    
    final 키워드를 추가하면 컴파일 시점에 memberRepository 를 설정하지 않는 오류를 체크할 수 있다.(보통 기본 생성자를 추가할 때 발견
    
    - 리포지토리도 변경
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/199007bb-1cf8-499b-8315-c1e11471cc0d/Untitled.png)
        
        스프링 데이터 JPA를 사용하면 EntityManager 도 주입 가능
        

## 회원 기능 테스트

- 테스트 요구사항
    - 회원가입을 성공해야 한다.
    - 회원가입할 때 같은 이름이 있으면 예외가 발생해야 한다.

### 서비스 테스트

- Ctrl+Shift+T
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/54a09824-d27d-43fc-9ea6-ee66d9120b91/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/c6792dd0-7e65-4fff-80fd-4c803289ad85/Untitled.png)
    

- MemberServicsTest
    
    회원 가입 테스트
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/1bc28e86-8e5f-4920-b06b-9560deafa861/Untitled.png)
    
    트랜잭션 안에서 ID 값이 같으면 PK이 값이 같음
    
     → assertEquals를 이용해서 확인
    
    @Transactional → 기본적으로 롤백 
    
    ⇒ @Rollback(false)로 설정
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/16f8f0ce-5dd1-47b1-af5b-040fd7bf4c03/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/e01a25ff-bc2a-4523-9338-396b901fe504/Untitled.png)
    
    → inset문 확인 가능
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/19a927b1-afe6-4102-8200-5aa66dde0890/Untitled.png)
    
    - em.flush()
        
        영속성 컨텍스트에 있는 변경이나 등록 내용을 데이터 베이스에 반영
        
    
    중복회원 테스트
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/8de49580-2b0b-454d-a997-38b1e0eb4209/Untitled.png)
    
    - 만약 when에서 예외가 발생하지 않고 then에 도달 → fail로 오류 발생 알림
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/78b268e2-9d3f-4aa6-9d31-5b4311ed13b9/Untitled.png)
    
    ⇒ try, catch로 예외 발생시 return
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/142822b4-5e62-4092-beda-242d2ebbb4e6/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/84e367ff-2e9b-40c1-835b-7d701e33e3da/Untitled.png)
    
    → 코드 정리 : @Test(IllegalStateException.class
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/00c1afcd-eff1-4018-8a30-600595923a63/Untitled.png)
    
- 기술 설명
    - @Runwith(SpringRunner.class) : 스프링과 테스트 통합
    - @SpringBootTest : 스프링 부트 띄우고 테스트 (이게 없으면 @Autowierd 다 실패)
    - @Transactional : 반복 가능한 테스트 지원, 각각의 테스트를 실행할 때마다 트랜잭션을 시작하고 테스트가 끝나면 트랜잭션을 강제로 롤백(이 어노테이션이 테스트 케이스에서 사용될 때만 롤백)
    
- 메모리 DB
    
    테스트를 격리된 환경에서 실행하고 테스트가 끝나면 데이터를 초기화 하기 위해 메모리 DB를 사용하는 것이 이상적
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/30ecefd9-571a-4cf3-b380-8c282581ca8c/Untitled.png)
    
    - test/resources  생성하고 application.yml 파일 생성
    
    → 테스트 실행 시 test 내의 application.yml이 우선시 됨
    
    - application.yml 파일 수정
        - url: jdbc:h2:mem:test
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/27f6d6c1-200b-47ea-995a-3004ec2b7d95/Untitled.png)
        
        ⇒ h2 데이터 베이스 연결을 끊고 테스트를 돌려도 통과됨
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/7f261145-a35c-4141-a3f7-aa46be5e79f2/Untitled.png)
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/6de12f09-a154-430a-ba43-75f6181b9895/Untitled.png)
        
        - 다 주석처리 해도 정상 작동 → 스프링 부트가 별도의 설정이 없으면 메모리 모드로 돌리기 때문
        

# 섹션 5. 상품 도메인 개발

- 구현 기능
    - 상품 등록
    - 상품 목록 조회
    - 상품 수정

- 순서
    - 상품 엔티티 개발(비지니스 로직 추가)
    - 상품 리포지토리 개발
    - 상품 서비스 개발
    - 상품 기능 테스트

## 상품 엔티티 개발(비지니스 로직 추가)

- Item 엔티티 안에 비즈니스 로직 추가
    - stockQuantity(재고 수량)이 Item 엔티티 안에 존재 → 이 데이터를 가지고 있는 엔티티 안에서 비즈니스 로직 작성 → @setter 사용이 아닌 비즈니스 로직을 이용해 변경
    - 재고 증가
        - 재고가 증가하거나 상품 주문을 취소해서 재고를 다시 늘려야 할 때 사용
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/a6438406-9426-45c2-9c77-a92ee4e341fc/Untitled.png)
        
    - 재고 감소
        - 주로 상품을 주문할 때 사용
        - 0보다 줄어들면 안됨
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/9c0d754f-0c42-46f7-937e-e136c1153d76/Untitled.png)
        
        - restStock이 0보다 작아지면 NotEnoughStockException 발생
        
        → NotEnoughStockException 생성
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/b84d5659-98b4-4b61-bc79-f7f77bc1a798/Untitled.png)
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/fb467673-f29f-4867-8221-a6c0821ea76d/Untitled.png)
        
        - RuntimeException을 extends
        - Generate - override
        

## 상품 리포지토리 개발

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/12d6f77e-5cdc-471c-b8a1-5237b946b679/Untitled.png)

- 상품 저장
    - item.getId() == null : 완전히 새로 생성한 객체
    
    → em.persist(item)으로 신규 등록
    
    - else : db에 등록된 것을 가지고 온 것 ⇒ update
    
    → em.merge(item)
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/edb5ecf4-3075-4ced-ae5b-cc091fe46f5b/Untitled.png)

- 단건 조회
    - em.find(Item.class, id)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/2416d2e7-8b39-4df3-ab1c-8804d3718acf/Untitled.png)

- 전체 조회
    - List 사용해서 findAll

## 상품 서비스 개발

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/7e7346d2-e865-4076-b00c-75800862d634/Untitled.png)

- save
    - 전체에 걸려있는 annotation이 @Transactional(readonly = true)이므로 savaItem 메서드에서는 저장을 하기 위해 @Transactional을 걸어줘야 함

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/730c696d-bbbb-481b-a199-bff1485f114d/Untitled.png)

- 조회
    - readonly여도 상관없기 때문에 어노테이션 X

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/de50da18-e07f-45e1-a0a6-a7e4f76e0735/70cdffb4-3000-4245-a2a7-7418f33054a5/Untitled.png)

- 단건 조회
    - itemId를 사용하여 단건 조회