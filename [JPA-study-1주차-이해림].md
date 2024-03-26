**1. Entity 를 정의할때 사용하는 @Id , @GeneratedValue가 언제 사용하는 / 무슨 기능을 하는 annotation 인지 조사해오기**
***

 일단, Entity란 데이터 모델링에서 사용되는 객체. 즉, 업무에 필요하고 유용한 정보를 저장하고 관리하기 위한 Thing.
(DB table라고 생각하면 이해가 편함.)
![엔터티](https://github.com/APPS-sookmyung/2024-1-JPA-Study/assets/128566763/8e7638cb-100d-4e50-aece-e562e933afa1)


 이때, Entity는 유일한 식별자가 있어야 함. 예를 들어 회사 직원들을 구분하는데 이름은 동명이인이 있을 수 있으므로 이름이란 속성은 유일하게 식별될 수 있는 것이 아님. 고로 회사 직원 개개인에게 고유하게 부여된 번호 또는 ID로 유일한 식별자 대처. 
쉽게 말해, Entity의 식별자는 대표할 수 있는 유일성을 만족하는 속성을 뜻함.

*  @Id

 DB table은 기본적으로 유일한 값을 가지는 데 그것을 _PK_라 칭함. DB는 이 유일한 키 값을 기준으로 데이터를 추출해 결과셋으로 반환. table 상에 PK가 없는 table도 있지만 대부분의 경우 반드시 PK가 존재. JPA에서도 Entity class 상에 해당 PK를 명시적으로 표시해야 되는데 그것을 @Id annotation을 이용해 이것이 PK임을 지정. 

_PK_

- 기본키, Primary key
- 유일성과 최소성을 만족하는 key
- Entity를 대표할 수 있어야 함
- Entity의 instance를 유일하게 식별
- 자주 변경되지 않아야 함

*  @GeneratedValue

 _deadlock_같은 현상을 방지하기 위해 대부분 JAVA의 Long을 주로 사용하는데 중요한 것은 대량의 요청이 유입되더라도 중복과 deadlock이 발생되지 않을 만큼 key 값이 빨리 생성되고 안전하게 관리되어야 한다는 점. 이럴 때 가장 보편적으로 사용이 되는 DB MySQL, ORACLE의 Long 타입의 key 값을 생성하는 방식이 다름.
 먼저, MySQL의 auto increment 방식은 자동으로 새로운 레코드가 생성이 될때마다 마지막 PK 값에 +1을 해주는 방식.
이를 위해 @GeneratedValue annotation의 strategy 속성을 GenerationType.IDENTITY로 지정해 auto increment컬럼인 것을 EntityManager에 알려줌.
 다음, ORACLE의 sequence 방식은 객체를 생성해주고 해당 sequence를 호출할때마다 기존 값의 -1이 된 값을 반환.
이를 위해 @GeneratedValue annotation의 strategy 속성을 GenerationType.SEQUENCE로 지정해 PK값을 사용하겠다고 지정.

_deadlock_

- 동일한 시전에 요청이 유입되었을때 DB는 table lock을 걸어 data가 변경되지 않도록 막아놓고 다른 작업을 진행. 
예를 들어, 만약 A테이블과 B테이블이 있다면 요청1이 A테이블의 값을 변경하고 LOCK을 걸어둔 상태에서 B테이블을 사용하려하고, 요청2는 B테이블의 값을 변경하고 LOCK을 걸어둔 상태에서 A테이블을 사용하려 하다보면 우선순위를 판단할 수 없어 교착상태에 빠지게 되는데 이떄는 DB connection을 초기화 시키기 위해 system 재시작을 해야 함.

**2. PersistenceContext 와 EntitiyManager 에 대해 공부해보고 각자 이해한 내용 정리해오기**

***

 먼저, JPA는 ORM(object-relational mapping)이며 겍체 지향이고 DB간 발생하는 차이를 mapping해줌. 즉, 객체는 객체대로 설계하고 DB와의 차이점에 대해서는 ORM통해서 mapping. 
(Entity는 DB 테이블과 매핑되는 객체.)

* PersistenceContext(영속성 컨텍스트)

영속화('객체를 관리하는 컨텍스트이다'라는 의미)되어있는 entity identity에 대해 unique한 entity instance가 존재하는 entity instance의 집합. 즉, entity 영속화에 관여하며, entity가 바로 DB로 가지 않고 entity를 저장하는 환경으로서의 역할.

<참고> 스프링 프레임워크 같은 컨테이너 환경내에서의 관계도
![PersistenceContext관계도](https://github.com/APPS-sookmyung/2024-1-JPA-Study/assets/128566763/0902acd8-5b49-498a-98e1-71798bf94407)


*  EntitiyManager

 DB table과 mapping된 객체인 Entity에 대한 _CRUD_ 작업을 수행하기 위한 method들을 제공하며 Entity의 Life Cycle과 영속성 관리등을 담당.

_CRUD_

- 대부분의 컴퓨터 소프트웨어가 가지는 기본적인 데이터 처리 기능 (Create, Read, Update, Delete)


**3. @Transactional annotation 에 대해 공부해보고 각자 이해한 내용 정리해오기** 
***

> 정의

 데이터베이스 관리 system 또는 _유사한 system_에서 상호작용의 단위. data의 정합성을 보장하기 위해 고안되 방법.

 _유사한 system_

 - transaction이 성공과 실패가 분명하고 상호 독립적이며 일관되고 믿을 수 있는 system을 의미.

> 목적

 오류로부터 복구를 허용하고 DB를 일관성있게 유지하는 안정적인 작업 단위를 제공 / 동시 접근하는 여러 program간 격리를 제공. 즉, 특정 실행단위에서 오류 발생 시 전제 실행 내용을 'rollback'해주는 기능.