## ✨ S4 : 회원 도메인 개발

### Repository

- JPA가 사용하는 표준 애노테이션인 `@PersistenceContext` 사용
- 스프링이`EntityManager`을 만들어 주입

### jpql

- createQuery(jpql, 반환 타입)
- jpql과 sql은 기능적으로 동일하지만, sql은 테이블을 대상으로 jpql은 엔티티 객체를 대상으로 쿼리를 날림.

> 
> 

```java
public List<Member> findByName(String name) {
    return em.createQuery("select m from Member m where m.name =:name", Member.class)
            .setParameter("name", name)
            .getResultList();
}

```

- :name -> 파라미터 바인딩 (setParameter)
- gtResultList() : 반환 값을 리스트로 반환

### Service

- JPA의 데이터 변경이나 로직은 가급적 transaction 안에서 실행되어야 함. 따라서, `@Transactional`이 있어야 함.
-> 그래야 LAZY 로딩 등이 가능함
- 읽기 전용 트랜잭션으로 설정할 시 성능을 최적화할 수 있음. (@Transactional(readOnly = true))

### injection

> 
> 

```java
@Autowired
private MemberRepository memberRepository;

```

- @Autowired 사용 대신 final 키워드를 붙이고 Lombok의 기능 중 하나인 `@RequiredArgsConstructor`을 사용하는 것이 요즘 추세이다.

### Test

> 
> 

```java
@Test
public void 회원가입() throws Exception {
    // given
    Member member = new Member();
    member.setName("kim");

    // when
    Long saveId = memberService.join(member);

    // then
    assertEquals(member, memberRepository.findOne(saveId));
}

```

이 테스트에서 insert문이 나가지 않는 이유는 ServiceTest 코드의 `@Transactional` 때문이다. 이 애노테이션이 있으면 자동으로 롤백 (테스트에서의 롤백은 커밋하지 않고 다시 되돌리는 것)을 실행하게 되기 때문에 db에 커밋되지 않는다. db에 커밋이 되어야 insert문이 나가고, insert문이 나감으로써 member이 db에 추가가 되는 것인데 커밋이 되지 않으니 당연히 insert문 또한 나가지 않고, 테스트 코드이므로 db에도 값이 저장되지 않는 것이다.